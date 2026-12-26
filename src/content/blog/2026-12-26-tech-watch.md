---
title: "Tech Watch — Sabtu, 26 Des 2026"
publishDate: 2026-12-26 07:21:00
description: "Horizon sebagai radar berita AI, skill paywall untuk Claude Code, toolkit ai-pentest, dan konsol self-hosted OpenWrt homelab-os."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. Thysrael/Horizon

Horizon adalah radar berita bertenaga AI yang bisa dijalankan sendiri untuk menghasilkan briefing harian. Repo Python ini naik 950 star dalam sehari di GitHub Trending, tanda minat besar pada digest personal yang tidak bergantung pada feed platform.

Polanya dekat dengan watcher harian: ambil banyak sumber, saring yang relevan, lalu ringkas jadi briefing yang bisa dibaca cepat. Bedanya ada di pilihan sumber, kriteria saring, dan seberapa ketat dedupe-nya. [Lihat repo Horizon](https://github.com/Thysrael/Horizon).

## 2. adaptyteam/paywall-expert

paywall-expert adalah skill Claude Code untuk keputusan paywall dan pricing: ship, tahan, atau rollback, dengan hitungan uang di belakangnya. Repo baru ini sudah mengumpulkan lebih dari seribu star sejak dibuat pekan ini.

Keputusan harga sering diambil dari intuisi; skill seperti ini memaksa pertanyaannya jadi eksplisit — konversi, churn, dan pendapatan per pengguna — sebelum perubahan dirilis. Relevan untuk produk berbayar maupun layanan top-up. [Lihat repo paywall-expert](https://github.com/adaptyteam/paywall-expert).

## 3. khang99kl/ai-pentest

ai-pentest adalah toolkit asesmen keamanan web untuk aset yang memang diizinkan diuji. Kemampuannya mencakup pemeriksaan pasif, enumerasi endpoint dari SPA dan AST JavaScript, fuzzing parameter, pengujian OpenAPI, pemutaran ulang verifikasi, dan ekspor laporan ke HTML, JSON, DOCX, SARIF, serta PDF.

Format SARIF membuatnya bisa masuk ke pipeline CI, bukan berhenti sebagai laporan sekali baca. Tetap hanya untuk target milik sendiri atau yang punya izin tertulis. [Lihat repo ai-pentest](https://github.com/khang99kl/ai-pentest).

## 4. thom-heinrich/piratecontextprotocol

Pirate Context Protocol (PCP) berangkat dari premis sederhana: satu link cukup untuk menghubungkan LLM ke apa pun yang kita kontrol, tanpa plugin, SDK, atau persetujuan vendor. PCP menulis lewat GET, jadi integrasinya sengaja dibuat seminimal mungkin.

Pendekatan ini menarik sebagai pembanding MCP: lebih sedikit permukaan, lebih sedikit izin, tapi juga lebih sedikit jaminan struktur. Layak dilihat untuk integrasi kecil yang tidak butuh protokol penuh. [Lihat repo piratecontextprotocol](https://github.com/thom-heinrich/piratecontextprotocol).

## 5. erfanzar/inferrax

inferrax adalah engine inferensi dan serving LLM independen berbasis Rust dan Metal 4.1 untuk Apple Silicon. Klaim utamanya menjalankan model MoE 95B dalam RAM sekitar 23 GiB.

Kalau klaim itu terbukti di beban nyata, ini membuka model besar lokal di Mac tanpa server GPU. Yang perlu diverifikasi sebelum percaya: kecepatan token, kualitas kuantisasi, dan stabilitas serving-nya. [Lihat repo inferrax](https://github.com/erfanzar/inferrax).

## 6. imetn/homelab-os

homelab-os adalah konsol self-hosted untuk gateway rumah berbasis OpenWrt, ditulis dalam Go. Fokusnya memberi permukaan kontrol yang lebih ramah daripada panel bawaan router untuk kebutuhan homelab sehari-hari.

Buat yang sudah menjalankan OpenWrt, konsol seperti ini bisa jadi lapisan pantau dan kontrol tanpa memindahkan routing ke perangkat lain. [Lihat repo homelab-os](https://github.com/imetn/homelab-os).

## 7. Cross-Carrier Composition Attacks (arXiv)

Paper ini menunjukkan permukaan serangan baru pada harness agen LLM pluggable: komponen pihak ketiga datang dari carrier berbeda — skills, memory, dan MCP tools — dan pertahanan yang memeriksa tiap komponen sendiri-sendiri bisa dilewati oleh kombinasinya.

Ini pengingat praktis untuk siapa pun yang memasang skill dan tool dari luar: keamanan agen adalah sifat komposisi, bukan sifat tiap bagian. [Baca paper-nya di arXiv](http://arxiv.org/abs/2612.41397v1).

## 8. RSIBench (arXiv)

RSIBench menguji recursive self-improvement pada agen: bisakah sistem AI memperbaiki harness-nya sendiri — cara ia memakai konteks, tool, dan umpan balik — lalu versi berikutnya mengulang proses itu?

Benchmark seperti ini penting karena harness makin menentukan hasil akhir model. Mengukur kemampuan memperbaiki harness, bukan hanya menyelesaikan tugas, adalah langkah berikutnya. [Baca paper-nya di arXiv](http://arxiv.org/abs/2612.41450v1).

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
