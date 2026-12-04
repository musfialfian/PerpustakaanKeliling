# AI Stickman Animation Workflow (Google Flow Omni 1.2 Flash & Claude)

Catatan dan susunan alur kerja (*workflow*) pembuatan video animasi **stickman** dengan alur cerita penuh (*full story*) menggunakan kombinasi **Claude AI**, **Google Flow**, **Google AI Studio**, dan **CapCut**.

Sumber utama: **[Bongkar Workflow Google Flow Omni 1.2 Flash untuk Bangun Channel Animasi Stickman!](https://www.youtube.com/watch?v=SJ_6Kf3Y7hM&list=WL&index=11&pp=0gcJCWMAwfN6Pr3D)** oleh **[Nalarka](https://www.youtube.com/@Nalarka)**.

---

## Ringkasan Alur Kerja

1. **Scripting & Prompting di Claude AI**
   - Unggah file *skill* melalui menu *Customize* $\rightarrow$ *Add* $\rightarrow$ *Upload skill*, lalu panggil dengan perintah `/` (contoh: *stickman master prompt*).
   - Minta ide cerita (misalnya 10 ide *short stickman* acak atau tema tertentu), pilih nomor cerita, lalu tentukan durasi, rasio aspek, dan bahasa.
   - Setelah naskah per *scene* muncul (misalnya 8 *scene* berdurasi sekitar 6 detik beserta detail visual, lokasi, dan emosi), ketik `setuju` untuk menyusun daftar karakter.
   - Opsional: tempelkan *screenshot* referensi gaya *stickman* (seperti gaya *RX Clips*) agar Claude menganalisis detail bentuk kepala hingga proporsi karakter.
   - Ketik `lanjutkan` untuk menghasilkan *prompt* referensi karakter dan *prompt* adegan per *batch* (tanpa *speech* di dalam *prompt* video agar sulih suara dibuat terpisah).

2. **Pembuatan Gambar Karakter di Google Flow**
   - Buka **[Google Flow](https://www.youtube.com/redirect?event=video_description&redir_token=QUlxb01IYllYWmllak40ZExGLUMyU0h6ZG4wY3xBQnJ0NjlsX1psT0tfMmp0bWZDRnpNTUhibjlUQ0ZOTVFaaUwxd3NnU3BuZTdkSThBZC1kWXMtdGNoMkdDUWdyMEp4a2huUVQ4LTFRVmtfellxZjRjTnphY2kzODhOWkw5T0JD&q=https%3A%2F%2Fflow.google.com%2F&v=SJ_6Kf3Y7hM)**, mulai proyek baru, tutup *popup* awal bila ada, dan gunakan mode normal (nonaktifkan *agent*).
   - Gunakan mode **Image**, rasio **9:16**, dan model **Nano Banana 2.1** (0 kredit) untuk membuat gambar tiap karakter.
   - Beri nama aset secara konsisten sesuai instruksi (misalnya `KAR1`, `KAR2`, dst.).

3. **Pembuatan Video Tiap Scene di Google Flow**
   - Pindah ke mode **Video**, rasio **9:16**, dan pilih model **Omni 1.2 Flash**.
   - Atur resolusi (`720p` sekitar 21 kredit atau `360p` sekitar 7 kredit) dan tambahkan durasi ekstra (misalnya 7 detik untuk kebutuhan 6 detik) agar lebih leluasa saat *editing*.
   - Tempel *prompt* adegan, lalu panggil karakter referensi menggunakan penanda `@` (misalnya `@KAR1`, `@KAR2`, `@KAR3`) sebelum menekan *generate*.
   - Beri nama hasil *scene* (misalnya `Scene 1` hingga `Scene 8`) lalu unduh seluruh klip.

4. **Pembuatan Voice Over di Google AI Studio**
   - Minta Claude menulis ulang naskah dengan penanda ekspresi/nada suara sebagai panduan sulih suara.
   - Buka **[Google AI Studio](https://www.youtube.com/redirect?event=video_description&redir_token=QUlxb01IWmlDMkNFZEJqLThtVGR2WGswZ1ZOUHxBQnJ0NjlrblNVNTBrWW9fSDgyblNYN0J0NmVoYjlwSGxiWTZ6X1RsQnc0TFZKRGNsUGlvTWRVZUdFY2hNdWZ4UHY5eHZYQUxQX1I4UmtHM1U3V2hmMm1aNG5OU1lkVGh6Zno4&q=https%3A%2F%2Faistudio.google.com%2Fgenerate-speech%3Fmodel%3Dgemini-3.8-flash-tts&v=SJ_6Kf3Y7hM)** dengan model **Gemini 3.8 Flash TTS**, pilih karakter suara (misalnya *Bode*), tempel naskah berekspresi, lalu *generate* dan unduh audionya.

5. **Editing & Finalisasi di CapCut**
   - Masukkan seluruh video *scene* dan file *voice over* ke *timeline* CapCut.
   - Sesuaikan potongan (*cut*) tiap *scene* dengan narasi dan panduan adegan, tambahkan musik latar (*BGM*), lalu *export*.

---

## Struktur Folder

- `skills/` — Dokumentasi atau berkas *skill* untuk memandu alur kerja di **[Claude AI](https://www.youtube.com/redirect?event=video_description&redir_token=QUlxb01IYjFYNVE1bmNQTThiYXlnMTJwS2todXxBQnJ0NjlscVBkcGpvT1F2WXpGdTU3ZTZhSjVEVEd0ZGY1bTlkdGo1N3pOdnNTQ2w2RDVYWFZnamtDRjM0akhxSmpYZGduZkpab2FyRC1oZnlwRHFkQTZEZXVjSzdKNUlVZW1W&q=https%3A%2F%2Fclaude.ai%2F&v=SJ_6Kf3Y7hM)**.
- `prompts/` — Kumpulan templat *prompt* bertahap (ide & naskah, karakter referensi, adegan video, dan *voice over* berekspresi).
- `assets/style-references/` — Tempat menyimpan tangkapan layar referensi gaya visual *stickman*.
- `docs/` — Catatan teknis tambahan terkait rasio, durasi, penggunaan kredit, dan *editing*.

---

## Tautan Terkait

- Video tutorial: **[Nalarka — Bongkar Workflow Google Flow Omni 1.2 Flash untuk Bangun Channel Animasi Stickman!](https://www.youtube.com/watch?v=SJ_6Kf3Y7hM&list=WL&index=11&pp=0gcJCWMAwfN6Pr3D)**
- File *Skill* Claude: **[Google Drive](https://www.youtube.com/redirect?event=video_description&redir_token=QUlxb01IYVM3VlMxcUxTZHMxT1oyZmwxNmZNT3xBQnJ0NjluZHZnOXFIS2pEbTJkdnh4b1QtT0o1Slp0eU1adG5NV0tHTWR5bm1kV3hYQzg4cUZaMGJhZFZOX0hiNVZFT0djVEd5dzFwT2JQYjFkUDV6ZEN5NEl3WTA2cEVIOXFy&q=https%3A%2F%2Fdrive.google.com%2Fdrive%2Ffolders%2F1KeFrwhI0oidcCuZA4gbXI6lQRZY8jnhc%3Fusp%3Dsharing&v=SJ_6Kf3Y7hM)** | **[Dropbox](https://www.youtube.com/redirect?event=video_description&redir_token=QUlxb01IYWtTcUJsVVhlckt5VDdodm80OFRQYXxBQnJ0NjltY2xaUk43SF8tcV9mMWJZeW8wbm5lNFAyZTBlQmFDV2JHQ2MzZVp6OWpYdnhsQlhZd292OUxNbGpWR3dQTjVsSkEwWDhkWUM0UTNSN3hFY2VnNnRZbmFTY2t2el8x&q=https%3A%2F%2Fwww.dropbox.com%2Fscl%2Ffo%2Fn24u67tpvep431xirznho%2FAHzxQ7EA7gO6JnYNdhNNR4g%3Frlkey%3D5gg7fzz7cv7kzp6in9v8c0r18%26st%3Dkslzhfid%26dl%3D0&v=SJ_6Kf3Y7hM)**
- Platform: **[Claude AI](https://www.youtube.com/redirect?event=video_description&redir_token=QUlxb01IYjFYNVE1bmNQTThiYXlnMTJwS2todXxBQnJ0NjlscVBkcGpvT1F2WXpGdTU3ZTZhSjVEVEd0ZGY1bTlkdGo1N3pOdnNTQ2w2RDVYWFZnamtDRjM0akhxSmpYZGduZkpab2FyRC1oZnlwRHFkQTZEZXVjSzdKNUlVZW1W&q=https%3A%2F%2Fclaude.ai%2F&v=SJ_6Kf3Y7hM)** • **[Google Flow](https://www.youtube.com/redirect?event=video_description&redir_token=QUlxb01IYllYWmllak40ZExGLUMyU0h6ZG4wY3xBQnJ0NjlsX1psT0tfMmp0bWZDRnpNTUhibjlUQ0ZOTVFaaUwxd3NnU3BuZTdkSThBZC1kWXMtdGNoMkdDUWdyMEp4a2huUVQ4LTFRVmtfellxZjRjTnphY2kzODhOWkw5T0JD&q=https%3A%2F%2Fflow.google.com%2F&v=SJ_6Kf3Y7hM)** • **[Google AI Studio](https://www.youtube.com/redirect?event=video_description&redir_token=QUlxb01IWmlDMkNFZEJqLThtVGR2WGswZ1ZOUHxBQnJ0NjlrblNVNTBrWW9fSDgyblNYN0J0NmVoYjlwSGxiWTZ6X1RsQnc0TFZKRGNsUGlvTWRVZUdFY2hNdWZ4UHY5eHZYQUxQX1I4UmtHM1U3V2hmMm1aNG5OU1lkVGh6Zno4&q=https%3A%2F%2Faistudio.google.com%2Fgenerate-speech%3Fmodel%3Dgemini-3.8-flash-tts&v=SJ_6Kf3Y7hM)**
