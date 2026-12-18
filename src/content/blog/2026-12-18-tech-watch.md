---
title: "Tech Watch — Jumat, 18 Des 2026"
publishDate: 2026-12-18 07:21:00
description: "Mistral 5 Nano & Flash rilis preview, skills resmi Gemini dan DeskDive ramai, plus peringatan CVE Keycloak dan web agent terbuka MolmoWeb2."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. Mistral 5 Nano & Flash

Mistral mengumumkan preview keluarga Mistral 5 — Nano dan Flash — yang mereka sebut model terbuka ultra-efisien dengan performa kelas frontier di ukuran dan biaya yang jauh lebih kecil. Model ini dikembangkan bersama NVIDIA, dengan penekanan pada pertahanan siber dan penolakan tugas berbahaya, dan tersedia di bawah lisensi open-weight yang fleksibel.

Buat developer yang menjalankan workload AI sendiri, model kecil yang efisien berarti biaya inference lebih rendah dan opsi self-hosting yang lebih realistis. Layak dibandingkan dengan model terbuka lain yang sedang kamu pakai sebelum memutuskan migrasi.

Sumber: [mistral.ai/news/mistral-5](https://mistral.ai/news/mistral-5/)

## 2. google-gemini/gemini-skills

Repo resmi Google ini berisi skills untuk Gemini API, SDK, dan interaksi model/agen, dan masuk trending GitHub hari ini dengan tambahan sekitar 265 bintang. Skills semacam ini adalah paket instruksi yang bisa dipakai agen coding agar memahami cara memakai API dengan benar.

Kalau kamu membangun agen atau integrasi berbasis Gemini, mulai dari skills resmi jauh lebih aman daripada menebak pola dari dokumentasi saja — contoh dan batasannya datang langsung dari pemilik platform.

Sumber: [github.com/google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)

## 3. lymvista/DeskDive

DeskDive adalah alternatif open-source untuk OpenAI Skydive yang ditulis dengan Rust, berukuran sekitar 17 MB, dan berjalan di Linux, Windows, serta macOS. Ia mendukung DeepSeek, Gemini Live, Ollama, atau model lain, plus MCP lewat stdio, dan repo barunya sudah mengumpulkan lebih dari 2.200 bintang dalam seminggu.

Pola agen voice/screen yang ringan dan model-agnostic seperti ini menarik untuk otomasi desktop tanpa terkunci satu vendor. Dukungan MCP juga membuatnya mudah disambungkan ke tooling agen yang sudah ada.

Sumber: [github.com/lymvista/DeskDive](https://github.com/lymvista/DeskDive)

## 4. gofiber/fiber

Fiber, framework web Go yang terinspirasi Express, naik sekitar 385 bintang di trending hari ini. API-nya yang familiar bagi developer Node membuat transisi ke Go terasa ringan, sementara performanya khas Go.

Untuk layanan yang butuh throughput tinggi — misalnya API publik atau gateway — Fiber adalah kandidat yang patut di-benchmark melawan stack Laravel/Node yang biasa kamu pakai.

Sumber: [github.com/gofiber/fiber](https://github.com/gofiber/fiber)

## 5. aquasecurity/trivy

Trivy adalah scanner keamanan serbaguna dari Aqua Security untuk mencari kerentanan, misconfiguration, secrets, dan menghasilkan SBOM di container, Kubernetes, repo kode, dan cloud. Hari ini ia naik sekitar 369 bintang di trending.

Satu tool untuk banyak permukaan serangan membuatnya praktis dipasang di CI maupun dijalankan manual untuk audit server self-hosted. Kalau belum ada scanning rutin di pipeline kamu, Trivy adalah titik mulai yang murah.

Sumber: [github.com/aquasecurity/trivy](https://github.com/aquasecurity/trivy)

## 6. CVE-2026-127227 — Keycloak authentication bypass

Sebuah celah authentication bypass yang berujung account takeover di Keycloak tercatat sebagai CVE-2026-127227 dan ramai dibahas di Hacker News. Keycloak banyak dipakai sebagai identity provider self-hosted, jadi dampaknya langsung ke sistem login produksi.

Kalau kamu atau klienmu menjalankan Keycloak sendiri, cek versi yang terpasang dan prioritaskan patch-nya hari ini juga — celah bypass autentikasi tidak menunggu jadwal maintenance.

Sumber: [nvd.nist.gov/vuln/detail/cve-2026-127227](https://nvd.nist.gov/vuln/detail/cve-2026-127227)

## 7. Goodbye Electron: Rune (OpenCode v2.6.0)

Changelog OpenCode v2.6.0 mengangkat Rune sebagai pendekatan native untuk aplikasi desktop dan web, diposisikan sebagai pengganti Electron. Judulnya saja sudah memicu diskusi besar di Hacker News, tanda banyak developer lelah dengan overhead Electron.

Buat yang masih membangun aplikasi desktop dengan Electron, ini sinyal untuk memantau kematangan alternatif native — terutama soal ukuran bundle, konsumsi memori, dan kemudahan distribusi.

Sumber: [opencode.ai/changelog/v2.6.0](https://opencode.ai/changelog/v2.6.0)

## 8. MolmoWeb2 — Open Visual Web Agents

Paper arXiv ini memperkenalkan MolmoWeb2, web agent visual terbuka yang dilatih dengan reinforcement learning untuk mengoperasikan browser secara langsung. Berbeda dengan agen terkuat yang umumnya tertutup di balik API proprietary, MolmoWeb2 membuka detail prosedur training-nya.

Keterbukaan itu membuatnya berharga sebagai bahan belajar: kamu bisa mempelajari bagaimana web agent dilatih, bukan hanya memakainya sebagai kotak hitam.

Sumber: [arxiv.org/abs/2612.27067](http://arxiv.org/abs/2612.27067v1)

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
