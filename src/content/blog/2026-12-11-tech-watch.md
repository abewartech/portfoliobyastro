---
title: "Tech Watch — Jumat, 11 Des 2026"
publishDate: 2026-12-11 07:21:00
description: "Hermes Agent v1.0.0 canary dengan Desktop app, ZAYA1.5-8B-Diffusion model coding difusi open-source, Grafana O11y-1 Flash untuk observability, dan enam jebakan mengukur biaya coding agent."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. Hermes Agent v1.0.0 canary + Desktop

NousResearch merilis Hermes Agent v1.0.0 dalam jalur canary pada 10 Desember 2026, lengkap dengan Hermes Desktop: paket DMG untuk macOS Apple Silicon serta MSIX untuk Windows x64 dan ARM64. Desktop-nya bisa memilih channel Stable, Canary, atau Main untuk webapp dan remote host, dan ada jalur migrasi dari instalasi berbasis source ke bundle Desktop, termasuk upgrade bundle Stable secara in-place. Rilis canary ini juga membawa validasi persetujuan eksplisit sebelum plugin diaktivasi.

Buat pengguna Hermes Agent yang selama ini menjalankan instalasi source (misalnya lewat gateway sendiri), ini sinyal bahwa proyeknya bergerak ke distribusi desktop yang lebih rapi: update terkelola per channel, bukan tarik repo manual. Canary tetap jalur uji — smoke test instalasi/chat native dilaporkan lulus untuk DMG/ZIP macOS arm64 dan MSIX Windows — jadi perlakukan sebagai pratinjau v1.0.0, bukan pengganti langsung instalasi produksi.

Sumber: [NousResearch/hermes-agent di GitHub](https://github.com/NousResearch/hermes-agent)

## 2. ZAYA1.5-8B-Diffusion: model coding difusi open-source

Zyphra merilis ZAYA1.5-8B-Diffusion, model bahasa difusi self-speculative dengan 8,8 miliar parameter total dan 1,3 miliar aktif. Satu set bobot yang sama menyusun blok token dengan masked diffusion lalu memverifikasinya secara autoregresif dalam forward pass yang sama, sehingga distribusi outputnya sama dengan decoding autoregresif tetapi hingga 2,1 kali lebih cepat. Model ini dilatih untuk kerja agen: skornya 61,1% di SWE-bench Verified dan rata-rata 49,5% di 16 eval coding, agentic, dan reasoning — setara Nemotron 3.5 Lightning dengan ukuran di bawah sepertiganya. Di satu NVIDIA B200, decoding-nya sekitar 1.200 token per detik untuk satu request dan di atas 25.000 token decode per detik untuk 128 request konkuren.

Model ini open source di bawah Apache 2.0 dengan dukungan vLLM sejak hari pertama. Kombinasi ukuran kecil, kecepatan, dan fokus agentic membuatnya kandidat subagent: model besar memegang perencanaan, model difusi kecil mengeksekusi tugas bulk dengan cepat — termasuk di hardware lokal.

Sumber: [Zyphra — ZAYA1.5-8B-Diffusion](https://www.zyphra.com/our-work/zaya1.5-8b-diffusion)

## 3. Grafana O11y-1 Flash & Gavel-1: model observability open-weight

Grafana Labs memperkenalkan dua model khusus pada 10 Desember 2026. Grafana O11y-1 Flash adalah model observability open-weight (Apache 2.0) hasil fine-tune Qwen3.8-27B pada 11.976 contoh giliran asisten dari sesi agen lengkap: ia membangun dashboard dari bahasa alami, menulis query, dan menginvestigasi insiden lintas metrik, log, dan trace — berjalan di infrastruktur tim sendiri sehingga telemetri sensitif tidak perlu dikirim ke API model pihak ketiga. Di benchmark terbuka o11y-bench, model ini menyelesaikan 52 dari 64 tugas (81,3%) di ketiga percobaan, dibanding 41 dari 64 (64,1%) hasil terbaik Qwen3.8-27B di leaderboard resmi. Pasangannya, Grafana Gavel-1, adalah keluarga model keputusan yang membaca percakapan agen AI dan menilai apakah agen melakukan apa yang diminta pengguna.

Framing Grafana menarik: satu model membawa AI ke observability, model lain membawa observability ke AI — menjawab dua keluhan teratas di survei mereka, atribusi biaya yang tidak jelas dan kualitas output yang tidak terprediksi. Karena bobot dan benchmark-nya terbuka, klaimnya bisa diverifikasi sendiri sebelum diadopsi.

Sumber: [Grafana Labs — Specialized Open Weight and Decision Models for Observability](https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/)

## 4. Enam jebakan mengukur biaya coding agent

Benchmark agen kini melaporkan dolar di samping akurasi, tetapi biayanya biasanya diestimasi dari jumlah token dan satu daftar harga provider, di satu suite tugas, satu run, satu urutan eksekusi. Paper ini membandingkan code mode (pemanggilan tool secara programatik) melawan native tool calling di enam model dari lima provider plus empat harness open-source lain, pada dua suite tugas (8.520 sel terencana) dengan protokol pra-registrasi dan metering di gateway. Di suite kedua, code mode lebih murah per tugas untuk DeepSeek (−21,8%) dan gpt-6-luna (−16,6%), dan penghematan itu bertahan setelah koreksi Holm serta re-run counterbalanced — tetapi tidak muncul di batch pertama.

Enam jebakannya konkret: (1) volume token bukan biaya — tanpa akuntansi cache, tanda efek code mode berbalik di tiga dari enam model; (2) konfigurasi cache adalah bagian dari perlakuan — memindah breakpoint cache membuat matriks yang sama 3,4 kali lebih murah; (3) akuntansi bisa hilang — 128,1 juta token input tiba tanpa rincian cache di satu endpoint kompatibilitas; (4) urutan eksekusi membawa biaya — satu konfigurasi bervariasi 1,75–3,82 kali lipat tergantung slotnya; (5) biaya tanpa kualitas menyesatkan — satu model terlihat 54% lebih mahal per tugas tetapi 101% lebih mahal per tugas terselesaikan; (6) satu suite tidak cukup — replikasi pra-registrasi di suite kedua gagal untuk keempat provider. Penulis merilis checklist pengukuran biaya beserta gateway, log, dan kode analisisnya.

Sumber: [arXiv 2612.15434 — Six Pitfalls in Measuring the Cost of Coding Agents](https://arxiv.org/abs/2612.15434)

## 5. iDroid: iOS asli jalan di Android tanpa root

iDroid menjalankan sistem iOS tanpa modifikasi — sampai Home Screen dan aplikasinya — secara native di CPU arm64 HP Android, di dalam aplikasi biasa, tanpa root, tanpa flashing, dan tanpa emulasi CPU. Triknya: program kecil bernama `ikernel` menggantikan peran kernel XNU Apple; setiap system call iOS dicegat via seccomp dan dijawab ikernel, tiap proses iOS berjalan sebagai proses Linux di sandbox aplikasi, dan Metal diterjemahkan ke Vulkan di GPU yang didukung (hingga refresh rate layar, dengan fallback rendering CPU). Setelah setup awal, iOS boot ke Home Screen di bawah satu menit, dan berkas .ipa tak terenkripsi bisa diinstal — unduhan App Store yang terenkripsi tidak akan jalan. Proyek GPL-3.0 ini mengumpulkan 4.806 star sejak 9 Desember dan secara eksplisit tidak membundel perangkat lunak Apple: firmware diunduh langsung dari server Apple ke perangkat.

Statusnya masih work in progress dengan fitur yang belum lengkap, tetapi sebagai rig uji ia menarik: memvalidasi perilaku aplikasi iOS dari HP Android tanpa Mac dan tanpa emulator berat. Untuk workflow yang sudah akrab dengan emulator Android, ini membalik arah virtualisasinya.

Sumber: [tiann/iDroid di GitHub](https://github.com/tiann/iDroid)

## 6. Qwen-SVG: gambar, video, teks, dan audio dalam satu file SVG

Qwen-SVG mengusulkan representasi multimodal yang ditulis sepenuhnya sebagai kode: satu berkas SVG memuat gambar, animasi, teks, dan suara sekaligus. CodeImage menggambar bentuk dengan elemen `<path>` dan gradien untuk cahaya-bayangan, CodeVideo menganimasikannya dengan `<animateTransform>` dan keyframe CSS, CodeLanguage menata teks multibahasa dengan `<text>` atau menelusuri bentuk huruf dengan path, dan CodeAudio mengkode suara sebagai koefisien cosinus terkuantisasi plus envelope noise yang direkonstruksi decoder JavaScript menjadi waveform. Contoh adegan teh mereka memuat penampilan, gerakan, subtitle, dan suara karakter dalam satu SVG yang dirender browser.

Daya tariknya untuk pengembang web: aset multimodal menjadi eksplisit dan bisa diedit per bagian — ubah satu path, satu keyframe, atau satu koefisien, bukan regenerasi piksel dari nol. Ini sejalan dengan arah riset lain minggu ini yang memperlakukan kode sebagai representasi bersama untuk agen multimodal.

Sumber: [QwenLM/Qwen-SVG di GitHub](https://github.com/QwenLM/Qwen-SVG)

## 7. Gemini Transcribe 1 & Live 1

Google meluncurkan dua model speech-to-text baru pada 10 Desember 2026. Gemini Transcribe Live 1 menangani streaming real-time di 88 bahasa untuk voice agent dan panggilan telepon bising (termasuk telefoni 8 kHz), sedangkan Gemini Transcribe 1 memproses audio rekaman hingga delapan jam dengan timestamp per kata dan pemisahan hingga delapan pembicara pada rekaman di bawah 15 menit. Keduanya mendukung hingga 1.000 istilah kustom agar kosakata khusus — nama obat, nomor akun, istilah teknis — dikenali dengan benar. Di Voice Arena, Transcribe Live 1 menempati peringkat pertama streaming untuk word error rate dan akurasi entitas. Keduanya tersedia hari ini di Google AI Studio dan Gemini API, dan pembaruannya menyusul ke aplikasi Gemini dan YouTube.

Untuk pipeline konten yang mengandalkan caption — Shorts, podcast, klip — kombinasi istilah kustom dan timestamp per kata adalah fitur yang paling terasa: nama dan istilah yang biasanya salah dengar bisa dipaksa benar sejak transkripsi.

Sumber: [Blog Google — Gemini Transcribe 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/)

## 8. OpenWrt persempit masa dukungan keamanan

Proyek OpenWrt mengumumkan perubahan kebijakan dukungan keamanan pada 8 Desember 2026. Kebijakan lama menjamin tiap rilis mayor didukung minimal satu tahun atau enam bulan setelah rilis mayor berikutnya; kebijakan baru: tiap rilis mayor didukung hanya sampai rilis mayor berikutnya terbit, sehingga pemeliharaan keamanan hanya mencakup branch pengembangan utama dan satu seri stabil pada satu waktu. Dampaknya: OpenWrt 24.10 sudah end-of-life sejak September 2026 dan tidak lagi menerima perbaikan keamanan, sementara 25.12 adalah seri stabil yang didukung hingga rilis mayor berikutnya (diperkirakan Februari 2027). Rilis final 24.10.9 direncanakan dalam dua minggu dan 25.12.7 dalam seminggu; daftar Security Advisories di wiki dihentikan, dengan perbaikan keamanan didokumentasikan di release notes atau GitHub Security Advisories — dan tidak semua perbaikan mendapat CVE.

Alasan proyeknya transparan: pemeliharaan rilis lama ditangani relawan dalam jumlah kecil, dan mereka memilih jujur soal batasnya daripada memberi rasa aman palsu. Bagi pengguna dan penjual perangkat OpenWrt, implikasinya praktis: rencanakan upgrade ke 25.12 sekarang, dan perlakukan perangkat yang tidak lagi didukung 25.12 sebagai kandidat penggantian.

Sumber: [OpenWrt Announce — Changes to the Security Support Policy](https://lists.openwrt.org/pipermail/openwrt-announce/2026-December/000091.html)

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
