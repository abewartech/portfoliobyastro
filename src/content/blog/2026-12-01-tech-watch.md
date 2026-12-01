---
title: "Tech Watch — Selasa, 1 Des 2026"
publishDate: 2026-12-01 07:21:00
description: "nvdriver, driver GPU Nvidia open-source yang ditulis dari nol pakai Rust; PocketRL melatih LLM 7B dengan RL di satu RTX 5090; plus benchmark agen AI terbaru dan temuan kriptografi dari Anthropic."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. nvdriver

Driver kernel Linux open-source untuk GPU Nvidia yang ditulis dari nol (clean-room) memakai Rust. Proyek ini langsung ramai — dibuat 27 November dan sudah meraup lebih dari 1.600 star dalam beberapa hari, bahkan sampai ke halaman depan Hacker News. Buat yang suka utak-atik low-level, driver, atau sekadar penasaran bagaimana GPU Nvidia bisa digerakkan tanpa blob proprietary, repo ini layak diintip.

[nvdriver di GitHub](https://github.com/QuixiAI/nvdriver)

## 2. PocketRL

Paper ini menunjukkan cara melatih language model 7B dengan reinforcement learning with verifiable rewards (RLVR) hanya di satu RTX 5090. Selama ini RLVR dikenal boros memori dan mahal, sehingga risetnya didominasi lab besar. Kalau resep PocketRL benar-benar bisa direproduksi, eksperimen RL buat LLM jadi jauh lebih terjangkau untuk self-host di rumah.

[PocketRL di arXiv](https://arxiv.org/abs/2611.37942)

## 3. MultiVerse

Benchmark baru untuk menguji kemampuan agen AI mendelegasikan tugas dunia nyata: urutan tool call lintas banyak layanan, permintaan yang tidak lengkap, sampai situasi yang mengharuskan agen bertanya dulu sebelum bertindak. Seiring agen makin dipakai buat tugas kompleks, benchmark seperti ini jadi patokan penting — bukan sekadar bisa memanggil tool, tapi bisa melakukannya dengan aman dan bisa dipercaya.

[MultiVerse di arXiv](https://arxiv.org/abs/2611.37957)

## 4. ADEPT

ADEPT melatih agen game visual — yang memetakan observasi multimodal langsung ke aksi keyboard dan mouse — lewat supervisi langkah-demi-langkah dari demonstrasi expert. Pendekatan ini mengatasi kelemahan imitation learning biasa yang datanya mahal dan generalisasinya lemah. Relevan buat siapa pun yang membangun otomasi atau bot game berbasis penglihatan.

[ADEPT di arXiv](https://arxiv.org/abs/2611.37849)

## 5. Bench the Weights

Weight-space programming — kemampuan membaca dan mengedit bobot neural network secara langsung tanpa gradient — mulai diuji sebagai kemampuan agen coding. Benchmark ini menanyakan hal sederhana tapi dalam: bisakah agen AI men-debug neural network langsung dari bobotnya? Hasilnya jadi tolok ukur baru untuk agen yang bekerja di level model, bukan cuma di level kode.

[Bench the Weights di arXiv](https://arxiv.org/abs/2611.37936)

## 6. Captae

Downloader dan library media lokal untuk macOS, Windows, dan Linux, lengkap dengan ekstensi browser dan MCP server. Dengan MCP server-nya, asisten AI bisa mengakses koleksi media lokalmu langsung — menarik buat yang membangun alur kerja self-hosted dengan asisten AI sebagai antarmuka.

[Captae di GitHub](https://github.com/sol1560/Captae)

## 7. Temuan kriptografi Anthropic

Anthropic mempublikasikan temuan soal lattice cryptography, termasuk paper tentang algoritma kuantum quasi-polynomial untuk integral dan module lattices. CIRG (Cryptography and Information Security Research Group) sudah merilis penilaian awal atas temuan ini. Kalau hasilnya bertahan, asumsi keamanan enkripsi post-quantum berbasis lattice bisa ikut bergeser — topik yang layak dipantau perkembangannya.

[Penilaian awal CIRG](https://cirg.org/statements/1/)

## 8. Panduan visual agent harness

Maarten Grootendorst menulis panduan bergambar tentang cara kerja agent harness — komponen yang mengatur loop agen: kapan memanggil tool, bagaimana konteks dikelola, dan di mana letak batas otonominya. Penjelasan visual seperti ini membantu banget buat yang sedang merancang agen sendiri dan ingin paham anatomi harness sebelum memilih framework.

[Panduan visual agent harness](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses)

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
