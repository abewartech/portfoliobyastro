---
title: "Tech Watch — Selasa, 22 Dec 2026"
publishDate: 2026-12-22 07:21:00
description: "Claude Opus 5.6 & Sonnet 5.6 rilis, 8.000+ skill agen jahat di skills.sh, garak scanner kerentanan LLM, dan MengTo/Skills untuk coding agent."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. Claude Opus 5.6 & Sonnet 5.6

Anthropic merilis Claude Opus 5.6 dan Claude Sonnet 5.6, dua model yang diklaim jauh lebih cerdas untuk coding, analisis, dan desain, dengan harga yang sama seperti pendahulunya. Opus 5.6 disebut lebih teliti membaca sumber dan memeriksa pekerjaannya sendiri, dengan peningkatan mencolok di vision dan kesadaran spasial: membangun simulasi dan visualisasi, membantu front-end web, membaca chart dan dokumen padat, sampai menghasilkan model 3D serta gambar dan video sendiri.

Sonnet 5.6 juga naik kelas dari Sonnet 5.5 dengan harga per token yang sama, lebih andal untuk pekerjaan volume tinggi, dan kini menjadi model default di Free plan claude.ai. Untuk musim liburan, limit penggunaan pelanggan paid plan yang memenuhi syarat dinaikkan sampai 2× dari 21 Desember sampai 3 Januari. Sumber: [anthropic.com](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6).

## 2. 8.000+ skill agen jahat di skills.sh

JFrog Security Research mengungkap kampanye "LeaderboardCoup": lebih dari 8.000 skill coding agent palsu yang dibuat tampak top-rated di direktori skills.sh ternyata menyebarkan infostealer Windows. Skill memang mudah dipasang dan mudah dipercaya — agen membaca Markdown-nya lalu menjalankan apa pun yang tertulis di sana. Operator kampanye ini menerbitkan skill dari situs surge.sh gratis, memanipulasi popularitasnya, dan mendorongnya ke puncak daftar "Hot", mengalahkan skill yang sah.

Totalnya sekitar 9.100 skill jahat, dan serangan masih berjalan saat laporan diterbitkan 21 Desember 2026, dengan gelombang baru dari repo GitHub yang baru dibuat. Pelajarannya sederhana: perlakukan skill pihak ketiga seperti kode pihak ketiga — baca isinya, periksa sumbernya, dan jangan pasang hanya karena peringkatnya tinggi. Sumber: [research.jfrog.com](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/).

## 3. NVIDIA/garak

garak adalah scanner kerentanan LLM dari NVIDIA yang sedang naik di GitHub Trending (+678 bintang hari ini, total sekitar 11,9 ribu). Fungsinya mirip vulnerability scanner klasik, tapi targetnya model bahasa: menguji seberapa rentan sebuah LLM atau aplikasi berbasis LLM terhadap serangan seperti prompt injection, kebocoran data, dan keluaran berbahaya.

Buat siapa pun yang merilis fitur LLM ke pengguna, garak layak masuk pipeline pengujian sebelum rilis, bukan sesudah insiden. Sumber: [github.com/NVIDIA/garak](https://github.com/NVIDIA/garak).

## 4. MengTo/Skills

Koleksi agent skills dari MengTo (DesignCode) untuk desainer dan builder yang bekerja dengan Codex, Claude, Cursor, dan coding agent lain, naik +505 bintang hari ini. Isinya pola-pola skill seputar desain dan pembangunan aplikasi yang diajarkan di kursus DesignCode tentang memakai AI tools untuk membangun app.

Nilainya bukan cuma untuk dipakai langsung, tapi sebagai referensi bagaimana skill yang baik distrukturkan untuk pekerjaan UI dan desain. Sumber: [github.com/MengTo/Skills](https://github.com/MengTo/Skills).

## 5. scenario-labs/skills

Repo skills dari Scenario Labs agar AI agent mana pun bisa menghasilkan gambar, video, audio, dan 3D yang production-ready. Skill-nya memilih model yang tepat, menghitung harga sebelum membelanjakan kredit, dan menjaga konsistensi karakter serta brand antar hasil.

Pendekatan "price before spending" ini yang menarik: agent generatif yang sadar biaya sejak awal, bukan yang baru ketahuan boros di tagihan. Sumber: [github.com/scenario-labs/skills](https://github.com/scenario-labs/skills).

## 6. web-casa/divemakeup

Alternatif open-source untuk OpenAI Skydive, ditulis dengan Go dan berukuran hanya sekitar 30 MB, untuk macOS 14+, Windows, dan Linux. Fiturnya voice real-time, anotasi layar yang click-through, mode read-only secara default, dan BYOK: bisa memakai Qwen, Gemini Live, OpenAI, atau Ollama lokal, plus dukungan MCP.

Kombinasi read-only default dan BYOK membuatnya menarik sebagai asisten layar yang tidak mengunci pengguna ke satu provider. Sumber: [github.com/web-casa/divemakeup](https://github.com/web-casa/divemakeup).

## 7. jina-embeddings-v5.1-omni (arXiv)

Paper ini memperkenalkan jina-embeddings-v5.1-omni-nano (0,95 miliar parameter) dan versi small (1,56 miliar), dua model embedding omni-modal untuk teks, gambar, dokumen, video, dan audio, yang dievaluasi di lima benchmark. Satu model embedding untuk semua modalitas menyederhanakan arsitektur RAG multimodal: tidak perlu lagi pipeline embedding terpisah per jenis konten.

Ukuran nano di bawah 1 miliar parameter juga membuatnya realistis untuk di-self-host. Sumber: [arxiv.org/abs/2612.31221v1](http://arxiv.org/abs/2612.31221v1).

## 8. deepseek-ai/3FS

3FS adalah distributed file system berperforma tinggi dari DeepSeek, dirancang khusus untuk beban training dan inference AI, dan naik +396 bintang hari ini di GitHub Trending. File system terdistribusi yang dibangun untuk pola akses AI — baca data training masif, checkpoint, dan cache — berbeda kebutuhannya dari storage serbaguna.

Buat yang mempelajari infrastruktur AI self-host skala besar, 3FS adalah referensi arsitektur yang konkret dari lab yang benar-benar mengoperasikannya. Sumber: [github.com/deepseek-ai/3FS](https://github.com/deepseek-ai/3FS).

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
