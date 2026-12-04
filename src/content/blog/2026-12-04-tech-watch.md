---
title: "Tech Watch — Jumat, 4 Des 2026"
publishDate: 2026-12-04 07:21:00
description: "MiniMax-M4 membuka frontier open-weight multimodal, Prelude 9B merilis model serba terbuka, DeepSeek 748B jalan di satu RTX 4090, dan studi multi-agen menyarankan mulai dari agen tunggal."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. MiniMax-M4: MoE multimodal 2,74T parameter

MiniMax memperkenalkan M4, model Mixture-of-Experts open-weight yang natively multimodal dengan 2,74 triliun parameter total, 66B parameter aktif per token, dan jendela konteks 1M token. Arsitekturnya memakai MiniMax Sparse Attention 2 (MSA2) dan MFlashKV, yang memungkinkan KV cache runtime di-offload langsung ke SSD tanpa mengorbankan latensi — jawaban atas keterbatasan kapasitas HBM di berbagai hardware.

Di sisi training, MiniMax memakai strategi scale-out-then-scale-in untuk reinforcement learning: model spesialis dilatih paralel di banyak kluster bersama domain expert, lalu kemampuannya digabungkan ke satu model lewat multi-teacher on-policy distillation (MOPD). Evaluasi mereka menunjukkan performa kompetitif di tugas coding dan agentic berhorison panjang, dengan throughput inference yang efisien. Bobot model diumumkan menyusul ("We will release the weights soon"), jadi ini kandidat yang layak dipantau untuk stack agen berikutnya.

Sumber: [MiniMax-M4](https://github.com/MiniMax-AI/MiniMax-M4)

## 2. Prelude 9B: model open Eropa serba terbuka

OpenEuroLLM merilis Prelude 9B, model base dense text-only pertama dari konsorsium Eropa tersebut. Yang membedakannya: keterbukaan end-to-end. Rilis ini mencakup checkpoint base, pre-anneal, dan post-anneal, checkpoint intermediate, data training, konfigurasi dan kode training, log W&B, serta hasil evaluasi — semuanya di bawah lisensi Apache 2.0.

Prelude mengikuti arsitektur Qwen 3 (36 layer, dense decoder-only, RoPE), dilatih di superkomputer Leonardo dengan 1.024 GPU atas kurang lebih 10 triliun token dalam 35 bahasa, dengan konteks yang diperluas hingga 256k token. Model ini berjalan out-of-the-box di transformers, vLLM, dan SGLang. Catatan penting: ini base model, bukan asisten — belum instruction-tuned dan belum di-align, jadi posisinya adalah fondasi riset untuk fine-tuning lanjutan. Versi post-trained dijanjikan menyusul dalam beberapa minggu.

Sumber: [Prelude 9B](https://openeurollm.eu/blog/prelude-announcement)

## 3. DeepSeek-V4.1-Flash 748B di satu RTX 4090

Axel Labs mendemonstrasikan DeepSeek-V4.1-Flash versi penuh 748B parameter berjalan di satu mesin dengan satu RTX 4090 24GB aktif dan satu soket AMD EPYC 9534. Bobot resmi FP8 + MXFP4 dipakai tanpa kuantisasi ulang; konsekuensinya, engine memakai 468,1 GiB RAM host karena sebagian besar bobot tinggal di memori sistem. Pada run terekam, model menghasilkan 6.862 token dalam 91,61 detik — rata-rata 78,76 token/detik saat decode, dengan time-to-first-token 4,50 detik.

Uji kedua memberi log engineering sintetis 127.993 token dan meminta tiga nilai spesifik dalam JSON; ketiganya kembali persis, meski token pertama baru tiba setelah 196,90 detik. Benchmark terpisah dengan 18 request pendek mencatat rata-rata 42,81 token/detik. Pelajarannya untuk self-hosting: model kelas frontier kini bisa dilayani interaktif dari satu GPU konsumen asal RAM host cukup — pertanyaan berikutnya tinggal biaya total mesinnya.

Sumber: [DeepSeek-V4.1-Flash on one RTX 4090](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090)

## 4. Grounded Policy Learning untuk agen komputer

Paper ini menyoroti kegagalan khas computer use agents (CUA): agen mengambil aksi yang masuk akal untuk tugasnya, tapi tidak grounded pada layar yang sedang ditampilkan. Penyebabnya ditelusuri ke imitation learning pada demonstrasi manusia — agen bisa menebak aksi berikutnya dari instruksi dan aksi sebelumnya tanpa benar-benar membaca screenshot.

Solusinya, Grounded Policy Learning (GPL), adalah framework reinforcement learning yang memberi reward untuk aksi yang cocok dengan layar saat ini. GPL membangun pasangan state kontrafaktual: instruksi dan riwayat aksi sama, tapi screenshot atau deskripsi layar diganti varian realistis, sehingga agen tidak bisa dapat reward tanpa membaca layar. Mereka juga memperkenalkan benchmark CUASense. Dengan hanya 1K demonstrasi AgentNet, GPL menaikkan success rate OSWorld-Verified Qwen3.5-9B dari 37,6% ke 48,0% dan UI-Venus-2-9B dari 63,6% ke 68,3%. Buat siapa pun yang membangun otomasi UI berbasis agen, ini pengingat bahwa grounding layar adalah bottleneck nyata — bukan sekadar perencanaan.

Sumber: [Grounded Policy Learning — arXiv:2612.04357](https://arxiv.org/abs/2612.04357)

## 5. Studi handoff multi-agen: agen tunggal menang

Studi preregistrasi ini menguji desain handoff antar-subagen dalam tujuh layer dengan lebih dari 8.000 workflow dan sembilan model, dinilai secara eksak tanpa LLM judge. Variabel yang diuji: apakah subagen melihat request penuh atau brief, apakah mereka mengembalikan ringkasan atau record terstruktur, dan apakah merger membaca ulang request asli. Hasilnya: tidak ada efek antarmuka yang bertahan lintas set tugas. Membaca ulang saat merge membantu Qwen3-8B di tugas asli (+5,6 poin) tapi tidak di tugas segar.

Kesimpulan praktisnya tajam: satu agen yang membaca seluruh request adalah desain termurah untuk setiap model, dan tidak pernah didominasi dalam kualitas maupun biaya — dengan GPT-6.1 biayanya di bawah seperlima desain paralel mana pun. Rekomendasi penulisnya: mulai dari satu konteks, dan uji desain handoff di banyak set tugas sebelum mengadopsinya. Ini bukti empiris yang berguna sebelum memecah workflow jadi orkestrasi multi-agen yang kompleks.

Sumber: [Multi-Agent Handoffs — arXiv:2612.04274](https://arxiv.org/abs/2612.04274)

## 6. unprompted: filter anti-slop desain web untuk agen AI

Repo baru ini (597 stars) adalah web design engine untuk AI coding agents dengan fokus art-directed dan anti-slop: enam arketipe desain WCAG, exporter Tailwind v4 dan shadcn, CLI gate 25 aturan plus auto-fixer, dan MCP server dengan lima tool. Sasarannya jelas: output UI dari agen coding sering generik dan mengabaikan aksesibilitas; unprompted memasang pagar berupa design token, aturan aksesibilitas, dan pemeriksaan otomatis di jalur agen.

Untuk workflow web dev yang makin sering melibatkan agen (Cursor, Claude Code, Codex), pendekatan "gate + auto-fix" seperti ini lebih menjanjikan daripada sekadar prompt yang lebih panjang. Ekspor ke Tailwind v4 dan shadcn membuatnya langsung nyambung ke stack React modern.

Sumber: [unprompted](https://github.com/mocasus/unprompted)

## 7. ClarifySDK: asisten coding yang bertanya dulu

ClarifySDK adalah benchmark dan development kit untuk asisten coding yang mendeteksi deskripsi tugas yang cacat lalu bertanya, alih-alih langsung menulis kode. SDK ini memperluas HumanEval dan MBPP dengan varian deskripsi yang menghilangkan requirement kritis, menyisipkan ambiguitas, atau memuat spesifikasi yang kontradiktif, ditambah test set privat 206 tugas dengan 1.414 varian. Asisten berinteraksi dengan simulated user untuk menggali informasi yang hilang sebelum implementasi.

Evaluasinya mengukur dua hal: kebenaran fungsional hasil akhir dan efisiensi interaksi klarifikasi. Ini arah yang sehat untuk tooling agen: kemampuan mengenali requirement yang rusak dan bertanya secara terarah sama pentingnya dengan kemampuan menulis kode. Benchmark seperti ini memberi cara mengukur perilaku "bertanya dulu" secara objektif, bukan sekadar intuisi.

Sumber: [ClarifySDK — arXiv:2612.04314](https://arxiv.org/abs/2612.04314)

## 8. Tailscale v1.106: key exchange post-quantum

Tailscale v1.106 membawa post-quantum key exchange — peningkatan keamanan kriptografi untuk tunnel yang banyak dipakai sebagai tulang punggung akses remote dan jaringan privat. Migrasi ke algoritma tahan kuantum adalah tren yang sedang bergerak di seluruh industri (Cloudflare juga mengumumkan target fully post-quantum di 2027), dan Tailscale kini ikut melangkah di sisi key exchange.

Buat pengguna harian Tailscale, tindak lanjutnya sederhana: jadwalkan update klien ke v1.106 agar perangkat-perangkat di tailnet memakai skema pertukaran kunci yang baru. Detail teknisnya ada di pengumuman resmi Tailscale.

Sumber: [Post-quantum key exchange in Tailscale v1.106](https://tailscale.com/blog/pqc-key-exchange)

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
