---
title: "Tech Watch — Minggu, 29 Nov 2026"
publishDate: 2026-11-29 07:21:00
description: "Skill agen coding terverifikasi formal, PocketBase pindah dari GitHub, serverless Postgres Peat, dan peringatan model GGUF ber-malware."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. 100x-engineer-skill

Skill untuk agen coding yang dibuat oleh mantan engineer Cursor ini mengubah prompt menjadi kode yang terverifikasi secara formal dan siap produksi. Idenya menarik buat yang sudah memakai agen coding sehari-hari tapi sering harus merapikan hasilnya: alih-alih sekadar menghasilkan kode yang "kelihatan benar", skill ini mendorong agen menuju kode yang bisa dibuktikan kebenarannya. Repo ini langsung melejit dengan 1.772 star dalam hitungan hari sejak dibuat 23 November lalu.

[100x-engineer-skill di GitHub](https://github.com/DeadInternetStudios/100x-engineer-skill)

## 2. PocketBase Pindah dari GitHub

PocketBase, backend self-hosted populer berbasis Go dan SQLite, resmi pindah dari GitHub ke instance Gitea yang di-host sendiri di [ganigeorgiev.com/pocketbase](https://ganigeorgiev.com/pocketbase). Tidak akan ada mirror GitHub yang dikelola maintainer. Buat yang selama ini mengikuti rilis atau update keamanan PocketBase lewat GitHub, perlu subscribe ulang di tempat barunya. Langkah ini jadi pengingat bahwa proyek open-source besar pun bisa memilih keluar dari platform sentral demi kemandirian infrastruktur.

[Pengumuman pindah di GitHub](https://github.com/pocketbase/pocketbase/issues/7872)

## 3. Peat

Peat adalah fork dari Neon, platform serverless Postgres, yang kini berjalan di PostgreSQL 18 dan 19. Buat yang tertarik self-host database serverless — dengan pemisahan storage dan compute seperti Neon — Peat layak dilirik. Proyek ini muncul di Hacker News dan relevan buat yang membangun infrastruktur database sendiri tanpa bergantung ke layanan cloud.

[Peat di GitHub](https://github.com/Zabaca/peat)

## 4. PostgreSQL 18 ke 19

PostgreSQL 19 sudah di depan mata, dan artikel ini merangkum apa saja yang berubah saat upgrade dari PostgreSQL 18 ke 19. Buat yang mengelola database sendiri — entah untuk proyek Laravel, layanan self-hosted, atau sekadar homelab — ringkasan semacam ini membantu memutuskan kapan waktu yang tepat untuk upgrade dan apa yang perlu diuji dulu.

[Apa yang berubah dari PostgreSQL 18 ke 19](https://rishigoomar.com/postgresql-19-what-changes-when-you-upgrade-from-18)

## 5. Model GGUF Ber-malware di Hugging Face

Peringatan keamanan yang penting buat siapa pun yang mengunduh model LLM lokal: model GGUF berisi malware tersembunyi di Hugging Face sudah memakan 2.400 korban. Format GGUF memang praktis buat menjalankan model di mesin sendiri, tapi file model adalah kode yang dieksekusi — unduh hanya dari sumber yang tepercaya dan periksa reputasi uploader sebelum menjalankan model yang tidak dikenal.

[Model GGUF dengan malware tersembunyi di Hugging Face](https://malspark.com/blog/malicious-gguf-models-hugging-face/)

## 6. Civet

Civet adalah superset TypeScript yang mengutamakan lebih banyak tipe dengan lebih sedikit ketikan. Buat developer TypeScript yang merasa sintaksnya kadang terlalu bertele-tele, Civet menawarkan cara menulis yang lebih ringkas tanpa kehilangan keamanan tipe. Proyek ini sudah lama ada tapi terus relevan sebagai alternatif gaya penulisan TypeScript.

[Civet di GitHub](https://github.com/DanielXMoore/Civet)

## 7. DRBench Pro

Paper ini memperkenalkan benchmark baru untuk agen deep-research — agen AI yang mengumpulkan informasi dari banyak sumber lalu mensintesisnya jadi laporan atas pertanyaan terbuka yang kompleks. Benchmark yang ada selama ini lebih banyak menilai kualitas laporan dari beberapa dimensi; DRBench Pro membawa pendekatan yang lebih berpusat pada pengetahuan. Relevan buat yang mengikuti perkembangan agen riset otomatis.

[DRBench Pro di arXiv](https://arxiv.org/abs/2611.34852)

## 8. Diverse Alternative Reasoning Traces

Paper ini membahas post-training LLM untuk penalaran matematika: untuk soal-soal sulit, jejak penalaran yang jawabannya lolos verifier sering kali langka. Studi ini mengeksplorasi pemakaian jejak penalaran alternatif yang beragam untuk melatih model penalaran yang lebih kuat. Menarik buat yang mengikuti cara model penalaran dilatih di balik layar.

[Diverse Alternative Reasoning Traces di arXiv](https://arxiv.org/abs/2611.34928)

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
