---
title: "Tech Watch — Kamis, 17 Des 2026"
publishDate: 2026-12-17 07:21:00
description: "Plugin OpenAI dan skills Matt Pocock trending, opensky jadi alternatif Skydive lintas platform, plus peringatan rilis keamanan kritis PHP dan breach Redis."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. openai/plugins

Repo plugin OpenAI masuk trending GitHub hari ini dengan tambahan sekitar 620 bintang. Bagi developer yang membangun tooling agen sendiri, repo resmi seperti ini berguna sebagai referensi pola ekstensi: bagaimana plugin dideklarasikan, dihubungkan ke agen, dan didistribusikan.

Mempelajari struktur plugin dari sumbernya langsung membantu menghindari desain ad-hoc saat kamu membuat integrasi serupa untuk workflow internal.

Sumber: [github.com/openai/plugins](https://github.com/openai/plugins)

## 2. mattpocock/skills

"Skills for Real Engineers" dari direktori `.agents` Matt Pocock naik lebih dari 1.300 bintang hari ini. Ini contoh nyata bagaimana workflow engineering sehari-hari dikemas menjadi skill yang bisa dipakai ulang oleh coding agent.

Pola seperti ini relevan untuk siapa pun yang ingin hasil agen lebih konsisten: pengetahuan proses ditulis sekali, lalu dipakai di banyak sesi.

Sumber: [github.com/mattpocock/skills](https://github.com/mattpocock/skills)

## 3. claude-code-best-practice

Panduan "from vibe coding to agentic engineering" ini bertambah sekitar 753 bintang hari ini. Fokusnya menaikkan kualitas kerja dengan Claude Code dari sekadar prompting bebas menjadi praktik engineering yang terstruktur.

Untuk full-stack developer yang memakai agen setiap hari, praktik-praktik semacam ini langsung terasa dampaknya pada kualitas review dan minimnya pengerjaan ulang.

Sumber: [github.com/shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)

## 4. opensky

Opensky adalah alternatif open-source untuk OpenAI Skydive yang berjalan di macOS, Windows, dan Linux, dengan sekitar 2.880 bintang dalam beberapa hari sejak dibuat. Desktop bisa dikontrol lewat suara atau teks memakai ChatGPT atau Gemini Live, atau model offline.

Karena lintas platform dan tidak terkunci satu model, proyek ini menarik diuji sebagai fondasi otomasi desktop yang fleksibel.

Sumber: [github.com/saadkamal/opensky](https://github.com/saadkamal/opensky)

## 5. Gemini Live 1 & Gemini Live Duplex 1

Google mengumumkan Gemini Live 1 dan Gemini Live Duplex 1, model live terbarunya. Model percakapan real-time seperti ini membuka peluang fitur suara yang lebih natural di aplikasi web maupun mobile.

Bagi developer React Native dan web, ini calon bahan eksperimen untuk antarmuka suara dua arah tanpa pipeline speech-to-text dan text-to-speech yang terpisah-pisah.

Sumber: [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)

## 6. Rilis keamanan kritis PHP mendatang

php.net mengumumkan akan ada rilis keamanan kritis PHP. Pengumuman di muka seperti ini biasanya berarti ada kerentanan serius yang patch-nya sedang disiapkan, jadi tim yang menjalankan PHP perlu bersiap memperbarui begitu rilis tersedia.

Untuk stack Laravel, langkah praktisnya: inventarisir versi PHP di semua server dan siapkan jendela update agar patch bisa diterapkan di hari yang sama.

Sumber: [php.net](https://www.php.net/archive/2026.php)

## 7. Redis mengakui breach

Redis mengonfirmasi insiden keamanan pada sistem development mereka, dengan 8,4 MB backup dari 26 database pelanggan yang diambil. Insiden di sisi vendor seperti ini pengingat bahwa data di cache dan queue tetap data sensitif.

Audit akses, rotasi kredensial, dan kebijakan backup untuk layanan Redis yang kamu kelola layak dicek ulang minggu ini.

Sumber: [redis.io](https://redis.io/blog/security-incident-redis-development-systems-122026/)

## 8. AnchorOpt

Paper arXiv ini membahas optimasi runtime terstruktur pada agent harness — lapisan yang mengatur pemanggilan tool, modifikasi state persisten, dan pemulihan error di sekitar model bahasa. Keputusan-keputusan runtime itu selama ini sering dioptimasi terpisah, padahal saling memengaruhi.

Bagi yang membangun harness otomasi sendiri, kerangka berpikir ini membantu merancang kebijakan retry, state, dan tool call secara lebih sistematis.

Sumber: [arxiv.org/abs/2612.25069v1](https://arxiv.org/abs/2612.25069v1)

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
