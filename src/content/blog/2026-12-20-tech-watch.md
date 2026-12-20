---
title: "Tech Watch — Minggu, 20 Des 2026"
publishDate: 2026-12-20 07:21:00
description: "Katalog 3.823+ skill agen, OpenTV untuk video dari coding agent, LTE di ESP32-S3 $5, plus SSHush dan Chicane untuk keamanan era agen."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. sickn33/agentic-awesome-skills

Repo ini mengumpulkan lebih dari 3.823 skill AI agent yang bisa dipakai ulang di Claude Code, Codex, Cursor, dan Gemini CLI, dan sudah mengumpulkan 52.147 bintang. Bagian menariknya bukan cuma jumlahnya: ada AAS Core yang menambahkan penemuan katalog secara lokal, pemilihan skill oleh agen sendiri, dan pratinjau rencana sebelum eksekusi.

Untuk siapa pun yang menjalankan banyak lane agen, katalog seperti ini adalah bahan baku: ambil skill yang relevan, sesuaikan dengan aturan main sendiri, dan jangan mulai dari nol setiap kali ada harness baru.

Sumber: [github.com/sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)

## 2. nexu-io/opentv

OpenTV adalah alternatif open-source untuk Higgsfield dan LibTV, ditulis dalam TypeScript dan mengumpulkan 1.620 bintang dalam seminggu. Isinya 200+ template drama pendek dan motion comic viral dengan workflow remix satu klik, dan proyek ini secara eksplisit dibangun untuk dipakai 20+ coding agent.

Pola "konten video sebagai workflow yang bisa di-remix agen" ini relevan untuk produksi Shorts: template menjadi aset yang bisa di-versioning, bukan file proyek editor yang terkunci di satu mesin.

Sumber: [github.com/nexu-io/opentv](https://github.com/nexu-io/opentv)

## 3. jonathanmuller/NoModem

NoModem menjalankan LTE di ESP32-S3 seharga sekitar $5 — tanpa chip modem dan tanpa kartu SIM. Radio Wi-Fi-nya diubah menjadi software-defined LTE phone dengan SoftSIM, IP asli, serta socket UDP dan TCP. Repo C ini mengumpulkan 5.413 bintang dalam seminggu.

Ini tipe proyek yang menggeser asumsi biaya perangkat terhubung: kalau radio yang sudah ada di chip murah bisa diprogram ulang jadi modem, bill of materials untuk node IoT seluler bisa turun drastis. Tentu masih perlu dibaca batasan legal dan kompatibilitas jaringannya sebelum dipakai serius.

Sumber: [github.com/jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem)

## 4. HiveForensics-AI/knolo-core

Knolo-core adalah framework terbuka yang dipakai AI agent untuk berbagi pengetahuan satu sama lain. Pengetahuan dikemas menjadi Knowledge Image yang portabel dan bisa diverifikasi, di-pin berdasarkan digest, lalu di-mount secara lokal oleh agen yang membutuhkannya.

Idenya mirip image container, tapi untuk pengetahuan: artefak yang bisa di-versioning, diverifikasi isinya, dan dibagikan antar-agen tanpa menyalin folder markdown secara manual. Untuk sistem multi-agen, pola distribusi seperti ini layak dipantau.

Sumber: [github.com/HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core)

## 5. 0x4m4/hexstrike-ai

HexStrike AI adalah MCP server yang memungkinkan AI agent seperti Claude, GPT, dan Copilot menjalankan lebih dari 150 tool cybersecurity secara otonom untuk pentest otomatis. Hari ini saja repo ini bertambah 299 bintang, dengan total 15.735 bintang.

Sisi yang perlu dicatat: memberi agen akses otonom ke tool ofensif menaikkan kebutuhan akan batasan target, izin, dan audit trail. Sebagai alat uji untuk sistem sendiri ini menarik; sebagai pola umum, pagar pengamannya sama pentingnya dengan kemampuannya.

Sumber: [github.com/0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai)

## 6. SSHush

SSHush adalah SSH agent policy-aware untuk era agen, open-source dan saat ini early preview untuk macOS. Berbeda dengan ssh-agent biasa yang tidak pernah bertanya, SSHush meminta izin sebelum ada yang memakai kunci SSH-mu: kamu melihat siapa yang meminta, untuk server dan repo apa, dan bisa menentukan berapa lama izin itu diingat. Ia bekerja dengan kunci yang sudah ada, kunci Secure Enclave, dan YubiKey.

Contoh di situsnya persis skenario harian: coding agent menjalankan `git push`, lalu panel muncul menunjukkan rantai prosesnya sebelum tanda tangan diberikan. Untuk developer yang memberi agen akses SSH ke server sendiri, ini lapisan kontrol yang selama ini hilang.

Sumber: [sshu.sh](https://sshu.sh/)

## 7. Chicane dari Manifold

Manifold merilis Chicane sebagai tool open-source gratis untuk membantu membela website dan API dari serangan bertenaga AI. Pendekatannya adalah decoy: agen penyerang yang memakai penolakan untuk merencanakan langkah berikutnya diberi umpan yang memperlambat dan menyesatkannya, bukan sekadar diblokir.

Argumennya masuk akal untuk era serangan agen: pemblokiran memberi sinyal bersih untuk iterasi berikutnya, sedangkan decoy mengotori umpan balik penyerang. Chicane dirilis 17 Desember dan bisa dicoba langsung dari blog rilisnya.

Sumber: [manifold.security/blog/chicane-open-source-web-decoy](https://www.manifold.security/blog/chicane-open-source-web-decoy)

## 8. Prefix-Cache Thrashing in LLM Agent Serving

Paper arXiv ini membahas sisi serving dari agen LLM multi-turn: setiap giliran, agen mengirim ulang konteks yang terus tumbuh, dan server mengandalkan prefix cache GPU untuk menghindari prefill ulang. Paper ini menunjukkan ada batas stabilitas throughput — di atas titik tertentu, kebutuhan hit rate cache menjadi sangat tinggi dan sistem bisa masuk ke kondisi thrashing — lalu membahas admission control sebagai penanganannya.

Pelajaran praktisnya untuk siapa pun yang self-host LLM untuk agen: kapasitas bukan cuma soal token per detik, tapi juga seberapa banyak sesi konteks panjang yang bisa ditampung cache secara bersamaan.

Sumber: [arxiv.org/abs/2612.29390v1](https://arxiv.org/abs/2612.29390v1)

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
