---
title: "Tech Watch — Selasa, 15 Des 2026"
publishDate: 2026-12-15 07:21:00
description: "DeepSeek-V4.1-Flash-1214 naik versi tanpa ganti harga, Skydive OpenAI mempercepat computer use, Gemini agent mulai rollout, dan katalog skills resmi Codex trending."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. DeepSeek-V4.1-Flash-1214

DeepSeek memperbarui model Flash-nya ke versi 1214 per 14 Desember 2026. Pengguna API tidak perlu mengubah apa pun: nama model `deepseek-flash` otomatis mengarah ke versi terbaru dengan harga yang sama. Fokus pembaruan ini adalah computer use otonom untuk tugas panjang dan parallel tool call yang memangkas waktu tunggu antar-tool, sehingga tugas agen selesai lebih cepat dengan panjang output yang mirip generasi sebelumnya.

Bagi pengembang yang menjalankan pipeline agen dengan model murah, ini kandidat yang layak diuji ulang: kemampuan coding agent dan operasi komputer naik tanpa biaya migrasi. Skor yang dilaporkan antara lain Terminal Bench 4.1 sebesar 61,1 dan OSWorld V2.1 sebesar 83,3 pada subset offline.

Sumber: [DeepSeek API Docs — changelog](https://api-docs.deepseek.com/zh-cn/updates/)

## 2. Skydive dari OpenAI

OpenAI merilis Skydive, antarmuka computer use baru di aplikasi ChatGPT desktop macOS. Berbeda dari pendekatan lama yang bergantian mengambil screenshot, Skydive men-streaming video layar secara kontinu ke model dan menerima suara sebagai aliran token audio. Hasilnya, OpenAI mengklaim kecepatan aksi lebih dari 10× lipat, dengan tugas OSWorld 2.1 selesai sekitar 2 menit dibanding 11 menit sebelumnya pada akurasi yang mirip.

Untuk siapa pun yang membangun otomasi berbasis layar, arsitektur streaming ini adalah acuan penting: latensi loop screenshot adalah bottleneck utama, dan Skydive menunjukkan cara menghilangkannya. Catatannya, akses awal terbatas untuk pengguna Pro di luar EEA/Inggris/Swiss dan Business Premium, dan gambar serta audio diklaim tidak disimpan.

Sumber: [Meet Skydive — OpenAI](https://openai.com/index/meet-skydive/)

## 3. Gemini agent

Google memperkenalkan Gemini agent, asisten proaktif dalam satu percakapan kontinu yang bisa menerima delegasi tugas latar, menyusun morning brief dari Gmail dan Calendar, serta menandai konflik jadwal atau email mendesak. Agen ini terhubung native ke aplikasi Google dan selalu meminta konfirmasi sebelum mengirim pesan, mengubah kalender, memesan, atau membayar.

Layanannya gratis, tetapi rollout awal hanya untuk akun personal di Amerika Serikat, Kanada, Australia, dan Korea Selatan. Tetap layak dipantau sebagai pembanding arah produk asisten personal: satu percakapan panjang dengan tugas latar, bukan sesi chat terpisah-pisah.

Sumber: [Gemini agent](https://gemini.google/overview/agent/)

## 4. openai/skills

Repo katalog skills resmi untuk Codex masuk daftar trending harian GitHub. Isinya adalah koleksi skill yang bisa dipakai agen coding Codex untuk tugas-tugas spesifik, mengikuti format skill yang kini dipakai banyak harness agen.

Bagi pengembang yang memelihara skill sendiri untuk agen, repo ini berguna sebagai referensi format dan pola penulisan skill resmi dari OpenAI, sekaligus bahan perbandingan dengan katalog komunitas.

Sumber: [openai/skills di GitHub](https://github.com/openai/skills)

## 5. all-uncensored-ai

Repo baru yang mengumpulkan 6.639 star dalam hitungan hari ini menjanjikan AI lokal yang sepenuhnya offline dan privat: satu perintah mengecek perangkat, memilih model berperingkat terbaik yang muat, lalu memasang dan men-tuning-nya di Ollama. Berlisensi MIT dan ditulis dengan Python.

Nilai praktisnya ada pada otomasi pemilihan model sesuai hardware, pekerjaan yang biasanya dilakukan manual dengan coba-coba. Cocok dicoba di server atau HP untuk kebutuhan inferensi lokal tanpa mengirim data keluar.

Sumber: [51bodila/all-uncensored-ai di GitHub](https://github.com/51bodila/all-uncensored-ai)

## 6. Grad

Grad adalah stack post-training open-source berlisensi MIT untuk melatih, mengevaluasi, dan merilis model kecil yang spesifik tugas dari trace produksi. Idenya: model 100M–27B parameter yang dilatih pada konteks yang tepat bisa mengalahkan model frontier untuk pekerjaan sempit seperti routing model, klasifikasi keamanan, atau embedding, dengan biaya jauh lebih murah.

Stack ini bisa jalan lokal, di-self-host di Kubernetes dengan Postgres, S3, dan Redis, atau memakai layanan Gradiated. SDK tersedia untuk Python, TypeScript, Go, dan Rust, dan CLI-nya dirancang ramah agen dengan output JSON. Statusnya masih beta, jadi API bisa berubah.

Sumber: [gradiated/grad di GitHub](https://github.com/gradiated/grad)

## 7. HarnessKG: memori hypergraph yang berevolusi untuk LLM

Paper arXiv ini menyerang masalah memori persisten LLM dari sisi harness: memori eksternal distrukturkan sebagai knowledge hypergraph, lalu dievolusi dengan loop yang memodifikasi kandidat memori, mengevaluasinya pada data validasi, dan hanya menyimpan perubahan yang terbukti menaikkan performa. Hasilnya mengungguli metode retrieval lain pada benchmark medis, kimia, dan hukum, dan hypergraph hasil evolusi bisa dipindah ke model beku kedua tanpa perubahan.

Relevansinya untuk pembangunan agen: memori bukan sekadar tempat menyimpan, tetapi artefak yang bisa dioptimasi dan diaudit. Pola seleksi berbasis bukti ini bisa ditiru untuk memori agen jangka panjang.

Sumber: [arXiv:2612.19018](https://arxiv.org/abs/2612.19018)

## 8. Keep the Receipts: ledger justifikasi untuk revisi dialog

Paper ini menunjukkan kelemahan mengejutkan: model frontier menemukan nilai yang diubah user dalam 74–81% kasus, tetapi hanya mengembalikan state yang benar pada 9–11% kasus, karena perubahan satu slot merembet ke slot turunan. Solusinya memisahkan tugas: LLM hanya melaporkan slot yang diubah tiap giliran, sedangkan ledger justifikasi simbolik mencatat alasan tiap keyakinan sehingga bisa menarik dan memulihkan keyakinan yang terdampak perubahan.

Dengan ledger ini, empat model open-source mendekati performa Opus-4.6 yang sudah di-tuning pada revisi tunggal, dengan token output jauh lebih sedikit. Pola state yang bisa di-rollback dengan catatan alasan ini relevan untuk agen apa pun yang mengelola state terstruktur.

Sumber: [arXiv:2612.18963](https://arxiv.org/abs/2612.18963)

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
