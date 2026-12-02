---
title: "Tech Watch — Rabu, 2 Des 2026"
publishDate: 2026-12-02 07:21:00
description: "Amazon Ergo open-weights untuk coding, Caveling-2-Mini hemat token, ty 1.0 siap produksi, dan data biaya prompt cache yang mengejutkan."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. Amazon Ergo: model open-weights untuk coding & agen

Amazon merilis Ergo, model reasoning agentic berarsitektur mixture-of-experts dengan 1,1 triliun parameter total dan 55 miliar parameter aktif per token. Model ini dirancang khusus untuk software engineering dan workflow agen, dan dirilis sebagai open-weights penuh: bisa dijalankan di hardware sendiri, di-fine-tune dengan data sendiri, dan dipakai untuk produk komersial di bawah lisensi gratis Amazon.

Di benchmark publik seperti DeepSWE, AutomationBench-AA, dan Terminal-Bench Science 0.1, Ergo menempati peringkat pertama di antara model open-weights asal AS pada ketujuh benchmark coding yang dilaporkan. Harganya juga agresif: $1 per juta token input dan $3 per juta token output di Amazon Bedrock, dengan kecepatan lebih dari 400 token output per detik. Buat yang membangun agen coding atau mempertimbangkan self-hosting model frontier, Ergo layak masuk daftar evaluasi.

Sumber: [Amazon Ergo](https://www.aboutamazon.com/amazon-ergo)

## 2. Caveling-2-Mini: akurasi sama, 43% token reasoning lebih sedikit

Caveling-2-Mini adalah hasil post-training Inkling-2-Mini (26B total, 3,4B aktif, konteks 1M token) yang dilatih untuk melewati loop penalaran berulang. Pada effort tertinggi, model ini mempertahankan 100,5% akurasi model dasar dengan 43,1% token reasoning lebih sedikit, setara percepatan rata-rata 1,71× sampai jawaban selesai. Bobotnya dirilis terbuka di bawah Apache-2.0.

Tekniknya menarik: hanya 168 tensor proyeksi attention yang dilatih, sisanya byte-identical dengan checkpoint dasar, sehingga serving stack tidak berubah. Untuk agen lokal yang sensitif biaya token, model hemat reasoning seperti ini bisa memangkas biaya dan latensi secara nyata tanpa mengorbankan kualitas.

Sumber: [Caveling-2-Mini](https://caveman.so/news/introducing-caveling-2-mini)

## 3. ty 1.0: type checker Python tercepat siap produksi

Astral (pembuat uv dan Ruff) merilis ty 1.0, type checker dan language server Python yang ditulis dalam Rust. ty kini menjadi type checker default dan paling luas dipakai di OpenAI, dengan median speedup 24× dan penurunan peak memory 73% dibanding tool sebelumnya. Astral menyatakan ty siap direkomendasikan untuk penggunaan produksi oleh semua pengguna.

Versi 1.0 membawa solver generics baru, inferensi dua arah, dukungan bawaan untuk Pydantic, Django, pytest, dan attrs, serta fitur migrasi seperti `ty check --fix` dan diagnostic baseline untuk adopsi bertahap di CI. Kalau proyek Python masih memakai mypy atau Pyright, ini saat yang tepat untuk mencobanya.

Sumber: [ty 1.0](https://astral.sh/blog/ty-1.0)

## 4. Biaya jeda prompt cache: 23,1% tagihan Claude habis untuk rebuild

Analisis 30 hari traffic coding-agent menunjukkan 23,1% total tagihan Claude habis untuk membangun ulang prompt cache yang kedaluwarsa saat developer jeda, berbanding 9,3% pada model GPT. Penyebabnya bukan harga per token (multiplier cache sama), melainkan TTL default: Claude 5 menit, GPT minimum 30 menit. Pada jeda 5–30 menit, Claude kehilangan 15,2% tagihan sedangkan GPT hanya 0,8%.

Satu jeda 8 menit pada sesi Opus 5.5 sebesar 210 ribu token mengubah cache read $0,04 menjadi cache write $1,05, dan itu terjadi pada 81% jeda di jendela tersebut. Artikel ini juga menguji lima mitigasi; yang paling efektif adalah adaptive keep-alive ping dengan `max_tokens: 0` yang menghemat bersih sekitar 8–9%. Wajib dibaca bagi yang menjalankan agen coding berbayar.

Sumber: [Claude 5-minute prompt cache vs GPT 30-minute cache](https://www.requesty.ai/blog/claude-5-minute-prompt-cache)

## 5. EnvOpt: mengoptimalkan environment untuk post-training agen

Paper arXiv ini memperkenalkan EnvOpt, framework closed-loop yang memperbaiki agen tool-using dengan mengoptimalkan environment pelatihannya secara rekursif. Environment berevolusi mengikuti target pelatihan yang terlacak, peta perilaku agen, dan penyempurnaan konteks berbasis umpan balik, sehingga agen membaik karena dunianya ikut membaik.

Hasilnya menunjukkan gain besar pada τ²-Bench, BFCL-v4, dan AppWorld. Bagi yang melakukan post-training agen sendiri, gagasan bahwa kurikulum environment sama pentingnya dengan bobot model adalah arah riset yang patut diikuti.

Sumber: [EnvOpt — arXiv:2611.41901](https://arxiv.org/abs/2611.41901)

## 6. Seen Is Set in Stone: agen LLM tidak tahu kapan harus tidak melihat

Paper ini menunjukkan agen LLM sering membaca record yang pembacaannya mengunci fakta yang dibutuhkan secara permanen. Trap read seperti ini muncul pada 25–75% episode dan menurunkan keberhasilan tugas, sementara pengingat per-record menghilangkan sebagian besar trap read tersebut.

Temuan ini relevan untuk desain agen yang berinteraksi dengan sistem nyata: membaca bukan selalu tindakan netral. Agen yang baik perlu tahu kapan membaca justru merusak state, dan guardrail sederhana bisa mencegahnya.

Sumber: [Seen Is Set in Stone — arXiv:2611.41883](https://arxiv.org/abs/2611.41883)

## 7. Remote MCP Endpoints After the Stateless Revision

Paper terbaru ini membahas endpoint MCP remote setelah revisi stateless pada protokol Model Context Protocol. Seiring MCP menjadi standar koneksi tool untuk agen, perubahan semantik stateless berdampak langsung pada cara server MCP dibangun, di-deploy, dan dikonsumsi dari jarak jauh.

Kalau sedang membangun atau mengintegrasikan MCP server, paper ini adalah bacaan wajib untuk memahami implikasi revisi tersebut sebelum arsitektur terlanjur mengunci asumsi lama.

Sumber: [arXiv:2611.41880](https://arxiv.org/abs/2611.41880)

## 8. tdl-next: downloader Telegram cepat berbasis Rust

tdl-next adalah downloader, uploader, dan exporter Telegram yang cepat dan resumable, ditulis dalam Rust dengan antarmuka CLI dan TUI full-screen. Repo baru ini sudah mengumpulkan lebih dari 1.400 bintang dalam seminggu.

Untuk kebutuhan arsip media, ekspor chat, atau otomasi berbasis Telegram, tool native yang resumable seperti ini jauh lebih andal daripada script ad-hoc. Layak dicoba sebagai pengganti atau pelengkap tool Telegram yang sudah ada.

Sumber: [tdl-next di GitHub](https://github.com/beautifulrem/tdl-next)

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
