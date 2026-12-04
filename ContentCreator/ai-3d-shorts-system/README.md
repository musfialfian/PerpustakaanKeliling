# AI 3D Shorts Production System (NotebookLM + Gemini Skills)

Sistem produksi terstruktur untuk membuat video pendek animasi 3D semi-realistis (*explainer shorts*) menggunakan **NotebookLM**, **Gemini Skills**, **Google Flow** (`Nano Banana 2.1`, `Veo 3.1 Lite`, `Omni Flash 1.2`), dan **ElevenLabs**.

> **Sumber utama:** [NotebookLM +Gemini Skills: I Built an Ai 3D Shorts System (FREE)](https://www.youtube.com/watch?v=SqhlcILbZ1s) oleh Tool Drop.

---

## Struktur Repositori

```text
ai-3d-shorts-system/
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
```

---

## Arsitektur Sistem

Sistem ini memisahkan **Basis Pengetahuan (NotebookLM)** dan **Mesin Eksekusi (Gemini Skills)** sehingga setiap video baru tidak perlu dimulai dari nol dan karakter maupun gaya visual tetap konsisten antar-adegan.

| Komponen | Peran | Sumber / Keterkaitan | Siklus Pemakaian |
| :--- | :--- | :--- | :--- |
| **Notebook 1: Hooks and Script Patterns** | Ekstraksi struktur *hook*, ritme, retensi, dan gaya bahasa | 10–15 tautan video dari 1 kanal referensi + 3–4 panduan *hook* | Sekali setup (simpan output) |
| **Notebook 2: Prompt Techniques** | Ekstraksi aturan prompt & batasan teknis model | Dokumentasi resmi Google saja (`Nano Banana`, `Veo`, `Gemini Omni`, `Google Flow`) | Sekali setup (simpan output) |
| **Notebook 3: Fact Vault** | Riset fakta, angka pasti, analogi, miskonsepsi, dan konflik data | *Web Fast Research* per topik (sumber kredibel) | Setiap video (hapus sumber & bersihkan chat lama) |
| **Skill: `write-video-script`** | Menyusun judul, narasi *voiceover*, ide visual, dan *caption words* | Terhubung ke *Hooks and Script Patterns* + input *Fact Vault* | 1 chat per video |
| **Skill: `write-scene-prompts`** | Menyusun *Scene Map* dan prompt gambar vertikal 9:16 (teks saja) | Terhubung ke *Prompt Techniques* + output naskah | 1 chat per video |
| **Skill: `write-camera-video-prompts`** | Menyusun prompt gerakan kamera/video & panduan *editing* | Terhubung ke *Prompt Techniques* + output *scene prompts* | 1 chat per video |

---

## Panduan Penggunaan Lengkap

### Tahap 1: Setup Sekali Pakai
1. Buat 3 notebook di **NotebookLM** (`Hooks and Script Patterns`, `Prompt Techniques`, dan `Fact Vault`) lalu jalankan prompt dari folder `notebooklm-prompts/`.
2. Buka **Gemini** > **Customize** > **Skills**, lalu unggah ketiga paket skill pada folder `gemini-skills/` (masing-masing folder skill dapat di-ZIP).
3. Tautkan notebook ke masing-masing skill:
   - `write-video-script` -> tautkan `Hooks and Script Patterns`
   - `write-scene-prompts` -> tautkan `Prompt Techniques`
   - `write-camera-video-prompts` -> tautkan `Prompt Techniques`
   - *Jangan tautkan `Fact Vault` ke skill mana pun karena isinya berubah setiap ganti topik.*

### Tahap 2: Produksi Per Video (1 Chat = 1 Video)
1. **Riset (`Fact Vault`):** Hapus sumber & riwayat chat sebelumnya -> jalankan *Web Fast Research* -> impor sumber terpilih -> jalankan prompt *Research Notes*.
2. **Penulisan Skrip (`@write-video-script`):** Buka chat baru di Gemini, panggil `@write-video-script`, tempel topik + hasil *Research Notes*.
3. **Perencanaan Adegan & Prompt Gambar (`@write-scene-prompts`):** Panggil `@write-scene-prompts`, tempel blok skrip. Periksa tabel **Scene Map** terlebih dahulu sebelum menyetujui pembuatan prompt gambar.
4. **Prompt Video & Panduan Editing (`@write-camera-video-prompts`):** Panggil `@write-camera-video-prompts`, tempel hasil teks dari langkah sebelumnya.
5. **Generasi Aset:**
   - **Audio:** Hasilkan narasi 5 bagian di **ElevenLabs**.
   - **Gambar:** Buka **Google Flow** (`Nano Banana 2.1`, rasio **9:16**). Gunakan gambar Adegan 1 sebagai *reference image* untuk adegan berikutnya agar wajah/karakter dan latar konsisten.
   - **Video:** Gunakan `Veo 3.1 Lite` (720p, 8 detik, 10 kredit/klip = 50 kredit untuk 5 klip) atau `Omni Flash 1.2` (8 kredit/klip). Masukkan gambar adegan sebagai *starting frame* beserta prompt videonya.
6. **Editing:** Susun 5 klip sesuai urutan *voiceover*. Gunakan **Exit Seam** (gelap, kilatan cahaya, atau kepulan asap) di akhir klip sebagai titik potong/transisi, lalu tambahkan *caption* kata demi kata.
