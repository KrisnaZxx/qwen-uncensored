# Qwen3.8 Uncensored di Google Colab

Notebook untuk menjalankan [`eriktonon/qwen3.8-uncensored`](https://ollama.com/eriktonon/qwen3.8-uncensored) dengan Ollama di GPU Google Colab, lalu memakainya dari notebook atau dari aplikasi di laptop lewat API format OpenAI.

## Cara pakai

1. Upload `qwen_uncensored_colab.ipynb` ke [Google Colab](https://colab.research.google.com).
2. Pilih **Runtime → Change runtime type → T4 GPU → Save**.
3. Jalankan **sel 1** (pasang Ollama dan unduh model).
4. Jalankan **sel 2** untuk chat di notebook, atau **sel 3** untuk mendapat Base URL dan API key.

Di aplikasi laptop, pakai Base URL dan API key dari sel 3 dengan model `qwen-colab`. Keduanya berubah setiap kali sel 3 dijalankan ulang.

## Catatan

- Pakai tag `9b` di T4. Tag `27b` (sekitar 17 GB) tidak muat dan akan lambat.
- [FAQ Colab](https://research.google.com/colaboratory/faq.html) membatasi pemakaian lewat web UI lain dan remote proxy di akun gratis. Sesi bisa diputus, jadi sel 3 lebih cocok untuk akun dengan compute units.
- Jangan bagikan Base URL dan API key, dan jangan commit notebook yang masih menyimpan output sel 3.
