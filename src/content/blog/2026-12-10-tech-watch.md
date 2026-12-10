---
title: "Tech Watch — Kamis, 10 Des 2026"
publishDate: 2026-12-10 07:21:00
description: "Hindsight memori agen yang belajar, Gemini 4 masuk Hermes Agent lewat pilot Google AI Ultra, Heimdal masking PII sebelum LLM, dan AmphionLive agen suara full-duplex open-source."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. Hindsight: memori agen yang belajar

Hindsight adalah proyek open-source (MIT, Python) yang hari ini memuncaki GitHub trending dengan tambahan 1.573 star dalam sehari, total 68.339 star. Tagline-nya sederhana — "Agent Memory That Learns" — tapi posisinya menarik: alih-alih memperlakukan memori agen sebagai sekadar penyimpanan vektor untuk retrieval, Hindsight memposisikan memori sebagai lapisan yang belajar dari pengalaman agen. Proyek ini datang dengan dokumentasi, daftar integrasi, cookbook, benchmark publik, dan paper pendamping (arXiv 2512.12818), plus paket Python `hindsight-api` di PyPI.

Buat siapa pun yang membangun agen jangka panjang, ini referensi yang layak dibedah: bagaimana memori ditulis, diperbarui, dan dievaluasi — lengkap dengan benchmark yang bisa dibandingkan, bukan klaim marketing. Kalau lapisan memori agenmu selama ini hanya berupa catatan dan pencarian kemiripan, Hindsight menawarkan pola yang lebih terstruktur untuk dipelajari atau bahkan diadopsi sebagian.

Sumber: [hindsightai/hindsight di GitHub](https://github.com/hindsightai/hindsight)

## 2. Gemini 4 masuk Hermes Agent & OpenCode lewat Google AI Ultra

Google meluncurkan pilot baru mulai 9 Desember 2026: pelanggan Google AI Ultra bisa memakai paket personal mereka untuk mengakses model Gemini 4 langsung di dalam coding agent pihak ketiga — Amp, fx dari Vercel, Hermes Agent, omp, OpenClaw, OpenCode, dan Pi. Pilot berjalan sampai 9 Januari 2027, dengan allowance bulanan terpisah yang tidak mengurangi kuota di Antigravity, aplikasi Gemini, atau AI Studio. Model yang dibuka ada empat: Gemini 4 Neon (reasoning dalam, cepat), Carbon (paling capable untuk proyek long-horizon dan debugging sulit), Hydrogen (cepat dan efisien untuk coding interaktif), dan Gemini 3.5 Flash-Lite untuk pencarian cepat dan tugas latar.

Dua hal yang perlu dicatat: koneksinya bersifat inference-only — aplikasi tidak mendapat akses ke Gmail, Drive, atau API key — dan kelayakannya terbatas pada pelanggan Ultra individual atau manajer family plan dengan akun Gmail personal; paket Pro/Plus dan Workspace tidak termasuk. Buat pengguna Hermes Agent, ini jalur resmi pertama untuk menjalankan Gemini 4 di dalam harness sendiri tanpa API key berbayar terpisah.

Sumber: [Blog Google — Use your Google AI Ultra plan in eligible coding agents](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/)

## 3. Heimdal: masking PII sebelum teks masuk LLM

Paper ini memperkenalkan Bineric Heimdal, model yang menyamarkan data pribadi (PII) dalam teks sebelum teks itu dikirim ke LLM, lalu mengembalikan nilai aslinya ke dalam jawaban model. Pada benchmark pihak ketiga REDACT (13 bahasa Eropa), Heimdal hanya membocorkan 7,9% karakter data pribadi — lebih rendah dari GLiNER2 (12,9%) dan OpenAI privacy-filter (16,0%) — dan menjadi yang terendah di semua 13 bahasa. Penulisnya juga jujur soal batasnya: semua benchmark yang dipakai bersifat sintetis, dan di satu distribusi (Gretel English) model lain masih menang.

Pola mask-restore ini sangat relevan untuk aplikasi yang memproses data karyawan atau pelanggan lalu memanfaatkan LLM — termasuk API gratis yang kebijakannya tidak selalu jelas. Catatan pentingnya untuk konteks Indonesia: 25 bahasa yang didukung Heimdal masih bahasa-bahasa Eropa, jadi adopsi langsung untuk Bahasa Indonesia belum bisa diasumsikan; yang bisa dipinjam sekarang adalah arsitektur dan protokol evaluasinya.

Sumber: [arXiv 2612.13614 — Heimdal](https://arxiv.org/abs/2612.13614)

## 4. AmphionLive: agen suara full-duplex open-source

AmphionLive adalah agen interaksi suara full-duplex open-source yang merilis data, model, dan harness agennya sekaligus. Arsitekturnya mengikuti paradigma "interaction model": frontend suara yang cepat dan selalu aktif dipasangkan dengan agen LLM backend yang asinkron, sehingga pengguna bisa mendengar progres, menyela, atau mengarahkan tugas yang sedang berjalan sementara agen tetap menjalankan tool call. Modelnya (1.7B, 4B, 9B) mengambil keputusan giliran bicara dan interupsi setiap 80 milidetik, dan dataset EmiliaDuplex menyediakan 55,8 ribu jam dialog dua kanal multibahasa — diklaim sebagai korpus publik pertama untuk model interaksi dengan delegasi asinkron.

Yang membuatnya praktis: harness AmphionLive terintegrasi langsung ke DeepSeek Harness, Pi, Claude Code, dan Codex CLI. Ini cetak biru voice agent yang benar-benar bisa ngobrol sambil bekerja — bukan pola push-to-talk yang bergantian secara kaku — dan seluruhnya bisa dipelajari dari kode sumbernya.

Sumber: [arXiv 2612.13684 — AmphionLive](https://arxiv.org/abs/2612.13684)

## 5. LangBot: platform bot IM agentik siap produksi

LangBot adalah platform open-source (Apache-2.0, 20.599 star) untuk membangun bot AI agentik di banyak platform pesan sekaligus: Telegram, Discord, Slack, LINE, WeChat, QQ, Matrix, dan lainnya. Ia mengintegrasikan berbagai penyedia model dan orkestrasi — ChatGPT, DeepSeek, Claude, Gemini, GLM, Ollama, Dify, n8n, Langflow, Coze — lengkap dengan sistem plugin dan orkestrasi basis pengetahuan. Hari ini ia masuk trending dengan +265 star.

Untuk kebutuhan bot Telegram yang serius, LangBot menawarkan jalan pintas: plumbing multi-platform, manajemen plugin, dan integrasi model sudah jadi, tinggal fokus ke logika agennya. Alternatif yang patut dibandingkan sebelum menulis kerangka bot sendiri dari nol, terutama kalau bot yang sama suatu hari perlu hadir di platform lain.

Sumber: [langbot-app/LangBot di GitHub](https://github.com/langbot-app/LangBot)

## 6. MFlashKV dari MiniMax: KV cache langsung ke SSD NVMe

MFlashKV adalah repo C++ baru dari MiniMax (MIT, 2.650 star sejak 5 Desember) yang membiarkan kernel akselerator membaca dan menulis blok 4 KiB langsung di SSD NVMe. Setiap IoLink memegang satu pasangan antrean I/O NVMe, dan aplikasi mengelompokkan permintaan per link dalam dua tahap di stream native. Targetnya jelas: KV cache untuk konteks panjang tidak lagi harus seluruhnya tinggal di memori GPU yang mahal — sebagian bisa hidup di SSD dan ditarik saat dibutuhkan. Repo ini mendukung CUDA (SM90+) dan Ascend 950, lengkap dengan paper PDF di dalam repo.

Ini sejalan dengan arah riset lain minggu ini — embedding per-layer yang tabelnya bisa tinggal di SSD — dan sinyalnya konsisten: bottleneck LLM modern makin bergeser dari komputasi ke memori, dan SSD menjadi warga kelas satu dalam arsitektur serving. Buat yang menjalankan model lokal, ini arah yang menentukan seberapa panjang konteks yang realistis di perangkat sendiri.

Sumber: [MiniMax-AI/MFlashKV di GitHub](https://github.com/MiniMax-AI/MFlashKV)

## 7. wasmdroid: Android 17 jalan di tab browser

wasmdroid menjalankan Android 17 (LineageOS 24) sepenuhnya di dalam tab browser, di atas kernel Linux asli yang dikompilasi ke WebAssembly. Tidak ada instalasi dan tidak ada cloud phone: buka halamannya di wasmdroid.dev, jatuhkan berkas APK, dan aplikasinya berjalan. Proyek MIT ini dibangun di atas unkernel dan mengumpulkan 897 star sejak 6 Desember.

Di luar nilai wow-nya, ini menarik sebagai rig uji: memvalidasi APK dari browser tanpa emulator lokal yang berat atau perangkat fisik. Untuk workflow automation Android, kemampuan menjalankan APK di tab bisa menjadi jalur pemeriksaan cepat — dengan catatan performa dan kompatibilitasnya tentu perlu dibuktikan per aplikasi.

Sumber: [Aditya1404Sal/wasmdroid di GitHub](https://github.com/Aditya1404Sal/wasmdroid)

## 8. Skill agen yang berevolusi tanpa verifier eksternal

Paper "Reference-Free Skill-Based Self-Evolution for Professional Work" meneliti pertanyaan yang sangat praktis: bisakah agen memperbaiki skill-nya sendiri ketika tidak ada verifier eksternal yang bisa menilai berhasil atau gagal? Metode yang diusulkan, SkillOpt-GDP, memakai LLM untuk mengkritik trajectori agen, menghasilkan skill, dan memvalidasi usulan pembaruan — semuanya tanpa ground truth atau rubric. Hasilnya: skor rubric tertimbang GDPval naik hingga 5,0 poin absolut, dan skill yang dipelajari transfer ke tugas JobBench yang belum pernah dilihat dengan kenaikan hingga 4,3 poin.

Temuan diagnostiknya sama pentingnya: kualitas kritik menentukan apakah kandidat skill berguna, dan validasi menentukan apakah pembaruan dipertahankan dengan benar — verifikasi diri oleh LLM adalah bottleneck-nya. Buat siapa pun yang memelihara sistem skill agen, ini peta jalan yang konkret: investasi terbesar bukan di generasi skill, melainkan di kualitas kritik dan validasinya.

Sumber: [arXiv 2612.13587 — Reference-Free Skill-Based Self-Evolution](https://arxiv.org/abs/2612.13587)

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
