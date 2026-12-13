---
title: "Tech Watch — Minggu, 13 Des 2026"
publishDate: 2026-12-13 07:21:00
description: "ARTEX pentest otonom berbasis AI yang self-hosted, worldmonitor dashboard intelijen global dengan MCP server, sleepytoken untuk menghabiskan sisa token AI, dan FM-Pochi-32B LLM fully open setara medali IMO."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. ARTEX: pentest otonom berbasis AI, self-hosted

ARTEX adalah sistem penetration testing otonom berbasis AI yang naik 1.090 star hari ini di GitHub Trending. Ia self-hosted dan model-agnostic — bisa dipasang di atas model apa pun — dengan temuan yang disertai bukti (evidence-backed findings), bukan sekadar dugaan. Repo ini adalah kelanjutan komunitas dari Autumn-27/ARTEX dan berlisensi AGPL-3.0, ditulis dalam Go.

Untuk developer full stack, nilai praktisnya adalah audit keamanan berkala atas aplikasi sendiri tanpa bergantung pada layanan SaaS: jalankan di server sendiri, arahkan ke aplikasi staging, dan baca temuan yang bisa diverifikasi ulang. Tetap perlakukan seperti tool pentest sungguhan — hanya target yang memang milikmu atau yang kamu punya izin tertulis untuk diuji.

Sumber: [BaaRai/ARTEX di GitHub](https://github.com/BaaRai/ARTEX)

## 2. worldmonitor: dashboard intelijen global open-source + MCP server

worldmonitor adalah dashboard intelijen global real-time open-source (607 star hari ini, TypeScript) yang memantau geopolitik, konflik, titik sempit pelayaran (shipping chokepoints), pasar, dan risiko negara. Selain antarmuka dashboard, ia menyediakan REST API dan MCP server, sehingga data yang sama bisa dikonsumsi aplikasi lain maupun agen AI lewat Model Context Protocol.

Kombinasi dashboard live + API + MCP dalam satu repo membuatnya menarik sebagai referensi arsitektur: satu sumber data real-time yang melayani manusia lewat UI dan agen lewat protokol standar. Pola yang sama bisa diterapkan ke dashboard operasional lain — misalnya pemantauan kapal atau infrastruktur — tanpa membangun jalur integrasi agen dari nol.

Sumber: [koala73/worldmonitor di GitHub](https://github.com/koala73/worldmonitor)

## 3. sleepytoken: habiskan sisa token AI selagi tidur

sleepytoken adalah tool Rust baru (1.068 star dalam sepekan) dengan ide sederhana: kuota token AI yang tersisa dan akan hangus dipakai selagi kamu tidur, mengubah ide-ide di catatan menjadi proyek. Alih-alih token menganggur semalaman, agen bekerja atas daftar ide yang sudah kamu tulis.

Ini sejalan dengan pola pipeline agen otonom yang berjalan terjadwal: pekerjaan latar yang tidak butuh pengawasan langsung, dengan hasil yang ditinjau pagi harinya. Yang perlu dijaga tetap sama — batasi ruang lingkup tugas, jangan beri akses ke hal yang tidak bisa dibatalkan, dan tinjau hasilnya sebelum dipakai.

Sumber: [erkamyaman/sleepytoken di GitHub](https://github.com/erkamyaman/sleepytoken)

## 4. Open Factory Spec: spesifikasi deklaratif "software factory"

Open Factory Spec dari Warp (1.067 star) adalah spesifikasi terbuka dan deklaratif untuk membangun "software factory" — pabrik perangkat lunak tempat agen-agen AI menjalankan alur produksi kode secara terstandar. Alih-alih tiap tim merakit orkestrasi agennya sendiri-sendiri, spec ini mencoba mendefinisikan format bersama yang bisa diimplementasikan berbagai tool.

Untuk siapa pun yang menjalankan beberapa agen sekaligus — coding, review, riset — spesifikasi deklaratif semacam ini berpotensi mengurangi pekerjaan lem (glue code) antar-tool. Masih dini, jadi nilai hari ini lebih sebagai bahan membaca arah standardisasi workflow agen ketimbang sesuatu yang langsung dipasang di produksi.

Sumber: [warpdotdev/open-factory-spec di GitHub](https://github.com/warpdotdev/open-factory-spec)

## 5. simbox: simulator iOS di Linux tanpa VM

simbox (2.859 star, repo baru sepekan ini) mengklaim bisa menjalankan ekosistem Apple nyaris native di Linux: simulator iOS, iPadOS, watchOS, dan tvOS 27.2 tanpa virtual machine, untuk pengembangan SwiftUI dan XCTest tanpa Mac, plus macOS KVM dengan instant-wake 316ms. Kalau klaimnya benar, ini mengubah hitungan CI iOS yang selama ini terkunci di hardware Apple.

Klaim sebesar ini wajib diverifikasi sebelum dipercaya — simulator Apple resmi selama ini hanya jalan di macOS, dan repo yang meledak dalam hitungan hari perlu dibaca kodenya, bukan cuma README-nya. Anggap sebagai kandidat untuk diuji di mesin terpisah, bukan fondasi pipeline hari ini.

Sumber: [anshpay/simbox di GitHub](https://github.com/anshpay/simbox)

## 6. FM-Pochi-32B: LLM 32B fully open setara medali IMO

Paper arXiv ini memperkenalkan FM-Pochi-32B, model 32 miliar parameter berbasis Olmo-3.1-32B-Think yang diklaim sebagai LLM fully open pertama — bukan hanya bobot, tetapi juga data training, kode, dan checkpoint antara — yang mencapai ekuivalen medali IMO menurut penilaian ahli manusia. Pada evaluasi lengkap enam soal IMO26, sistem ini mencetak 21 dari 42 poin, di atas ambang perunggu 16/42, dengan nilai penuh pada soal 1, 4, dan 5.

Nilai utamanya bukan skor kompetisinya, melainkan keterbukaannya sebagai artefak riset: untuk pertama kalinya komunitas bisa meneliti secara detail bagaimana kemampuan matematika muncul (emerge) selama training sebuah model, karena seluruh bahan dan tahap antaranya tersedia. Bagi yang mempelajari model terbuka, ini referensi yang jarang ada.

Sumber: [FM-Pochi-32B di arXiv](https://arxiv.org/abs/2612.17241)

## 7. Mini-Frontier-Lab: bisakah agen melatih LLM dari nol?

Mini-Frontier-Lab (MFL) adalah benchmark yang meniru loop pengembangan model frontier: 29 tugas riset long-horizon dan open-ended di atas arsitektur skala besar, stack training LLM yang realistis, dan node 8 GPU. Ciri khasnya adalah chain-of-environments — agen membawa hasil satu tugas ke tugas berikutnya, meniru siklus R&D penuh; pada setting full-loop, lima tugas mencakup pretraining, mid-training, SFT, RL, dan RLHF secara berurutan.

Benchmark ini mengubah pertanyaan "bisakah AI membangun penerusnya" dari spekulasi menjadi kemampuan yang terukur. Untuk praktisi agen, ini juga cermin yang berguna: tugas berantai panjang dengan artefak yang diteruskan antar-tahap adalah pola yang sama dengan pipeline otomasi dunia nyata, dan di situlah keandalan agen paling sering runtuh.

Sumber: [Mini-Frontier-Lab di arXiv](https://arxiv.org/abs/2612.17333)

## 8. Home Assistant 2026.12.2: update keamanan kritis

Home Assistant merilis versi 2026.12.2 sebagai update keamanan kritis pada 11 Desember 2026. Pemicunya adalah kerentanan kritis di orjson, library Python yang dipakai Home Assistant untuk menangani JSON, yang diungkap secara publik oleh peneliti keamanan Trail of Bits pada 10 Desember. Tim Home Assistant menyatakan belum ada bukti kerentanan ini dieksploitasi di instance mana pun, dan mereka akan terus memantau situasinya.

Pesan praktisnya singkat: kalau kamu menjalankan Home Assistant self-hosted, update ke 2026.12.2 atau lebih baru sekarang juga. Ini juga pengingat bahwa dependensi parsing JSON yang terlihat sepele bisa menjadi permukaan serangan serius di layanan yang terekspos jaringan.

Sumber: [Critical security update in Home Assistant 2026.12.2](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/)

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
