# Notebook 2: Prompt Techniques

## Sumber yang Dimasukkan
- Dokumentasi resmi Google saja: panduan resmi *prompting* untuk `Nano Banana` (gambar), `Gemini Omni` dan `Veo` (video), serta halaman bantuan `Google Flow`.
- Hindari blog pihak ketiga agar seluruh aturan berasal langsung dari dokumentasi resmi.

## Aturan Pemakaian
- Jalankan **satu kali** untuk mengekstrak aturan dasar (atau jalankan ulang ketika model/dokumentasi diperbarui).

## Prompt NotebookLM
```text
You are a prompting-technique analyst. Use ONLY the official documentation in this notebook.
Give me a Prompt Rules Brief for making stylized 3D, character-free, vertical 9:16 scenes in Google Flow: images first, then 6-second image-to-video clips with simple motion. 400 words max.

Sections:
1. Image prompt formula: the order of elements the docs recommend (subject, setting, style, lighting, camera, composition), one line each.
2. Consistent look across scenes: what the docs say about style wording, reference images and repeating style text.
3. Video prompt formula for animating an existing image: the motion and camera terms the docs list, how to describe one simple move, and clip length limits.
4. What to avoid: anything the docs say causes artifacts or failures.
5. Starter templates: one image prompt template and one video prompt template, using [brackets] for the parts to fill.

Mark anything the docs do not state as "not in docs". Do not add advice from outside the sources.
```
