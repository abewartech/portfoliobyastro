---
title: "Tech Watch — Kamis, 24 Dec 2026"
publishDate: 2026-12-24 07:21:00
description: "Lisensi MITNC anti-Anthropic meledak 23,4rb bintang, open-ui untuk pola UI, skyfall agen computer-use lokal, dan skyphone untuk otomasi Android via WebRTC."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. the-shop/mitnc

Repo ini memperkenalkan MITNC-1.0, lisensi bergaya MIT yang permisif untuk semua orang kecuali Anthropic, PBC. Dibuat 19 Desember, repo ini sudah mengumpulkan sekitar 23,4 ribu bintang — angka yang luar biasa untuk sebuah teks lisensi, dan menunjukkan betapa panasnya isu penggunaan kode open-source untuk melatih model AI.

Terlepas dari apakah lisensi semacam ini akan bertahan secara hukum, sinyalnya jelas: sebagian komunitas open-source mulai mencari cara eksplisit untuk menolak perusahaan AI tertentu. Bagi pengembang yang merilis kode publik, ini pengingat untuk memikirkan pilihan lisensi secara sadar, bukan asal MIT. Sumber: [github.com/the-shop/mitnc](https://github.com/the-shop/mitnc).

## 2. 21ar/open-ui

open-ui adalah koleksi kurasi interaksi UI dunia nyata, pola motion, dan panduan desain untuk desainer dan developer. Repo yang baru dibuat 21 Desember ini sudah melewati 3,6 ribu bintang.

Koleksi referensi seperti ini berguna saat membangun front-end React atau React Native: daripada menebak pola interaksi dari nol, pengembang bisa meniru pola yang sudah terbukti di produk nyata, lalu menyesuaikannya. Sumber: [github.com/21ar/open-ui](https://github.com/21ar/open-ui).

## 3. PycKamil/skyfall

skyfall adalah agen computer-use macOS yang local-first, ditenagai Gemma dan Apple Core AI. Ia memahami isi layar dan mengusulkan aksi tanpa mengirim data ke cloud.

Pendekatan lokal ini menjawab keberatan terbesar terhadap agen computer-use: privasi layar. Jika kualitas model lokalnya cukup untuk tugas rutin, pola ini bisa jadi alternatif serius dibanding agen cloud untuk pekerjaan sensitif. Sumber: [github.com/PycKamil/skyfall](https://github.com/PycKamil/skyfall).

## 4. qybaihe/skyphone

skyphone adalah CLI Rust satu binary untuk "berbicara" dengan HP Android: ia men-streaming layar HP ke mesin computer-use realtime Skydive milik ChatGPT lewat WebRTC, lalu mengeksekusi aksi yang dihasilkan.

Bagi yang menjalankan otomasi Android, arsitekturnya menarik: HP cukup jadi mata dan tangan, sementara penalaran visualnya di cloud. Tetap perlu hati-hati soal privasi layar dan biaya, tapi sebagai referensi jalur otomasi berbasis visi, repo ini layak dibedah. Sumber: [github.com/qybaihe/skyphone](https://github.com/qybaihe/skyphone).

## 5. khang99kl/orca

orca memungkinkan menjalankan armada bot dengan langganan sendiri — Claude Code, Codex, Grok, dan Agy — lengkap dengan sesi paralel bergaya agent-IDE, terminal, dan tampilan fleet dari HP. Repo Python ini mengumpulkan sekitar 512 bintang dalam beberapa hari.

Ide "bawa langgananmu sendiri" itu penting: orkestrasi multi-agen tidak harus berarti membayar platform baru, cukup memanfaatkan kuota yang sudah dimiliki. Fleet view dari HP juga cocok untuk memantau agen yang berjalan lama. Sumber: [github.com/khang99kl/orca](https://github.com/khang99kl/orca).

## 6. Moonshot Kimi K3.2 Flash

Varian Flash dari Kimi milik Moonshot muncul di halaman depan Hacker News, lengkap dengan dokumentasi quickstart API di platform Kimi.

Keluarga model "Flash" biasanya menargetkan latensi dan biaya rendah, jadi ini kandidat yang wajar dievaluasi untuk combo LLM hemat — terutama untuk tugas agen bervolume tinggi yang tidak butuh model terbesar. Harga dan batas rate-nya perlu dicek langsung di docs sebelum diandalkan. Sumber: [platform.kimi.ai](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart).

## 7. PurpAgent (arXiv)

Paper ini berangkat dari pengamatan sederhana: implementasi dari coding agent bisa benar secara fungsional tapi tetap memperkenalkan celah keamanan. PurpAgent mengintegrasikan security reasoning langsung ke dalam coding agent, bukan sebagai pemeriksaan terpisah setelahnya.

Untuk siapa pun yang memakai agen untuk menulis kode produksi, ini arah yang tepat: keamanan harus jadi bagian dari proses penulisan, bukan tambalan di akhir. Sumber: [arxiv.org/abs/2612.37651](http://arxiv.org/abs/2612.37651v1).

## 8. DeepSWE-Pro (arXiv)

DeepSWE-Pro adalah benchmark software engineering jangka panjang yang memperluas DeepSWE dengan tugas repo-level yang lebih menuntut: 227 tugas orisinal di 94 repository, berpusat pada requirement yang saling bergantung.

Requirement yang interdependen adalah pembeda utama dari benchmark coding biasa — mengubah satu bagian berdampak ke bagian lain, persis seperti kerja nyata di codebase besar. Skor di benchmark seperti ini lebih bisa dipercaya sebagai proksi kemampuan agen di proyek sungguhan. Sumber: [arxiv.org/abs/2612.37611](http://arxiv.org/abs/2612.37611v1).

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
