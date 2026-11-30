---
title: "Tech Watch — Senin, 30 Nov 2026"
publishDate: 2026-11-30 07:21:00
description: "Antigravity ACP boros kuota 4x, downloader open-source Ghost-Downloader-3, script hapus data dari data broker, dan bocornya 2 miliar kredensial."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. Antigravity ACP boros kuota 4x

Pengguna Google Antigravity melaporkan bahwa memakai custom-agent lewat ACP (Agent Client Protocol) menghabiskan kuota 4x per token dibandingkan pemakaian normal. Buat yang memakai Antigravity CLI sebagai asisten coding sehari-hari, ini bisa bikin kuota cepat habis tanpa disadari. Issue-nya masih ramai dibahas, jadi pantau dulu sebelum mengandalkan custom-agent di alur kerja utama.

[Issue di GitHub](https://github.com/google-antigravity/antigravity-cli/issues/1890)

## 2. Ghost-Downloader-3

Downloader open-source yang dijuluki "the only downloader you need" ini sedang trending di GitHub dengan tambahan 614 star dalam sehari. Dibangun dengan Python, Ghost-Downloader-3 menggabungkan banyak fitur downloader ke dalam satu aplikasi. Layak diintip kalau butuh downloader serbaguna tanpa software berbayar.

[Ghost-Downloader-3 di GitHub](https://github.com/XiaoYouChR/Ghost-Downloader-3)

## 3. f-ck_data_brokers

Script Python gratis dan open-source yang otomatis mengirim permintaan opt-out dan penghapusan data ke para data broker atas nama kita. Dibuat 26 November dan langsung meraup hampir 2.000 star dalam beberapa hari — tanda banyak orang yang peduli soal jejak data pribadinya. Tinggal jalankan script-nya, dan permintaan penghapusan dikirim ke banyak broker sekaligus.

[f-ck_data_brokers di GitHub](https://github.com/gary23w/f-ck_data_brokers)

## 4. Self-hosted software development factory

Artikel yang memandu cara membangun "pabrik" pengembangan software yang sepenuhnya self-hosted: dari repositori, CI, sampai tooling pendukung, semuanya berjalan di infrastruktur sendiri. Cocok buat yang suka mengontrol penuh stack dev-nya dan tidak mau bergantung ke layanan cloud pihak ketiga.

[Self-hosted software development factory](https://kudmitry.com/articles/self-hosted-software-development-factory/)

## 5. Failover harus sering dipakai

Tulisan dari Ben Cane ini membahas prinsip sederhana tapi sering dilupakan: failover hanya akan bekerja saat dibutuhkan kalau rutin dilatih. Sistem yang failover-nya tidak pernah diuji hampir pasti gagal di momen kritis. Ada contoh nyata dan pola latihan yang bisa diterapkan di infrastruktur sendiri, termasuk yang self-hosted.

[If you want failover to work well, use it often](https://bencane.com/posts/2026-11-25-failover-often/)

## 6. TrojanMaxxing

Paper riset yang menunjukkan cara menyisipkan backdoor ke vision-language model (VLM) lewat "weight-space programming" — sekali tembak langsung berhasil. Ini pengingat penting soal keamanan model AI: model yang diunduh dari sumber tidak terpercaya bisa membawa muatan tersembunyi, sejalan dengan temuan model GGUF bermuatan malware beberapa hari lalu. Selalu verifikasi sumber model sebelum dipakai.

[TrojanMaxxing di arXiv](https://arxiv.org/abs/2611.27425)

## 7. 2 miliar kredensial bocor

Sebuah database yang bisa diakses publik dilaporkan berisi hampir 2 miliar kredensial. Angka sebesar ini berarti besar kemungkinan sebagian akun kita ada di dalamnya, apalagi kalau masih memakai password yang sama di banyak layanan. Saatnya cek dan putar password penting, dan pastikan 2FA aktif di akun utama.

[2 miliar kredensial bocor](https://www.expressvpn.com/research/2billion-credentials-exposed)

## 8. Kenapa inbox email €1 mustahil

Jannis Pohlmann menjelaskan kenapa layanan email seharga €1 per bulan tidak masuk akal secara ekonomi: biaya penyimpanan, anti-spam, dan operasional jauh lebih besar dari harga itu. Artikel ini relevan buat siapa pun yang mempertimbangkan self-host mail server sendiri — ada gambaran biaya riil yang perlu disiapkan.

[Why I can't sell you a €1 email inbox](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/)

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
