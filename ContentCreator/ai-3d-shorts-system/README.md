PerpustakaanKeliling/
└── ai-3d-shorts-system/
    ├── README.md
    ├── notebooklm-prompts/
    │   ├── 01-hooks-and-script-patterns.md
    │   ├── 02-prompt-techniques.md
    │   └── 03-fact-vault-research.md
    └── gemini-skills/
        ├── write-video-script/
        │   ├── SKILL.md
        │   └── fallback-patterns.md
        ├── write-scene-prompts/
        │   ├── SKILL.md
        │   ├── composition-rules.md
        │   └── style-bible.md
        └── write-camera-video-prompts/
            ├── SKILL.md
            ├── editing-guide.md
            └── motion-library.md

# 🎬 AI 3D Shorts Production System (NotebookLM + Gemini Skills)

Sistem produksi terstruktur untuk membuat video pendek animasi 3D semi-realistis (*explainer shorts*) menggunakan **NotebookLM**, **Gemini Skills**, **Google Flow** (`Nano Banana 2.1`, `Veo 3.1 Lite`, `Omni Flash 1.2`), dan **ElevenLabs**.

> **Sumber utama:** [NotebookLM +Gemini Skills: I Built an Ai 3D Shorts System (FREE)](https://www.youtube.com/watch?v=SqhlcILbZ1s) oleh [Tool Drop](https://www.youtube.com/@Tool_Drop_1).

---

## 📁 Struktur Repositori

- `README.md` — Dokumentasi sistem, arsitektur, dan alur kerja.
- `notebooklm-prompts/01-hooks-and-script-patterns.md` — Prompt analisis pola *hook* dan struktur cerita (diisi 10–15 tautan video dari satu kanal referensi + 3–4 panduan hook video pendek; dijalankan sekali lalu disimpan).
- `notebooklm-prompts/02-prompt-techniques.md` — Prompt ekstraksi aturan *prompting* resmi untuk gambar dan video (diisi dokumentasi resmi Google saja; dijalankan sekali lalu disimpan).
- `notebooklm-prompts/03-fact-vault-research.md` — Alur *Fast Research* dan prompt riset fakta per topik (sumber dan chat dibersihkan setiap ganti topik).
- `gemini-skills/write-video-script/` — Skill penulisan naskah & struktur adegan (`SKILL.md` dan `fallback-patterns.md`).
- `gemini-skills/write-scene-prompts/` — Skill perencanaan *scene map* dan prompt gambar (`SKILL.md`, `composition-rules.md`, dan `style-bible.md`).
- `gemini-skills/write-camera-video-prompts/` — Skill prompt gerakan kamera/video dan panduan penyuntingan (`SKILL.md`, `editing-guide.md`, dan `motion-library.md`).

---

## 🧠 Arsitektur NotebookLM & Gemini Skills

| Komponen | Peran | Sumber / Keterkaitan | Siklus Pemakaian |
| :--- | :--- | :--- | :--- |
| **Notebook 1: Hooks and Script Patterns** | Ekstraksi struktur *hook*, ritme, retensi, dan gaya bahasa | 10–15 video dari 1 kanal + 3–4 panduan hook | Sekali setup (simpan output) |
| **Notebook 2: Prompt Techniques** | Ekstraksi aturan prompt & batasan teknis model | Dokumentasi resmi Google saja (hindari blog pihak ketiga) | Sekali setup (simpan output) |
| **Notebook 3: Fact Vault** | Riset fakta, angka pasti, miskonsepsi, dan celah/konflik data | *Web Fast Research* per topik (sumber kredibel) | Setiap video (hapus sumber & chat lama) |
| **Skill: `write-video-script`** | Menyusun judul, narasi, dan rencana visual/adegan | Terhubung ke *Hooks and Script Patterns* + input *Fact Vault* | 1 chat per video |
| **Skill: `write-scene-prompts`** | Menyusun *scene map* dan prompt gambar (teks saja) | Terhubung ke *Prompt Techniques* + output naskah | 1 chat per video |
| **Skill: `write-camera-video-prompts`** | Menyusun prompt gerakan video & catatan *editing* | Terhubung ke *Prompt Techniques* + output *scene prompts* | 1 chat per video |

---

## ⚙️ Ringkasan Alur Produksi

1. **Setup NotebookLM (Sekali):** Siapkan ketiga notebook menggunakan prompt di `notebooklm-prompts/`.
2. **Pasang Gemini Skills (Sekali):** Unggah/konfigurasikan skill pada menu *Customize > Skills* di Gemini dan hubungkan notebook yang sesuai.
3. **Riset Topik Baru (`Fact Vault`):** Bersihkan sumber & chat sebelumnya, jalankan *Fast Research* web, impor sumber terpilih, lalu jalankan prompt *Research Notes*.
4. **Eksekusi Per Video (1 Chat = 1 Video):** Jalankan `write-video-script` → `write-scene-prompts` (tinjau *scene map* sebelum lanjut) → `write-camera-video-prompts`.
5. **Produksi Aset & Editing:** Hasilkan *voiceover* di **ElevenLabs**, gambar di **Google Flow** (`Nano Banana 2.1` rasio **9:16** dengan gambar referensi antar-adegan untuk konsistensi), klip video di **Google Flow** (`Veo 3.1 Lite` / `Omni Flash 1.2`), lalu susun dengan memanfaatkan titik transisi akhir (*exit seam*) dan *caption*.
