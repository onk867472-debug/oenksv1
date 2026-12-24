# Awesome LLM Apps — Prompt Kit (GitHub)

Referensi: https://github.com/Shubhamsaboo/awesome-llm-apps (Apache 2.0) — kumpulan AI agents, agent skills, RAG apps, MCP agents, voice agents, generative UI, dan crash courses untuk Gemini, OpenAI GPT, Claude, serta model open-source.

## 1. System / Copilot Instructions
Gunakan pola modular dan self-contained dari `Shubhamsaboo/awesome-llm-apps`. Pisahkan entry point, orchestration/routing/state, dan capability (LLM, retrieval, MCP/plugin). Jangan hardcode API key; gunakan `.env` dan validasi input.

## 2. Prompt Utama (Bangun Proyek)
Gunakan repositori referensi https://github.com/Shubhamsaboo/awesome-llm-apps sebagai acuan arsitektur.

Tugas:
Bangun [NAMA_PROYEK_ANDA] dengan pola modular seperti `starter_ai_agents`, `advanced_ai_agents`, `rag_tutorials`, `mcp_ai_agents`, `voice_ai_agents`, `generative_ui_agents`, atau `agent_skills`.

Ketentuan:
1. Pisahkan entry point (UI/CLI/API), orchestration (agent/workflow/tool routing), capability (LLM, retrieval, MCP/plugin), dan state/memory.
2. Sertakan `.env.example` multi-provider (Gemini, OpenAI, Anthropic, atau model lokal/open-source) tanpa mengunci ke satu dependency terpusat.
3. Berikan struktur folder jelas, kode yang bisa dijalankan, error handling/validasi input, serta `README.md` (setup, arsitektur, audit keamanan & biaya).
4. Jika ada agent skills atau plugin manifest, dokumentasikan secara ringkas.

## 3. Prompt Eksplorasi MVP
Dari pola di `Shubhamsaboo/awesome-llm-apps` (`always_on_agents`, `rag_tutorials`, `mcp_ai_agents`, `generative_ui_agents`), rekomendasikan 3 arsitektur MVP untuk [DESKRIPSI_IDE_ANDA] beserta stack, alur data, estimasi biaya token, dan risiko operasional.

## 4. Prompt Audit & Hardening
Review kode agent ini dengan standar cookbook `awesome-llm-apps`: cek kebocoran secret, pinning dependensi, logging/timeout/retry, dan batas otonomi tool/MCP sebelum deploy.
