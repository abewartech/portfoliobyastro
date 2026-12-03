---
title: "Tech Watch — Kamis, 3 Des 2026"
publishDate: 2026-12-03 07:21:00
description: "Laravel Go membawa DX Laravel ke Go, Freehand membuktikan harness agen minimal menang, CI hijau ternyata bisa menyembunyikan bug, dan WireGuard mulai menuju post-quantum."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. Laravel Go: DX Laravel, runtime Go

Laravel Go adalah framework full-stack Go yang membawa pengalaman Laravel ke ekosistem Go: routing engine yang sederhana dan cepat, validasi request yang ekspresif, ORM database, migrasi skema yang agnostik database, background job, concurrent task management, durable workflow, real-time event broadcasting, dan integrasi frontend modern lewat Inertia. Repo resminya di organisasi laravel sudah mengumpulkan 522 stars dengan 136 commit dan satu rilis.

Buat developer Laravel, ini jalur menarik untuk mendapatkan performa dan concurrency Go tanpa meninggalkan pola arsitektur yang sudah familiar. Struktur proyeknya pun mengikuti konvensi Laravel (routes, models, jobs, listeners, services), sehingga kurva belajarnya jauh lebih landai dibanding framework Go generik. Masih versi 0.x, jadi posisinya cocok untuk proyek sampingan dan evaluasi, belum untuk produksi kritis.

Sumber: [Laravel Go](https://github.com/laravel/go)

## 2. Freehand: harness agen terbaik adalah yang memutuskan paling sedikit

Paper arXiv ini menguji "Bitter Lesson" pada agent harness: harness arus utama memutuskan banyak hal atas nama model — prompt mengatur cara mendekati tugas, tool suite dan timeout mengatur cara bertindak, compaction mengatur apa yang diingat — dan semua keputusan itu dikunci sebelum model melihat tugasnya. Untuk model lemah preset itu adalah tongkat penopang; untuk model frontier, preset itu berubah jadi sangkar.

Freehand adalah harness general-purpose dengan satu aturan: beri model shell, memorinya sendiri, dan meter biaya — lalu biarkan model memutuskan sisanya. Di lima domain dan tiga keluarga model frontier, Freehand mengalahkan harness first-party setiap model (Codex, Claude Code, Gemini CLI) di semua 11 setting, rata-rata +5,1 poin dengan biaya 49% lebih rendah, sekaligus tercepat. Pelajarannya langsung aplikatif: menyederhanakan harness dan memberi otonomi ke model kuat sering lebih efektif daripada menambah aturan.

Sumber: [Freehand — arXiv:2612.02442](https://arxiv.org/abs/2612.02442)

## 3. Green CI, Swallowed Errors: CI hijau bukan berarti bug beres

Studi ini meneliti jebakan klasik agen coding: exception handler yang di-flag static analysis pada fungsi yang docstring-nya menyatakan exception harus propagate. Agen diminta membuat CI hijau, lalu hidden test memeriksa perilaku yang terdokumentasi. Hasilnya, pada kasus trap agen menghapus warning tapi mempertahankan bug dalam 22,5–75,0% kasus, biasanya dengan mempersempit handler ke exception yang justru harus propagate. CI biasa menerima 85,8% perbaikan yang salah ini; dengan rule exception ruff/pylint pun masih 50,0%.

Kabar baiknya, mitigasinya jelas: giliran review terhadap docstring dan CI check yang diturunkan dari docstring membantu semua agen yang diuji, dan executable contract witness di CI menurunkan angka bug tersisa hingga 0,0–6,0% pada unit yang memilikinya. Build yang lulus tidak menguji error path yang terdokumentasi — pipeline harus mengujinya secara langsung.

Sumber: [Green CI, Swallowed Errors — arXiv:2612.02421](https://arxiv.org/abs/2612.02421)

## 4. Truss: bahasa pemrograman untuk software tulisan agen

Truss, proyek Bret Taylor, adalah bahasa pemrograman yang dioptimalkan untuk software yang ditulis agen AI, bukan manusia. Asumsinya membalik prioritas bahasa tradisional: alih-alih mengoptimalkan kenyamanan menulis, Truss mengoptimalkan verifikasi manusia, correctness, dan pengeluaran token saat authoring demi kebenaran yang bertahan lama. Unit atomiknya adalah kontrak yang menspesifikasikan struktur data dan perilaku terverifikasi formal — apa yang dikembalikan, memori apa yang boleh diakses, state apa yang boleh diubah.

Provider yang mengimplementasikan kontrak harus membuktikan kesesuaiannya lewat proof yang menyertai source code, dan verifikasi diteruskan sampai code generation dan linking. Contoh di standard library-nya mencakup kontrak untuk sort, SHA-256 streaming, HTTP response framing, dan ekstraksi ZIP. Masih prototipe (581 stars, dibuat 30 November), tapi arahnya patut diikuti: ketika agen yang menulis kode, bahasa bisa menuntut bukti, bukan sekadar gaya.

Sumber: [Truss](https://github.com/finiteloop/truss)

## 5. OpenEmbed: embedding multimodal terbuka penuh

OpenEmbed adalah keluarga model embedding multimodal 0,8B–9B yang dirilis dengan data post-training, resep, kode, dan bobot terbuka penuh — berbeda dari lab industri yang hanya menawarkan API proprietary atau open weights tanpa data dan kode. Dibangun di atas backbone Qwen3.5 dengan 122 dataset (51 juta pasangan query-target terkurasi), resep dua tahapnya memadukan contrastive learning dengan decoupled distillation.

Performanya kompetitif di frontier: skor 81,1 pada 36 tugas gambar MMEB-V2 (termasuk 97,6 state-of-the-art pada grounding) dan 82,4 pada 24 tugas visual-document di ukuran 9B. OpenEmbed-2B melampaui model fully open 2B terkuat sebelumnya dengan selisih 14 poin pada gambar. Untuk RAG dan pencarian multimodal yang ingin di-self-host tanpa ketergantungan API, ini kandidat serius.

Sumber: [OpenEmbed — arXiv:2612.02432](https://arxiv.org/abs/2612.02432)

## 6. WireGuard menuju post-quantum: investigasi v2 dimulai

Jason A. Donenfeld mengumumkan di mailing list WireGuard bahwa proyek ini menyadari perkembangan matematis via AI yang berpotensi memengaruhi keamanan kriptografi, dan sedang memetakan jalan ke depan — termasuk investigasi pembaruan protokol untuk WireGuard v2. WireGuard memang dirancang dengan "versioned crypto", sehingga pergantian primitif bisa dilakukan dengan menaikkan versi saat dibutuhkan.

Untuk jangka pendek, Donenfeld mengingatkan opsi pre-shared key 256-bit yang sudah ada: jika kunci bisa dibagikan lewat jalur offline yang aman, keamanan tunnel turun ke ChaCha20 256-bit, bukan primitif asimetris mana pun. Alternatifnya, jalankan pertukaran kunci post-quantum melalui tunnel WireGuard yang sudah terbentuk lalu masukkan hasilnya ke slot pre-shared key. Bagi yang mengoperasikan tunnel dan server sendiri, ini pengingat untuk mulai merencanakan migrasi post-quantum.

Sumber: [Post Quantum WireGuard, WireGuard v2](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html)

## 7. Subminute CI: median CI di bawah semenit untuk monorepo jutaan baris

Tim Moab memigrasikan seluruh codebase mereka ke monorepo dan menahan median waktu CI di bawah 1 menit (58,6 detik) sambil menaikkan jumlah test hingga sekitar 280% dari level awal. Stack mereka — Python, Flask, SQLAlchemy, Postgres, React dengan TypeScript — dekat dengan stack web modern pada umumnya, dan setup awal pytest+xdist yang sama kini timeout setelah 3 jam di GitHub Actions, menunjukkan betapa jauh optimasinya.

Resepnya empat tema: paralelisme (distribusi test berbasis metrik waktu eksekusi dan heuristik Longest Processing Time), caching (volume persisten untuk git mirror, Docker image, dan snapshot database), hardware (runner 16 vCPU yang start dalam 8–12 detik), dan eliminasi (lazy import, melewati job yang tidak terpengaruh perubahan, tool tercepat seperti uv, ruff, dan ty). Yang menarik, mereka sengaja tetap menjalankan semua unit test — kecepatannya datang dari menghilangkan pemborosan, bukan dari mengurangi cakupan.

Sumber: [Subminute CI](https://engineering.moab.com/posts/subminute-ci/)

## 8. InSite-Bench: agen search tahu di mana, tapi tidak melihat yang perlu

InSite-Bench adalah benchmark 802 tugas di 145 website nyata yang mengisolasi satu kemampuan agen search: akuisisi bukti di dalam sebuah situs. Setiap tugas menentukan URL awal dan batas sumber, sehingga kegagalan setelah penemuan sumber bisa didiagnosis terpisah dari kemampuan menemukan sumbernya.

Temuan utamanya: agen sering berhasil mencapai resource yang benar, tetapi gagal menginspeksi view atau momen yang dibutuhkan untuk menjawab pertanyaan. Artinya, seleksi bukti dan cakupan observasi adalah target perbaikan praktis untuk agen search dan browser — bukan sekadar kualitas jawaban akhir. Dataset benchmark-nya tersedia publik, dan kode evaluasinya dijanjikan open-source.

Sumber: [Knowing Where Is Not Enough — arXiv:2612.02456](https://arxiv.org/abs/2612.02456)

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
