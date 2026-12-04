# AI 3D Shorts System

<iframe width="560" height="315" src="https://www.youtube.com/embed/SqhlcILbZ1s?si=daGcTnjxEMYurkRr" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Sistem produksi terstruktur untuk membuat video pendek animasi 3D semi-realistis (*explainer shorts* berdurasi ~40 detik dari 5 adegan x 8 detik) dengan konsistensi karakter, latar, dan transisi antar klip menggunakan **NotebookLM**, **Gemini Skills**, **ElevenLabs**, dan **Google Flow**.

> **Catatan:** *Fact Vault* **tidak** ditautkan secara permanen ke skill manapun agar riset setiap topik tetap terpisah. Tempelkan catatan riset secara manual di awal setiap chat baru per video.

## Arsitektur Sistem

1. **Knowledge Layer (NotebookLM)**
   - **Hooks and Script Patterns:** Menyimpan 10–15 tautan video referensi untuk mengekstrak pola *hook* dan struktur cerita (bukan menjiplak naskah).
   - **Prompt Techniques:** Menyimpan panduan resmi *prompting* untuk model gambar dan video agar instruksi sesuai dokumentasi model.
   - **Fact Vault:** Wadah riset per topik via *Fast Research* untuk menyusun catatan fakta, perbedaan antar sumber, dan klaim yang harus dihindari.

2. **Execution Layer (Gemini Skills — 1 Chat per Video)**
   - `write-video-script` (terhubung ke *Hooks and Script Patterns* + input riset manual): Menghasilkan 3 ide judul, naskah *voiceover* 5 bagian, ide visual, dan kata kunci *caption*.
   - `write-scene-prompts` (terhubung ke *Prompt Techniques*): Menyusun **Scene Map** (5 adegan x 8 detik) dengan aturan wajib `TEXT ONLY` sebelum membuat *prompt* gambar dan aturan lampiran gambar referensi.
   - `write-camera-video-prompts` (terhubung ke *Prompt Techniques*): Menghasilkan *prompt* gerakan kamera/video serta instruksi transisi berdasarkan *exit seams* (titik akhir seperti gelap, kilatan cahaya, atau asap).

3. **Asset Generation & Editing**
   - **Voiceover:** Hasilkan narasi dari naskah 5 bagian di ElevenLabs (paket gratis untuk non-komersial; paket berbayar untuk video termonetisasi).
   - **Images (9:16):** Buat aset di Google Flow menggunakan **Nano Banana 2.1**, lampirkan gambar sebelumnya sebagai referensi untuk menjaga konsistensi wajah/karakter dan lokasi.
   - **Video Clips (8 detik):** Hasilkan klip di Google Flow menggunakan **Veo 3.1 Lite** (720p, 10 kredit/klip = 50 kredit untuk 5 klip, sesuai batas 50 kredit harian gratis) atau **Omni Flash 1.2** (360p, 8 kredit/klip; *upscale* ke 720p memerlukan minimal paket Plus).
   - **Editing:** Susun 5 klip sesuai urutan *voiceover*, potong/sambung pada titik *exit seams* (*straight cut* atau *short dissolve*), lalu tambahkan *caption* satu kata per waktu.

## Struktur Direktori

```text
ai-3d-shorts-system/
├── README.md
├── .gitignore
├── docs/
│   ├── 01-setup-notebooklm.md
│   ├── 02-setup-gemini-skills.md
│   ├── 03-google-flow-production.md
│   └── 04-editing-exit-seams.md
├── notebooklm/
│   ├── 01-hooks-and-script-patterns/
│   │   ├── prompt-extract-patterns.md
│   │   └── reference-channels.txt
│   ├── 02-prompt-techniques/
│   │   ├── prompt-extract-guidelines.md
│   │   └── official-guides-links.md
│   └── 03-fact-vault/
│       ├── prompt-01-fast-research.md
│       └── prompt-02-synthesis-and-guardrails.md
├── skills/
│   ├── write-video-script/
│   │   ├── SKILL.md
│   │   └── references/
│   │       └── output-format-template.md
│   ├── write-scene-prompts/
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── visual-style-guide.md
│   │       └── scene-map-schema.md
│   └── write-camera-video-prompts/
│       ├── SKILL.md
│       └── references/
│           ├── camera-movements.md
│           └── exit-seams-transitions.md
├── dist/
│   ├── write-video-script.zip
│   ├── write-scene-prompts.zip
│   └── write-camera-video-prompts.zip
├── scripts/
│   └── build-skills.sh
└── examples/
    └── ww2-ghost-army-tanks/
        ├── 01-fact-vault-notes.md
        ├── 02-script-output.md
        ├── 03-scene-map-and-image-prompts.md
        └── 04-video-prompts-and-edit-notes.md
