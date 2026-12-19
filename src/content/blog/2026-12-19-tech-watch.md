---
title: "Tech Watch — Sabtu, 19 Des 2026"
publishDate: 2026-12-19 07:21:00
description: "Rattle dari Anthropic meledak, cinetic dan AI-IAM ramai di GitHub, Immich v4.0 rilis, plus CockroachDB pindah ke pengembangan source privat."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. anthropics/rattle

Anthropic merilis Rattle sebagai research preview: bahasa mirip Rust yang dependently-typed, dengan tujuan verifikasi program secara end-to-end sampai ke byte executable di prosesor target. Repo barunya mengumpulkan lebih dari 8.200 bintang dalam dua hari. Rattle menargetkan kompilasi debug 10x lebih cepat dari Rust, binary secepat Rust, dan backend O3 yang terverifikasi penuh serta kompetitif dengan LLVM O3.

Motivasinya eksplisit: ketika LLM menulis mayoritas kode, verifikasi formal menjadi teknologi kritis agar program tetap benar dan aman. Catatannya, Rattle belum diaudit keamanan dan tidak untuk deployment kode tak tepercaya — ini bahan memantau arah, bukan bahan produksi hari ini.

Sumber: [github.com/anthropics/rattle](https://github.com/anthropics/rattle)

## 2. Leonxlnx/cinetic

Cinetic masuk trending GitHub hari ini dengan tambahan sekitar 677 bintang. Proyek TypeScript ini membuat film peluncuran sinematik dan motion design dari kode, diarahkan oleh coding agent.

Untuk developer yang juga harus memasarkan produknya sendiri, pola "video promosi sebagai kode" menarik: aset bisa di-versioning, diulang, dan diubah lewat prompt ke agen, bukan lewat timeline editor manual.

Sumber: [github.com/Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)

## 3. huizhi-ai/AI-IAM

AI-IAM adalah platform identity, RBAC, dan gateway governance untuk manusia sekaligus AI agent, dengan OIDC/JWT, token exchange, API key, serta gateway APISIX dan MCP. Repo Java ini mengumpulkan sekitar 750 bintang dalam seminggu.

Begitu agen mulai memanggil API atas nama pengguna, pertanyaan "siapa boleh melakukan apa" tidak lagi cukup dijawab di level user manusia. AI-IAM adalah contoh bagaimana lapisan identitas mulai diperluas ke agen sebagai principal kelas satu.

Sumber: [github.com/huizhi-ai/AI-IAM](https://github.com/huizhi-ai/AI-IAM)

## 4. Immich v4.0

Immich, aplikasi foto self-hosted, merilis v4.0.0 sebagai rilis mayor terakhir tahun ini. Sorotannya: passkeys, notifikasi lewat Apprise, FUTO Backups yang masuk public beta, dan preview HDR.

Passkeys dan backup terintegrasi adalah dua hal yang selama ini membuat self-hosting foto terasa kurang matang dibanding layanan cloud. Kalau kamu menjalankan Immich sendiri, ini rilis yang layak dijadwalkan upgradenya — setelah backup tentu saja.

Sumber: [immich.app/blog/v4.0.0-release](https://immich.app/blog/v4.0.0-release)

## 5. CockroachDB pindah ke pengembangan source privat

Cockroach Labs mengumumkan source code CockroachDB dan Pebble versi mendatang akan dikembangkan secara privat, dengan alasan melindungi source di era AI. Lisensi dan kontribusi open-source dinyatakan tetap berlanjut, jadi ini bukan penutupan total seperti judul-judul yang beredar.

Meski begitu, arah ini penting dicatat siapa pun yang mempertimbangkan database terdistribusi: visibilitas pengembangan harian berkurang, dan itu memengaruhi seberapa cepat komunitas bisa melihat dan menilai perubahan.

Sumber: [cockroachlabs.com/blog/source-code-protection](https://www.cockroachlabs.com/blog/source-code-protection/)

## 6. GPT-Live-1.2

OpenAI memperkenalkan GPT-Live-1.2 dengan kemampuan full-duplex video: model bisa mendengar, melihat, dan berbicara secara bersamaan, bukan bergantian seperti pipeline suara klasik.

Untuk aplikasi web dan React Native, model live seperti ini membuka antarmuka percakapan yang jauh lebih natural — misalnya asisten yang melihat layar atau kamera sambil berdialog — tanpa menyusun sendiri speech-to-text, LLM, dan text-to-speech yang terpisah-pisah.

Sumber: [openai.com/index/introducing-gpt-live-1-2](https://openai.com/index/introducing-gpt-live-1-2/)

## 7. Self-Induced Livelock in LLM Agent Harnesses

Paper arXiv ini mendokumentasikan kegagalan halus pada coding agent: harness memadatkan (compaction) percakapan lama menjadi ringkasan untuk menghemat konteks, tetapi ringkasan itu bisa membuang file yang sedang dibutuhkan model. Model membaca ulang file tersebut, memicu compaction lagi, dan siklusnya berulang tanpa kemajuan — livelock yang dibuat sendiri.

Pelajaran praktisnya untuk siapa pun yang membangun harness agen: compaction harus sadar file mana yang sedang aktif dipakai, dan deteksi pengulangan tool call yang identik layak dipasang sebagai pengaman.

Sumber: [arxiv.org/abs/2612.29384](https://arxiv.org/abs/2612.29384v1)

## 8. fastrepl/anarlog

Anarlog adalah notepad AI open-source yang local-first untuk meeting privat: tanpa bot yang ikut bergabung ke panggilan, data disimpan di SQLite lokal, dan modelnya BYOK (bawa API key sendiri). Ia diposisikan sebagai alternatif Granola, ditulis dengan Rust/GPUI.

Kombinasi local-first dan BYOK membuatnya menarik untuk catatan meeting yang sensitif: transkrip tidak harus singgah di server pihak ketiga, dan biaya model sepenuhnya dalam kendalimu.

Sumber: [github.com/fastrepl/anarlog](https://github.com/fastrepl/anarlog)

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
