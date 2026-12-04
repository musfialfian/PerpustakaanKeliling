# 🎬 Free AI 3D Shorts Production System (NotebookLM + Gemini Skills)

Sistem produksi otomatis untuk membuat video pendek animasi 3D semi-realistis (*explainer shorts* berdurasi ~40 detik / 5 klip @ 8 detik) dengan **konsistensi karakter dan lokasi** antar adegan menggunakan **NotebookLM**, **Gemini Skills**, **Google Flow**, dan **ElevenLabs**.

> **Referensi Workflow:** [NotebookLM + Gemini Skills: I Built an AI 3D Shorts System (FREE)](https://www.youtube.com/watch?v=SqhlcILbZ1s) oleh Tool Drop.

---

## 🏗️ Arsitektur Sistem

Sistem ini memisahkan **Basis Pengetahuan (Knowledge Base)** dan **Eksekusi Prompt (Skills)** agar setiap proyek video tidak dimulai dari nol:

```text
[3 NotebookLM Notebooks] ──(Attach Knowledge)──▶ [3 Gemini Skills] ──▶ [Google Flow & ElevenLabs] ──▶ [Final Short]

PerpustakaanKeliling/
└── ai-3d-shorts-system/
    ├── README.md                          # Dokumentasi utama sistem & panduan eksekusi
    ├── notebooklm-prompts/                # Kumpulan prompt untuk 3 knowledge base
    │   ├── 01-hooks-and-script-patterns.md
    │   ├── 02-prompt-techniques.md
    │   └── 03-fact-vault-research.md
    ├── gemini-skills/                     # File skill siap pakai (ZIP / Markdown SKILL.md)
    │   ├── write-video-script.zip
    │   ├── write-scene-prompts.zip
    │   └── write-camera-video-prompts.zip
    └── templates/                         # Template referensi produksi
        └── scene-map-template.md
