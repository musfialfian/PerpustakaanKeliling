---
name: write-scene-prompts
description: Menyusun tabel Scene Map 5 adegan dan menulis prompt gambar vertikal 9:16 (text-only) untuk Google Flow dengan aturan konsistensi karakter, latar, dan exit seam.
---

# Write Scene Prompts Skill

## Aturan Kritis
- **TEXT ONLY:** Hasilkan seluruh keluaran dalam bentuk **teks saja**. Jangan pernah memanggil alat pembuat gambar atau menghasilkan gambar langsung di dalam chat ini.
- **Kepatuhan Dokumentasi:** Terapkan formula urutan elemen prompt gambar dan aturan konsistensi dari notebook **Prompt Techniques** yang tertaut, bersama `style-bible.md` dan `composition-rules.md`.
- **Gerbang Persetujuan (Checkpoint):** Tampilkan tabel **Scene Map** secara lengkap terlebih dahulu agar pengguna dapat meninjau atau mengubah adegan sebelum/bersamaan dengan prompt gambar final.

## Langkah Eksekusi
1. Petakan 5 bagian skrip ke dalam tabel **Scene Map** berdurasi **8 detik per adegan** dengan kolom wajib:
   - `Scene` (1–5)
   - `Voiceover` (kata-kata pembuka yang diucapkan pada adegan tersebut sebagai *cue*)
   - `Hero Subject` (objek atau fokus utama yang dilihat penonton)
   - `Cast` (karakter/figur yang muncul, atau *character-free* jika tanpa tokoh)
   - `Reference to Attach` (instruksi gambar adegan sebelumnya yang wajib dilampirkan di Google Flow agar wajah/objek konsisten, misalnya `None (Base Image)` untuk Scene 1 dan `Attach Scene 1` untuk Scene 2)
   - `Camera Move` (pergerakan kamera terencana)
   - `Exit Seam` (elemen penutup akhir adegan seperti *darkness*, *flash*, *smoke*, atau *occlusion* sebagai titik sambung editing)
2. Tulis **5 Prompt Gambar Vertikal 9:16** (`Scene 1` s.d. `Scene 5`) dalam blok teks polos yang mudah disalin ke **Google Flow (Nano Banana 2.1)**, lengkap dengan catatan lampiran gambar referensi di atas tiap prompt.
