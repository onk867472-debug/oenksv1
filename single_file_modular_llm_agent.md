#!/usr/bin/env python3
"""
Single-File Modular LLM Agent
Berdasarkan pola arsitektur Shubhamsaboo/awesome-llm-apps (Apache 2.0).

Cara menjalankan (tanpa instalasi ribet):
  1. Mode Simulasi (langsung jalan tanpa API key):
     python llm_agent_app.py

  2. Mode Provider Asli (opsional):
     pip install requests python-dotenv
     Lalu buat file .env atau set environment variable:
       LLM_PROVIDER=gemini          # pilihan: gemini | openai | anthropic
       MODEL_NAME=gemini-2.5-flash  # sesuaikan model
       GEMINI_API_KEY=your_key_here
"""

from __future__ import annotations

import json
import os
import sys
import urllib.error
import urllib.request
from dataclasses import dataclass, field
from typing import Dict, List, Optional

# Muat .env otomatis jika python-dotenv terpasang
try:
    from dotenv import load_dotenv

    load_dotenv()
except ImportError:
    pass


# ==============================================================================
# 1. CONFIGURATION LAYER
# ==============================================================================
@dataclass
class LLMConfig:
    provider: str
    model_name: str
    api_key: Optional[str]
    timeout_seconds: int = 30

    @classmethod
    def from_env(cls) -> "LLMConfig":
        provider = os.getenv("LLM_PROVIDER", "gemini").strip().lower()
        default_models = {
            "gemini": "gemini-2.5-flash",
            "openai": "gpt-4o-mini",
            "anthropic": "claude-3-5-sonnet-latest",
        }
        model_name = os.getenv("MODEL_NAME") or default_models.get(
            provider, "gemini-2.5-flash"
        )
        key_map = {
            "gemini": os.getenv("GEMINI_API_KEY"),
            "openai": os.getenv("OPENAI_API_KEY"),
            "anthropic": os.getenv("ANTHROPIC_API_KEY"),
        }
        return cls(
            provider=provider,
            model_name=model_name,
            api_key=key_map.get(provider),
        )


# ==============================================================================
# 2. CAPABILITY LAYER (Multi-Provider LLM Client via stdlib urllib)
# ==============================================================================
def _http_post_json(
    url: str, headers: Dict[str, str], payload: dict, timeout: int
) -> dict:
    data = json.dumps(payload).encode("utf-8")
    req = urllib.request.Request(url, data=data, headers=headers, method="POST")
    try:
        with urllib.request.urlopen(req, timeout=timeout) as resp:
            return json.loads(resp.read().decode("utf-8"))
    except urllib.error.HTTPError as exc:
        body = exc.read().decode("utf-8", errors="replace")
        raise RuntimeError(f"HTTP {exc.code}: {body[:300]}") from exc
    except urllib.error.URLError as exc:
        raise RuntimeError(f"Koneksi gagal: {exc.reason}") from exc


class LLMClient:
    def __init__(self, config: LLMConfig) -> None:
        self.config = config

    def generate(self, system_prompt: str, messages: List[Dict[str, str]]) -> str:
        if not self.config.api_key:
            last_user = next(
                (m["content"] for m in reversed(messages) if m["role"] == "user"), ""
            )
            return (
                f"[Mode Simulasi | {self.config.provider}:{self.config.model_name}]\n"
                f"API key belum diset di environment (.env). "
                f"Saya menerima pesan Anda: '{last_user}' "
                f"(Total riwayat: {len(messages)} pesan)."
            )

        p = self.config.provider
        if p == "gemini":
            return self._call_gemini(system_prompt, messages)
        if p == "openai":
            return self._call_openai(system_prompt, messages)
        if p == "anthropic":
            return self._call_anthropic(system_prompt, messages)
        raise ValueError(f"Provider tidak didukung: {p}")

    def _call_gemini(self, system_prompt: str, messages: List[Dict[str, str]]) -> str:
        url = (
            f"https://generativelanguage.googleapis.com/v1beta/models/"
            f"{self.config.model_name}:generateContent?key={self.config.api_key}"
        )
        contents = [
            {
                "role": "user" if m["role"] == "user" else "model",
                "parts": [{"text": m["content"]}],
            }
            for m in messages
        ]
        payload = {
            "systemInstruction": {"parts": [{"text": system_prompt}]},
            "contents": contents,
        }
        data = _http_post_json(
            url, {"Content-Type": "application/json"}, payload, self.config.timeout_seconds
        )
        try:
            return data["candidates"][0]["content"]["parts"][0]["text"]
        except (KeyError, IndexError) as exc:
            raise RuntimeError(f"Format respons Gemini tidak terduga: {data}") from exc

    def _call_openai(self, system_prompt: str, messages: List[Dict[str, str]]) -> str:
        url = "https://api.openai.com/v1/chat/completions"
        headers = {
            "Content-Type": "application/json",
            "Authorization": f"Bearer {self.config.api_key}",
        }
        payload = {
            "model": self.config.model_name,
            "messages": [{"role": "system", "content": system_prompt}, *messages],
        }
        data = _http_post_json(url, headers, payload, self.config.timeout_seconds)
        try:
            return data["choices"][0]["message"]["content"]
        except (KeyError, IndexError) as exc:
            raise RuntimeError(f"Format respons OpenAI tidak terduga: {data}") from exc

    def _call_anthropic(self, system_prompt: str, messages: List[Dict[str, str]]) -> str:
        url = "https://api.anthropic.com/v1/messages"
        headers = {
            "Content-Type": "application/json",
            "x-api-key": self.config.api_key,
            "anthropic-version": "2023-06-01",
        }
        payload = {
            "model": self.config.model_name,
            "max_tokens": 1024,
            "system": system_prompt,
            "messages": messages,
        }
        data = _http_post_json(url, headers, payload, self.config.timeout_seconds)
        try:
            return data["content"][0]["text"]
        except (KeyError, IndexError) as exc:
            raise RuntimeError(f"Format respons Anthropic tidak terduga: {data}") from exc


# ==============================================================================
# 3. STATE & ORCHESTRATION LAYER
# ==============================================================================
@dataclass
class AgentState:
    history: List[Dict[str, str]] = field(default_factory=list)
    max_history: int = 20

    def add(self, role: str, content: str) -> None:
        self.history.append({"role": role, "content": content})
        if len(self.history) > self.max_history:
            self.history = self.history[-self.max_history :]

    def clear(self) -> None:
        self.history.clear()


class AgentOrchestrator:
    def __init__(self, system_prompt: Optional[str] = None) -> None:
        self.config = LLMConfig.from_env()
        self.client = LLMClient(self.config)
        self.state = AgentState()
        self.system_prompt = system_prompt or (
            "Kamu adalah asisten AI modular yang membantu secara ringkas, "
            "akurat, dan langsung ke solusi."
        )

    def run(self, user_input: str) -> str:
        cleaned = user_input.strip()
        if not cleaned:
            raise ValueError("Input tidak boleh kosong.")
        self.state.add("user", cleaned)
        reply = self.client.generate(self.system_prompt, self.state.history)
        self.state.add("assistant", reply)
        return reply


# ==============================================================================
# 4. ENTRY POINT (CLI)
# ==============================================================================
def main() -> None:
    agent = AgentOrchestrator()
    mode = "LIVE" if agent.config.api_key else "SIMULASI (tanpa API key)"

    print("=" * 60)
    print(f"Single-File LLM Agent | Mode: {mode}")
    print(f"Provider: {agent.config.provider} | Model: {agent.config.model_name}")
    print("Perintah: 'reset' (hapus riwayat), 'exit' (keluar)")
    print("=" * 60)

    while True:
        try:
            user_input = input("\nAnda  > ").strip()
            if not user_input:
                continue
            if user_input.lower() in {"exit", "quit"}:
                print("Selesai.")
                break
            if user_input.lower() == "reset":
                agent.state.clear()
                print("Agent > Riwayat percakapan dikosongkan.")
                continue

            reply = agent.run(user_input)
            print(f"Agent > {reply}")
        except (KeyboardInterrupt, EOFError):
            print("\nSelesai.")
            break
        except Exception as exc:
            print(f"Error > {exc}", file=sys.stderr)


if __name__ == "__main__":
    main()