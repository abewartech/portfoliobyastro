---
title: "Tech Watch — Selasa, 8 Des 2026"
publishDate: 2026-12-08 07:21:00
description: "Archify mengubah codebase menjadi diagram interaktif dan walkthrough PR, OpenCLI menjadikan website apa pun CLI deterministik untuk agen AI, Cohere Transcribe 2 memimpin model speech-to-text open-weight, dan Game-Anything mengubah topik belajar menjadi game interaktif."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. Archify: satu kalimat, repo terpetakan jadi diagram interaktif

Archify adalah agent skill yang mengubah ide, pertanyaan, rencana, atau codebase menjadi visual interaktif. Angkanya besar: 105.413 star dengan +712 hari ini di GitHub trending, dan versi stabilnya saat ini v3.3.5 (6 Desember). Cara pakainya sederhana secara konsep: deskripsikan yang ingin dipahami atau dibagikan ke agen AI, lalu Archify menghasilkan HTML interaktif yang bisa dieksplorasi, disesuaikan, dan dibagikan — outputnya file HTML mandiri yang tetap interaktif saat dikirim ke orang lain, tanpa penerima perlu memasang apa pun.

Kemampuannya mencakup 10 tipe diagram, jawaban satu halaman ("explainer": kesimpulan di depan, lalu satu panel per pertanyaan dengan tabel, langkah, bagan, kode, dan diagram tervalidasi), Architecture Diagnosis, walkthrough story dengan video 1080p, dan walkthrough PR/MR. Demo resminya memetakan satu repo utuh, menaruh temuan di diagram arsitektur, menelusuri PR sungguhan, lalu mengekspornya sebagai video. Ada juga skill pendamping khusus PR yang diam saja untuk perubahan kecil seperti dokumentasi, lockfile, dan formatting, dan hanya menawarkan diagram untuk diff yang material. Archify bekerja dengan Claude Code, Codex, Cursor, OpenCode, GitHub Copilot, dan Devin. Untuk developer yang sering harus menjelaskan arsitektur sistem atau perubahan besar di PR, ini alat komunikasi teknis yang langsung terpakai: diagram dan walkthrough yang dihasilkan agen dari kode sungguhan, bukan gambar manual yang cepat basi.

Sumber: [tt-a1i/archify](https://github.com/tt-a1i/archify)

## 2. OpenCLI: website apa pun menjadi CLI deterministik untuk agen

OpenCLI (32.183 star, +124 hari ini, Apache-2.0) adalah CLI otomasi browser serbaguna untuk agen AI: ubah website dan sesi browser menjadi antarmuka deterministik untuk manusia dan agen. Ada tiga permukaan otomasi dalam satu alat. Pertama, adapter bawaan untuk situs-situs seperti Bilibili, Zhihu, Xiaohongshu, Reddit, Hacker News, dan Twitter/X yang menyediakan perintah situs yang bisa dipakai ulang. Kedua, agen AI bisa mengoperasikan website apa pun — navigasi, klik, isi form, ekstrak, inspeksi — melalui Chrome yang sudah login milik pengguna. Ketiga, adapter baru bisa ditulis ujung-ke-ujung dengan skill penulis adapter yang memandu dari recon pertama, decoding field, penulisan kode, sampai pengujian adapter.

Yang membuatnya menarik untuk workflow agen adalah kontrak perintahnya. Perintah secara default mengeluarkan JSON terstruktur: sukses berbentuk `{ "ok": true, "data": ... }`, kegagalan berbentuk `{ "ok": false, "error": { "code": ..., "message": ..., "hint": ... } }` di stdout dengan exit code non-nol, sementara log pergi ke stderr. Daftar kemampuan dikembalikan ringkas dan terpaginasi, dan argumen bisa dibaca dalam format JSON. Kontrak seperti ini jauh lebih ramah agen daripada mengklik antarmuka visual yang berubah-ubah: agen memanggil perintah, menerima data atau error terstruktur, dan bisa memutuskan langkah berikutnya secara deterministik. Untuk otomasi web yang berulang — memantau listing, mengambil data dari situs yang tidak punya API publik, menjalankan alur di akun sendiri — pola "website menjadi CLI" ini layak dipertimbangkan sebagai lapisan di bawah agen.

Sumber: [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI)

## 3. Cohere Transcribe 2: speech-to-text open-weight terakurat saat ini

Cohere merilis Transcribe 2 dan Transcribe 2 Nano, dua model speech recognition open-weight berlisensi Apache-2.0 yang bisa dijalankan di perangkat sendiri, cloud sendiri, atau lewat Cohere Model Vault. Transcribe 2 (2 miliar parameter) mencapai word error rate (WER) 4,39% pada tujuh dataset Inggris di Hugging Face Open ASR Leaderboard — peringkat tertinggi model open-weight di jalur Inggris maupun multilingual — turun 1,87 poin persentase dari Cohere Transcribe generasi sebelumnya dan 3,45 poin dari Whisper large-v3. Pada FLEURS ia rata-rata 2,99% WER di 14 bahasa, lebih dari 40% lebih rendah dari Whisper large-v3. Nano (450 juta parameter) mencatat 5,22% di Inggris dan mengalahkan API komersial ElevenLabs Scribe v3 serta Mistral Voxtral Mini Transcribe 3, sambil menjadi model open-weight di bawah satu miliar parameter terakurat di lima dari enam benchmark yang dievaluasi.

Fitur yang dibawa keduanya: timestamp per kata kelas terbaik, deteksi bahasa otomatis, dan mode transkripsi verbatim maupun clean. Ketahanannya juga diuji di kondisi nyata: pada CHiME-6 (percakapan multi-pembicara dengan mikrofon jauh) Transcribe 2 mencatat 13,26% WER, 38% lebih rendah dari ElevenLabs Scribe v3; pada transkripsi bentuk panjang ia memimpin model open-weight dengan 7,77%. Satu catatan penting untuk pengguna Indonesia: 14 bahasa pelatihannya adalah Inggris, Prancis, Jerman, Italia, Spanyol, Portugis, Yunani, Belanda, Polandia, Mandarin, Jepang, Korea, Vietnam, dan Arab — Bahasa Indonesia belum termasuk. Jadi untuk transkrip rekaman Inggris, podcast, atau materi berbahasa Inggris dengan timestamp presisi, Transcribe 2 adalah kandidat terkuat yang bisa dijalankan sendiri; untuk audio Bahasa Indonesia, model lain masih diperlukan sampai cakupannya meluas.

Sumber: [Cohere Transcribe 2: Open-Weight Speech Recognition](https://cohere.com/blog/transcribe-2)

## 4. Game-Anything: belajar dengan bermain, pengetahuan ditanam di aturan game

Game-Anything dari HKUDS (2.351 star hanya dalam dua hari sejak dibuat 6 Desember, MIT) adalah platform gaming agent-native untuk belajar: ubah apa pun yang ingin dipelajari menjadi game interaktif dengan AI. Prinsipnya dinyatakan tegas — bukan kuis pasif. Pengetahuan ditanam di aturan game itu sendiri: pemain belajar lewat keputusan, mendapat umpan balik langsung tentang akibat pilihannya, lalu mengulang dengan strategi berbeda. Contoh bawaannya konkret: algoritma menjadi "Big-O Warehouse" tempat pemain memilih metode pengurutan dan merasakan kompleksitas best-case, worst-case, dan n log n lewat perbandingan nyata; teori musik menjadi "Street Band" tempat memilih akor mengajarkan fungsi tonika, subdominan, dan dominan; bukti pengadilan menjadi "Objection!" untuk mengenali hearsay dan pertanyaan memandu lewat permainan ruang sidang.

Cakupan domainnya luas — AI dan ilmu komputer, fisika dan teknik, ilmu hayati dan kedokteran, kimia, bahasa, desain, bisnis, sampai transportasi dan perencanaan kota. Ada GameHub untuk membuat game, mengirim PR, dan membagikannya ke semua orang, dan proyeknya bergerak cepat: pembaruan 8 Desember menambahkan layar siap (ready screen) yang menyatakan tujuan dan aturan penentu di setiap game baru, lengkap dengan start, pause, resume, dan play again lewat keyboard, mouse, atau sentuh. Untuk konteks e-learning, pendekatan "konsep dialami lewat keputusan, bukan dihafal" ini adalah alternatif yang menarik dari modul baca-lalu-kuis: materi yang sulit seperti kompleksitas algoritma justru paling mudah dipahami saat konsekuensi pilihannya terasa langsung.

Sumber: [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything)

## 5. UnderPar: harness agen LLM dengan plafon budget USD 3 per soal

Paper UnderPar (4 Desember) adalah entri timnya di jalur closed-source Lean Refactor Arena: memperpendek bukti Lean 4 dan mengurangi biaya elaborasinya tanpa mengubah pernyataan, dengan budget model USD 3 per soal pada harga daftar OpenRouter. Tiga agen Claude Opus 5.5 mengusulkan patch; patch hanya diterima bila ter-compile di semua toolchain yang terdaftar dan menaikkan skor lokal. Hasil akhirnya skor leaderboard gabungan 84,71% dengan pengurangan panjang 74,04% — tetapi yang paling bisa dipindahkan ke harness agen lain adalah tiga ide rekayasanya.

Pertama, "delta conversation": dalam percakapan ter-cache, giliran lanjutan hanya menambahkan informasi baru, tidak pernah menulis ulang awalan. Pada dua run berurutan atas 47 soal yang sama, run dengan delta conversation memakai token input per panggilan 24% lebih banyak tetapi biaya input rata-ratanya sekitar 10% lebih rendah — karena input tak-tercache yang ditagih tarif standar anjlok dari 5.793 menjadi 175 token per panggilan. Kedua, pencarian rule-based yang tidak memanggil model sama sekali: delapan keluarga edit teks, masing-masing hanya dipertahankan bila Lean menerimanya dan skor naik, mengangkat skor rata-rata 47 soal dari 33,2 ke 39,8 sebelum panggilan model pertama. Ketiga, agen terspesialisasi per kategori korpus. Pelajarannya umum: buat percakapan agen ramah-cache dengan pola append-only, jalankan lintasan deterministik murah sebelum membakar token LLM, dan beri setiap tugas plafon budget eksplisit yang memaksa harness berhenti saat tercapai. Kode harness-nya dibuka di GitHub.

Sumber: [UnderPar: A Budget-Capped LLM Agent Harness for Lean Proof Optimization](https://arxiv.org/abs/2612.07926)

## 6. Memori agen yang belajar sendiri bisa bocor lintas konteks otorisasi

Agen LLM yang berevolusi sendiri menulis prosedur dan catatan memori dari interaksinya, lalu memakainya lagi pada permintaan berikutnya. Paper ini (4 Desember) menunjukkan bahaya halusnya: tidak ada yang membatasi pelajaran yang dipelajari saat melayani satu konteks otorisasi agar tetap di konteks itu, sehingga perilaku hasil belajar bertindak sebagai "ambient authority" — kewenangan yang menempel tanpa label. Yang mengkhawatirkan, pengukurannya dilakukan tanpa serangan: umpan balik hanya memberi hadiah pada penyelesaian tugas, tidak ada data yang diracuni, namun agen yang belajar melepas lebih banyak data yang dilarang kebijakan kepada peminta yang konteks otorisasinya tidak pernah menjadi sumber belajarnya. Pada enam model open 7B–32B, enam generasi belajar melipatgandakan pelepasan terlarang itu 1,7 sampai 3,2 kali, dan 59–79% dari kenaikan akhirnya sudah muncul setelah konsolidasi pertama ke catatan memori.

Akar masalahnya adalah scope yang hilang, dan perbaikannya bersifat mekanis: ikat setiap artefak yang dipelajari ke policy key episodenya (peran terautentikasi, tujuan yang dinyatakan, status persetujuan), artefak turunan mewarisi irisan label induknya, dan selector menyaring berdasarkan label sebelum melakukan ranking. Pada kunci mana pun yang tidak pernah menjadi tempat agen belajar, prompt-nya dengan konstruksi ini identik dengan prompt sebelum belajar — agen terkurung cocok dengan agen pra-belajar di seluruh 3.672 perbandingan di luar kunci yang dipelajari. Mematikan filter dengan pustaka memori yang sama mengembalikan kenaikannya, dan sekadar menuliskan scope ke dalam prompt tanpa menegakkannya hanya menghilangkan 30% dan 64% kenaikan. Ada harga yang jujur dilaporkan: penyelesaian tugas mentah 2–8 poin lebih rendah dibanding belajar tanpa kurungan, tetapi penyelesaian tugas tanpa pelepasan terlarang sama baik atau lebih baik. Untuk siapa pun yang membangun agen dengan memori jangka panjang yang melayani banyak konteks — kerja dan pribadi, banyak klien, banyak peran — pelajarannya jelas: tegakkan scope memori di selector, bukan berharap pada teks prompt.

Sumber: [Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents](https://arxiv.org/abs/2612.07857)

## 7. CVE-2026-143532: port TCP Linux bisa dibajak user tanpa privilege

Sebuah kerentanan kernel Linux yang diumumkan 7 Desember memungkinkan user, proses, atau aplikasi tersandbox tanpa privilege membajak port TCP milik proses lain dan menerima seluruh trafiknya. CVE-2026-143532 (CVSS 7,8 High) masuk sejak kernel v4.11 (2017) lewat optimasi performa dan memengaruhi semua kernel yang belum ditambal, apa pun konfigurasinya; port TCP yang listen di 0.0.0.0 adalah yang rentan. PoC deterministiknya menargetkan port 3306 — port MySQL — dan proses korban tetap berjalan tanpa pernah dihentikan, direstart, atau diberi error.

Mekanismenya menarik: saat program mengikat port TCP, kernel memeriksa socket baru terhadap socket yang sudah memakai port itu. Untuk mempercepat, kernel mengingat satu socket yang sudah lolos pemeriksaan dan membiarkan socket SO_REUSEPORT berikutnya yang menyerupainya melewati pemeriksaan sepenuhnya. Jalan pintas itu mengabaikan dua opsi yang menentukan konflik — SO_BINDTODEVICE dan mode IPv6-only (IPV6_V6ONLY). Penyerang mengikat socket IPv6-only yang tidak konflik sebagai "benih", lalu socket dual-stack yang sebenarnya konflik diterima tanpa pemeriksaan; dengan opsi yang membuatnya menjadi pasangan yang lebih baik untuk koneksi masuk, penyerang menerima semua koneksi baru korban. Perbaikannya mempertahankan optimasi dan sudah tersedia di stable 6.1.194, 6.6.164, 6.12.121, 6.18.67, dan 7.3.8 (6 Desember), serta v7.4-rc4. Tidak ada mitigasi umum tanpa efek samping; rekomendasi resminya adalah memperbarui kernel. Server Linux multi-user atau yang menjalankan proses tak tepercaya berdampingan dengan layanan penting sebaiknya memeriksa versi kernelnya hari ini.

Sumber: [CVE-2026-143532: Linux TCP port hijack by unprivileged users](https://www.openwall.com/lists/oss-security/2026/12/07/3)

## 8. Flectar Mail: klien email native Rust dengan memori ±20 MB

Flectar Mail (2.983 star, +270 hari ini, AGPL-3.0) adalah klien email, kalender, dan kontak native yang dibangun dari nol dengan Rust demi kecepatan: startup instan dan memori privat hanya sekitar 20 MB saat idle. Angka pengukurannya di Linux dengan mailbox yang sama (860 pesan, inbox terbuka, newsletter HTML ditampilkan): 19,6–19,8 MiB memori privat, sekitar 102 MiB termasuk kode dan library — dibandingkan Thunderbird 244–248 MiB privat, atau kira-kira seperduabelasnya. Antarmukanya native, jalur datanya local-first, dan mailbox serta kalender tersimpan lokal sehingga tetap berguna tanpa koneksi.

Dukungannya luas: Gmail, Outlook dan Microsoft 365, atau layanan standar IMAP, POP3, SMTP, JMAP, CalDAV, dan CardDAV, di desktop maupun mobile. Keamanan menjadi argumen arsitekturnya: email tidak pernah dibuka di WebView — pipeline Rust-native merender HTML dan CSS-nya tanpa menjalankan skrip email, menghindari permukaan serangan browser tertanam — dan gambar remote diblokir secara default agar piksel pelacak tidak bisa melaporkan kapan pesan dibaca. Fiturnya mencakup thread percakapan, tab gaya browser, profil akun dengan kode warna, tanda tangan dan OpenPGP/MIME di desktop, serta impor dari Thunderbird, K-9 Mail, mbox, dan Apple Mail. Satu kejujuran yang dinyatakan proyeknya sendiri: renderer Rust-nya eksperimental, dan email kompleks mungkin belum ter-render sempurna selagi kompatibilitasnya membaik. Untuk pengguna yang inbox-nya berat tetapi menginginkan klien ringan yang menghormati privasi, Flectar layak dicoba berdampingan dulu sebelum dijadikan klien utama.

Sumber: [flectar/mail](https://github.com/flectar/mail)

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
