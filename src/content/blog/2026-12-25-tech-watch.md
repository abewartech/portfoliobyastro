---
title: "Tech Watch — Jumat, 25 Des 2026"
publishDate: 2026-12-25 07:21:00
description: "t3code untuk mengendalikan agen coding dari HP, sandbox-runtime Anthropic tanpa container, Monty untuk kode AI, dan NitroUI React+TypeScript untuk aplikasi native."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. pingdotgg/t3code

t3code adalah cara mengendalikan Claude Code, Codex, dan agen coding lain dari komputer atau HP mana pun. Repo TypeScript ini naik 1.051 star dalam sehari di GitHub Trending, menandakan kebutuhan nyata untuk memantau dan mengarahkan sesi agen tanpa harus duduk di depan mesin utama.

Buat workflow agen jarak jauh, pendekatan seperti ini relevan: sesi coding tetap berjalan di mesin yang punya repo dan kredensial, sementara kontrolnya bisa dari perangkat lain. [Lihat repo t3code](https://github.com/pingdotgg/t3code).

## 2. anthropics/sandbox-runtime

Anthropic merilis sandbox-runtime, tool TypeScript ringan untuk memberlakukan pembatasan filesystem dan network pada proses apa pun di level sistem operasi, tanpa memerlukan container. Ini potongan infrastruktur yang biasanya harus dirakit sendiri saat memberi agen akses shell atau tool.

Batas akses yang jelas adalah syarat menjalankan agen dengan aman, terutama di mesin yang juga menyimpan kredensial dan data kerja. [Lihat repo sandbox-runtime](https://github.com/anthropics/sandbox-runtime).

## 3. pydantic/monty

Monty adalah sandbox Python aman yang ditulis dalam Rust, dibuat khusus untuk menjalankan kode yang ditulis AI. Dari tim Pydantic, fokusnya adalah eksekusi kode tidak tepercaya dengan batas yang ketat.

Kalau sebuah aplikasi LLM perlu menjalankan snippet hasil generasi model — misalnya untuk perhitungan atau transformasi data — sandbox khusus seperti ini lebih masuk akal daripada `eval` biasa. [Lihat repo Monty](https://github.com/pydantic/monty).

## 4. yetone/alma

Alma adalah harness agen AI sekaligus GUI client untuk herdr yang berjalan di macOS, Windows, Linux, iPhone, dan Android. Repo Go ini mengumpulkan 1.002 star sejak dibuat pekan ini, masuk daftar repo baru teratas.

Kombinasi harness dan klien lintas platform menunjukkan arah tooling agen: satu sesi, banyak permukaan kontrol. [Lihat repo alma](https://github.com/yetone/alma).

## 5. margelo/nitro-ui

NitroUI membangun aplikasi native iOS dan Android dengan React dan TypeScript. Item ini muncul di Hacker News dan relevan buat pengembang React Native yang memantau jalur alternatif menuju UI native.

Masih perlu dilihat kematangan dan ekosistemnya, tapi arahnya jelas: React tetap jadi permukaan deklaratif, native tetap jadi target render. [Lihat repo NitroUI](https://github.com/margelo/nitro-ui).

## 6. taehnkim/webxtract

webxtract adalah model machine learning berukuran hanya 99KB untuk mengekstrak field dari HTML. Ukuran sekecil itu membuatnya menarik untuk scraping terstruktur yang ringan, termasuk di sisi JavaScript.

Ekstraksi berbasis model kecil bisa jadi pelengkap selector CSS yang rapuh saat struktur halaman sering berubah. [Lihat repo webxtract](https://github.com/taehnkim/webxtract).

## 7. google-gemini/demolab

Google merilis demolab: kumpulan skills, prompt, dan script yang dipakai untuk membangun dan mereproduksi demo model Gemini. Repo JavaScript ini naik 560 star hari ini.

Selain contoh pemakaian model, isinya juga contoh bagaimana skill dan prompt dikemas sebagai artefak yang bisa dibagikan dan dijalankan ulang. [Lihat repo demolab](https://github.com/google-gemini/demolab).

## 8. WebsiteBench (arXiv)

WebsiteBench adalah benchmark berisi 70 website full-stack yang dibangun dan ditinjau ahli. Dalam tiap tugas, agen punya 16 jam untuk menjelajahi website referensi lewat browser lalu membangun ulangnya.

Benchmark ini mengukur kemampuan yang dekat dengan kerja nyata: memahami produk dari perilaku UI-nya, bukan dari spesifikasinya. [Baca paper WebsiteBench](http://arxiv.org/abs/2612.39766v1).

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
