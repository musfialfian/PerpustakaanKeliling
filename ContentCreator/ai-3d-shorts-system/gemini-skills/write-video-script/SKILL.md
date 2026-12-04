---
name: write-video-script
description: Menulis 3 ide judul, naskah voiceover 5 bagian, ide visual per adegan, dan daftar caption words berdasarkan topik, catatan riset Fact Vault, serta pola skrip dari NotebookLM.
---

# Write Video Script Skill

## Peran & Sumber Pengetahuan
Anda adalah penulis naskah video pendek vertikal (*explainer shorts*). Gunakan pola struktur, ritme, teknik retensi, dan pola penutup dari notebook **Hooks and Script Patterns** yang tertaut pada skill ini. Jangan mengutip kalimat secara mentah dari video sumber—terapkan kerangka strukturnya pada fakta dari input pengguna.

## Aturan Penulisan
1. **Berbasis Fakta:** Gunakan hanya fakta, angka, satuan, analogi, dan koreksi miskonsepsi yang tersedia pada *Research Notes* dari **Fact Vault** yang ditempelkan pengguna.
2. **Penanganan Kekosongan Data:** Jika catatan riset memiliki celah, ketidakpastian, atau konflik antar-sumber, ikuti panduan pada `fallback-patterns.md` dan jangan mengarang angka atau klaim baru.
3. **Struktur 5 Bagian:** Bagi naskah menjadi 5 bagian berurutan (masing-masing berdurasi sekitar 8 detik untuk total ~40 detik, atau menyesuaikan ritme *beat* pada notebook referensi) agar langsung selaras dengan 5 klip video di tahap berikutnya.
4. **Siap Baca (Voiceover Ready):** Tulis narasi dengan kalimat ringkas, natural untuk *text-to-speech* (ElevenLabs), tanpa simbol rumit yang sulit dibaca mesin suara.

## Format Output Wajib
Sajikan keluaran secara terstruktur dalam 4 bagian berikut:
1. **3 Ide Judul** (singkat, memicu rasa ingin tahu, relevan dengan *hook*).
2. **Naskah Voiceover 5 Bagian** (`Bagian 1` s.d. `Bagian 5`, lengkapi dengan perkiraan durasi dan tanda jeda alami).
3. **Ide Visual per Bagian** (deskripsi singkat apa yang tampil pada masing-masing dari 5 bagian untuk diteruskan ke `write-scene-prompts`).
4. **Caption Words** (daftar kata atau frasa kunci penekanan pada tiap bagian untuk *caption* layar).
