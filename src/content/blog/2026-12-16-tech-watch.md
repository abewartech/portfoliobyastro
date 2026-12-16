---
title: "Tech Watch — Rabu, 16 Des 2026"
publishDate: 2026-12-16 07:21:00
description: "freefall jadi alternatif open-source Skydive, Gemini Decision 2 mempercepat routing multimodal, Omega menawarkan framework agen self-improving, dan Decepticon memuncaki GitHub trending."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. freefall

Sehari setelah OpenAI memperkenalkan Skydive, muncul freefall: alternatif open-source untuk agen suara dan layar di macOS. Pengguna cukup berbicara, lalu agen mengklik dan menjalankan aksi di layar. Bedanya dengan Skydive, freefall tidak terkunci ke satu model — ia dirancang bekerja dengan model apa pun, dan dalam sepekan sudah mengumpulkan sekitar 6.545 star di GitHub.

Bagi pengembang yang membangun otomasi desktop, ini bahan uji yang menarik: loop persepsi-aksi berbasis layar bisa dievaluasi tanpa bergantung pada akses terbatas model frontier, dan model di belakangnya bisa diganti sesuai biaya dan latensi.

Sumber: [walidboulanouar/freefall — GitHub](https://github.com/walidboulanouar/freefall)

## 2. Gemini Decision 2

Google merilis Gemini Decision 2, upgrade untuk Decisions API-nya. Rilis ini menjanjikan routing multimodal yang lebih cepat, latensi lebih rendah, dan dukungan konteks hingga 256K, dengan peningkatan pada tugas long-context, multimodal, dan routing.

API keputusan semacam ini relevan untuk pipeline agen: sebelum memanggil model besar yang mahal, sebuah lapisan routing yang cepat bisa memutuskan model, tool, atau jalur mana yang tepat untuk tiap permintaan. Konteks 256K membuat keputusan itu bisa mempertimbangkan riwayat percakapan dan dokumen yang jauh lebih panjang.

Sumber: [Gemini Decision 2 — Google Blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)

## 3. Omega

Omega adalah framework open-source berlisensi Apache-2.0, ditulis dalam TypeScript, untuk membangun agen otonom jangka panjang yang bisa memperbaiki dirinya sendiri (self-improving), termasuk kerja dalam tim agen. Dalam sepekan repo ini mengumpulkan sekitar 880 star.

Stack TypeScript membuatnya dekat dengan ekosistem Node.js yang sudah umum dipakai full-stack developer. Konsep agen yang berjalan lama dan belajar dari pengalamannya sendiri adalah arah yang sedang dikejar banyak framework, dan Omega layak masuk daftar perbandingan sebelum membangun harness agen sendiri dari nol.

Sumber: [future-agi/omega — GitHub](https://github.com/future-agi/omega)

## 4. GeminiDock

GeminiDock mengubah aplikasi Gemini di macOS (mode tugas) menjadi sub-agen CLI dan MCP yang berjalan murni di latar belakang tanpa popup. Hasilnya, alat seperti Antigravity, Codex, Claude Code, dan Cursor bisa memanggil Gemini lokal sebagai sub-agen lewat antarmuka standar MCP.

Pola ini menarik untuk memanfaatkan kuota dan kemampuan aplikasi desktop yang sudah terpasang, tanpa integrasi API terpisah. Di sisi lain, ketergantungan pada perilaku aplikasi desktop membuatnya rapuh terhadap perubahan UI — trade-off yang perlu diuji sebelum dipakai di workflow serius.

Sumber: [hejingzhouai/geminidock — GitHub](https://github.com/hejingzhouai/geminidock)

## 5. Decepticon

Decepticon adalah agen hacking otonom untuk red team, dan hari ini memuncaki GitHub trending dengan tambahan sekitar 1.685 star dalam sehari (total sekitar 16.006 star). Repo Python ini mengotomatiskan peran penyerang dalam pengujian keamanan.

Untuk pengembang web, alat red-team otonom seperti ini berguna sebagai cermin: menjalankan agen penyerang terhadap aplikasi sendiri di lingkungan uji bisa mengungkap celah yang luput dari checklist manual. Tentu saja penggunaannya harus terbatas pada sistem milik sendiri atau yang izin pengujiannya jelas.

Sumber: [BitterSecurity/Decepticon — GitHub](https://github.com/BitterSecurity/Decepticon)

## 6. BigRabbit

Paper arXiv ini membahas serving model mixture-of-experts (MoE) secara lokal di GPU konsumen untuk banyak pengguna dan agen paralel sekaligus. Masalahnya: bobot model MoE melebihi memori GPU, sehingga engine lokal hanya menyimpan cache expert di GPU, dan permintaan konkuren membuat cache itu berebut.

BigRabbit mengusulkan batching dinamis dengan ukuran yang disesuaikan (right-sized) agar serving konkuren tetap efisien. Ini relevan bagi siapa pun yang ingin self-host model besar untuk melayani beberapa agen sekaligus tanpa GPU data-center.

Sumber: [BigRabbit — arXiv](https://arxiv.org/abs/2612.22935)

## 7. Auditing the Winner

Praktik umum pada coding agent: jalankan tugas beberapa kali, lalu model penilai (critic) memilih trajectory terbaik untuk disimpan. Paper ini mengaudit pilihan tersebut terhadap test suite asli proyek pada dua benchmark SWE — dan menemukan 35% dan 45% trajectory yang terpilih ternyata tidak lolos tes sebenarnya.

Pelajaran praktisnya jelas: skor dari LLM penilai bukan pengganti verifikasi deterministik. Pipeline agen yang serius harus menutup loop dengan menjalankan tes asli, bukan berhenti pada penilaian model lain.

Sumber: [Auditing the Winner — arXiv](https://arxiv.org/abs/2612.22849)

## 8. KV-Cheese

Pada agen long-horizon yang memakai banyak tool, penalaran eksploratif dan observasi tool biasanya memakan lebih dari dua pertiga konteks yang menetap di memori. Akibatnya memori GPU cepat habis dan prefix-cache mengalami thrashing, terutama pada serving lokal multi-sesi.

KV-Cheese mengusulkan eviksi KV-cache yang proaktif dan dipelajari (learned), membuang bagian konteks yang diprediksi tidak lagi dibutuhkan sebelum memori penuh. Bagi yang menjalankan agen lokal berdurasi panjang, teknik semacam ini bisa menentukan apakah sesi tetap responsif atau tersendat.

Sumber: [KV-Cheese — arXiv](https://arxiv.org/abs/2612.22802)

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
