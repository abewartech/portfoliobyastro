---
title: "Tech Watch — Rabu, 23 Dec 2026"
publishDate: 2026-12-23 07:21:00
description: "NVIDIA NOCA agen computer-use trending teratas, reverse-api-engineer untuk typed API client, OpenRouter Verified ZDR, dan INTELLECT-4 model open-weight 284B untuk agen."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. NVIDIA/NOCA

NVIDIA Open Computer Agent (NOCA) memuncaki GitHub Trending hari ini dengan tambahan sekitar 2.518 bintang, total kurang lebih 8,7 ribu. Ini adalah agen computer-use sekaligus CLI untuk menjalankan workflow di desktop, browser, dan terminal, dengan target mesin yang terisolasi.

Pola isolasi target itu yang menarik: agen boleh mengklik, membuka browser, dan menjalankan perintah, tapi di mesin terpisah dari mesin utama pengguna. Buat otomasi yang selama ini mengandalkan skrip rapuh, NOCA layak dibandingkan sebagai lapisan agen yang lebih umum. Sumber: [github.com/NVIDIA/NOCA](https://github.com/NVIDIA/NOCA).

## 2. kalil0321/reverse-api-engineer

Repo ini menjanjikan reverse engineering website apa pun menjadi typed API client, dan dirancang bekerja bersama Claude Code, Codex, Cursor, dan OpenCode. Total bintangnya sudah sekitar 7,8 ribu dengan tambahan 324 bintang hari ini.

Bagi pengembang yang sering membongkar API tidak terdokumentasi — mengamati traffic, menebak skema, lalu menulis client manual — alat seperti ini bisa memangkas pekerjaan berulang. Hasil typed client juga lebih aman dipakai ulang di TypeScript dibanding panggilan fetch ad hoc. Sumber: [github.com/kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer).

## 3. OpenRouter Verified ZDR

OpenRouter meluncurkan Verified ZDR, tier Zero Data Retention baru untuk provider yang memenuhi standar lebih tinggi dari ZDR biasa. Di hari pertama, 127 model sudah tercakup, dan permintaan hanya diarahkan ke provider yang lolos.

Bedanya ada di verifikasi: provider bisa lolos lewat audit independen berkala, atau lewat penilaian keamanan vendor Stripe yang ketat untuk platform cloud dan lab besar, ditambah pengujian canary dan fingerprinting berkelanjutan. Untuk beban kerja sensitif yang tidak boleh bocor ke provider gratisan, ini sinyal yang lebih kuat daripada sekadar janji kontraktual. Sumber: [openrouter.ai](https://openrouter.ai/blog/announcements/verified-zdr/).

## 4. INTELLECT-4 (arXiv)

Paper ini memperkenalkan INTELLECT-4, model Mixture-of-Experts 284 miliar parameter hasil post-training dari DeepSeek-V4-Flash-Base. Fokusnya bukan sekadar skor benchmark, melainkan seberapa baik model open-weight menangani kerja agentic jangka panjang.

Penulisnya menekankan co-design antara data post-training, environment, harness agen, dan infrastruktur reinforcement learning. Itu pengingat bahwa performa agen ditentukan oleh keseluruhan sistem, bukan bobot model saja. Sumber: [arxiv.org/abs/2612.35428](http://arxiv.org/abs/2612.35428v1).

## 5. RAG LLM-Wiki vs dokumen mentah (arXiv)

Studi ini membandingkan retrieval dari LLM-wiki — halaman topik saling terhubung yang dikompilasi agen dari dokumen — melawan retrieval langsung dari dokumen mentah. Yang diukur adalah akurasi jawaban lewat claim recall, sekaligus biaya query, dengan atribusi kegagalan per tahap.

Pertanyaannya praktis untuk siapa pun yang membangun RAG: apakah membayar biaya kompilasi wiki di depan terbayar lewat jawaban yang lebih akurat dan query yang lebih murah? Paper ini memberi kerangka mengukurnya, bukan sekadar klaim. Sumber: [arxiv.org/abs/2612.35420](http://arxiv.org/abs/2612.35420v1).

## 6. nextlevelbuilder/ui-ux-pro-max-skill

AI skill ini menyediakan design intelligence untuk membangun UI/UX profesional lintas platform, dan sedang trending dengan tambahan 432 bintang hari ini dari total yang sangat besar. Skill semacam ini dipasang ke coding agent agar keputusan desainnya tidak generik.

Untuk kerja front-end — landing page, dashboard, aplikasi React atau React Native — skill desain yang matang bisa mengangkat kualitas keluaran agen tanpa prompt panjang setiap kali. Tetap audit isinya sebelum dipasang, seperti skill pihak ketiga lainnya. Sumber: [github.com/nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill).

## 7. jd-opensource/AnyDive

AnyDive adalah framework Anything-Use Agent (AUA) dari Joy Future Academy untuk kontrol suara real-time yang bisa diinterupsi, ditujukan ke komputer, HP, dan robot. Repo JavaScript ini baru dibuat pekan lalu dan sudah mengumpulkan sekitar 741 bintang.

Kata kunci di sini adalah interruptible: pengguna bisa memotong dan mengoreksi agen di tengah jalan, bukan menunggu satu perintah selesai. Itu pola interaksi yang penting untuk otomasi suara yang benar-benar dipakai harian. Sumber: [github.com/jd-opensource/AnyDive](https://github.com/jd-opensource/AnyDive).

## 8. Sudhendra/pretrain-index

pretrain-index adalah knowledge base pre-training yang markdown-first, ditulis dengan TypeScript, dilengkapi lite-graph berisi ratusan spesifikasi dan ribuan relasi, serta REST/Scalar API dan MCP. Repo ini baru berumur beberapa hari dan sudah melewati 1.700 bintang.

Nilai utamanya bukan topik pre-training-nya, melainkan polanya: pengetahuan disimpan sebagai Markdown yang bisa dibaca manusia, tapi sekaligus diekspos sebagai API dan MCP agar agen bisa mengaksesnya secara terstruktur. Pola yang sama bisa dipakai untuk dokumentasi internal tim. Sumber: [github.com/Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index).

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
