---
title: "Tech Watch — Senin, 7 Des 2026"
publishDate: 2026-12-07 07:21:00
description: "icm-architect meledak dengan struktur folder sebagai arsitektur agen, oMLX menghadirkan server LLM Apple Silicon dengan KV cache persisten di SSD, Unsloth menjadi UI lokal untuk menjalankan dan melatih LLM, dan Gemini API kini bisa mengubah system instruction di tengah percakapan tanpa membatalkan cache."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. icm-architect: struktur folder sebagai arsitektur agen

Lonjakan star terbesar di GitHub trending hari ini (+2.723, total 7.280) adalah icm-architect, sebuah agent skill yang merancang proses, ide, atau masalah apa pun menjadi workspace ICM (Interpretable Context Methodology), atau merestrukturisasi folder/repo/vault yang sudah ada menjadi salah satunya. Skill ini mengikuti format terbuka Agent Skills (`SKILL.md`), sehingga berjalan di agen apa pun yang membacanya — Claude Code, Codex, Gemini CLI, Hermes Agent, Cursor, GitHub Copilot, dan lainnya — dan di model apa pun yang diberi foldernya. Lisensinya MIT.

Gagasan intinya: ICM mengganti kode orkestrasi dengan struktur. Folder bernomor membawa urutan, hierarki membawa scoping konteks, dan file markdown biasa membawa state. Satu agen yang membaca file yang tepat pada momen yang tepat mengerjakan pekerjaan framework multi-agen, dan manusia bisa membuka folder mana pun untuk melihat keadaan sistem. Setiap ICM dibangun dari tiga primitif — sequence (langkah bernomor yang outputnya menjadi input langkah berikutnya), shelf (folder berisi file berbentuk sama), dan catalog (file kecil yang menunjuk ke bawah) — yang dirangkai menjadi bentuk-bentuk seperti Pipeline, Record library, Knowledge bundle, Context map, dan System map. Setiap langkah berakhir pada sebuah check (manusia, skrip, atau model kecil) agar kesalahan tertangkap sebelum diperkuat langkah berikutnya, dan setiap hasil divalidasi dengan "walk test": agen tanpa memori harus bisa berorientasi, bertindak, dan melaporkan status hanya dari file-file itu. Workspace hasilnya adalah folder dan markdown polos dengan `AGENTS.md` sebagai file entri — tidak bergantung pada satu vendor. Untuk siapa pun yang membangun workflow agen yang harus bisa diaudit manusia, ini pola yang layak dicoba berdampingan dengan skill dan profil yang sudah ada.

Sumber: [RinDig/icm-architect](https://github.com/RinDig/icm-architect)

## 2. oMLX: server LLM lokal yang dioptimalkan untuk Mac

oMLX adalah LLM inference server untuk Apple Silicon (24.753 star, +306 hari ini, Apache-2.0) dengan dua fitur yang jarang datang bersamaan: continuous batching dan KV caching bertingkat — tier panas di memori dan tier dingin di SSD — yang dikelola langsung dari menu bar macOS. KV cache-nya persisten: walau konteks berubah di tengah percakapan, seluruh konteks lama tetap ter-cache dan bisa dipakai ulang antar-request. Menurut pembuatnya, justru persistensi inilah yang membuat LLM lokal praktis untuk pekerjaan coding sungguhan dengan tool seperti Claude Code, karena agen tidak perlu memproses ulang konteks panjang setiap giliran.

Motivasi proyek ini dinyatakan blak-blakan di README-nya: setiap LLM server yang dicoba memaksa memilih antara kemudahan dan kontrol, padahal yang diinginkan adalah mem-pin model harian di memori, menukar model berat secara otomatis saat dibutuhkan, menetapkan batas konteks, dan mengelola semuanya dari menu bar. oMLX menjawabnya dengan aplikasi macOS (.dmg dari Releases), dashboard admin, dan dukungan API bergaya OpenAI. Untuk pengguna Mac Apple Silicon yang menjalankan agen atau coding assistant lokal, ini kandidat server yang serius: continuous batching menaikkan throughput saat banyak request berjalan, sementara cache SSD bertingkat menekan latensi dan konsumsi memori pada sesi panjang.

Sumber: [jundot/omlx](https://github.com/jundot/omlx)

## 3. Unsloth: UI lokal untuk menjalankan dan melatih LLM

Unsloth (81.656 star, +476 hari ini, Apache-2.0) kini memposisikan diri sebagai UI lokal untuk menjalankan dan melatih LLM serta model difusi. Dukungannya luas: format GGUF dan MLX, serta model-model terbaru seperti Qwen4, DeepSeek-V4.1, MiniMax-H3, Gemma 4, dan FLUX. Topik repo-nya mencakup fine-tuning, reinforcement learning, text-to-speech, image generation, dan self-hosted — gambaran satu pintu masuk lokal untuk eksperimen model open-source tanpa bergantung pada cloud.

Bagi developer yang ingin mencoba model open-weight terbaru atau melakukan fine-tuning ringan di mesin sendiri, kombinasi "UI lokal + MLX untuk Apple Silicon + GGUF untuk ekosistem llama.cpp" membuat Unsloth layak masuk daftar uji berdampingan dengan server inference seperti oMLX di atas: satu untuk menjalankan dan melatih, satu untuk menyajikan dengan cache persisten. Repo-nya juga sangat aktif — push terakhir hari ini — jadi dukungan model baru biasanya tiba cepat setelah rilis.

Sumber: [unslothai/unsloth](https://github.com/unslothai/unsloth)

## 4. Gemini API: system instruction bisa diubah di tengah percakapan

Google mengumumkan preview mid-conversation system instructions di Gemini API melalui Interactions API: developer kini bisa memperbarui system instruction atau daftar tool di tengah percakapan sambil menjaga prompt cache tetap utuh. Ini menyelesaikan dilema lama agen berumur panjang. Selama ini ada dua jalan pintas yang sama-sama buruk: menyelipkan instruksi baru sebagai pesan user (bobotnya tidak setara system instruction dan bisa ditiru user), atau menulis ulang system instruction/tool (cache batal, model memproses ulang seluruh riwayat, biaya dan latensi naik).

Mekanismenya: kirim `previous_interaction_id` dari giliran sebelumnya dan sisipkan langkah `system_input` tepat sebelum `user_input`, sementara `system_instruction` tingkat atas dibiarkan tidak berubah agar prefix prompt tetap valid di cache. Setiap `system_input` menempel ke riwayat sebagai langkahnya sendiri dan tetap aktif sampai akhir sesi berdampingan dengan instruksi utama; aturan dari topik berbeda berlaku bersama, dan bila instruksi baru bertentangan dengan yang lama, model mengutamakan yang paling baru. Contoh di pengumumannya persis skenario operasional: asisten troubleshooting infrastruktur yang di tengah sesi menerima aturan "deployment freeze aktif — hanya rekomendasi diagnostik read-only". Untuk agen yang berjalan puluhan hingga ratusan giliran dengan aturan dan izin yang berubah di tengah jalan, ini fitur yang langsung menghemat biaya sekaligus menutup celah peniruan instruksi oleh user.

Sumber: [Introducing mid-conversation instructions in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)

## 5. tui dari Vercel Labs: aplikasi terminal TypeScript yang ter-compile ke native

Vercel Labs merilis tui (5 Desember, 511 star, Apache-2.0), library TypeScript untuk aplikasi terminal. Model pemrogramannya deklaratif: `runApp` menjalankan aplikasi dari fungsi `view` yang menggambar seluruh layar dari state, sementara tui menangani keyboard, paste, mouse, lebar Unicode, dan diffing layar. File yang sama berjalan di Node.js 24 atau lebih baru dan ter-compile menjadi satu executable native dengan scriptc (membutuhkan clang dan linker untuk build native). Contoh bawaannya bisa dicoba tanpa proyek: `npx tui` membuka pemilih contoh, `npx tui hello` menjalankan satu contoh langsung.

Statusnya dinyatakan terus terang: ini eksperimen Vercel Labs, masih eksperimental, dan API-nya akan berubah sebelum 1.0. Meski begitu, arahnya menarik untuk developer TypeScript: model "view sebagai fungsi state" yang sudah akrab dari React dibawa ke terminal, dengan jalur distribusi biner tunggal yang biasanya jadi keunggulan Go/Rust. Untuk tool CLI internal, dashboard terminal, atau antarmuka agen berbasis teks, tui layak dipantau — dan dicoba pada proyek sampingan sebelum API-nya stabil.

Sumber: [vercel-labs/tui](https://github.com/vercel-labs/tui)

## 6. "LLM UI smells": katalog slop UI buatan AI dan cara menghindarinya

Panduan ini mengumpulkan 655 poin di Hacker News hari ini. Premisnya meminjam sinema: hal terburuk dalam film adalah gerakan kamera tanpa motivasi, dan penyakit yang sama menginfeksi software buatan AI — LLM terus menyuntikkan padanan digitalnya: parallax untuk sake parallax, orb ungu berpendar, glassmorphism, dan eyebrow metadata yang gratuit. Filosofi intinya disebut "the motivated move": dalam UI, flourish visual dan layout hanya ada untuk mengorientasikan user, mengomunikasikan state, dan mengurangi gesekan kognitif. Uji praktisnya satu kalimat: "Apakah flourish ini mengomunikasikan perubahan state atau memandu perhatian ke aksi prioritas?" Kalau tidak, itu tidak termotivasi — potong.

Panduan ini juga membedah kenapa LLM memancarkan slop: konvergensi distribusional (token paling probable adalah rata-rata statistik halaman Tailwind/Dribbble 2019–2024: gradien ungu, kartu membulat, font Inter, grid fitur tiga kolom), jebakan flamboyance RLHF (penilai manusia yang terburu-buru memberi hadiah pada output yang terlihat flashy), dan kebocoran konteks (instruksi prompt merembes menjadi copy yang menghadap user, mis. header "100% Client-Side WebAssembly Processing"). Taksonominya mulai dari Smell 1 — eyebrow monospace kapital kecil di atas setiap header (`// 02 — CONFIGURATION MODULE`) — beserta perbaikan konkretnya. Untuk siapa pun yang membangun UI dengan agen, ini daftar periksa yang tajam, dan pasangan alami untuk koleksi DESIGN.md yang dibahas kemarin: satu memberi tahu agen bagaimana tampilan yang dituju, yang ini memberi tahu apa yang harus dihindari.

Sumber: [LLM UI Smells & How to Avoid Them](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb)

## 7. Mirage: VLM, OCR, deteksi, dan segmentasi dalam 22 MB

Cactus Compute merilis Mirage, model visi kecil untuk ponsel, wearable, robot, dan perangkat konsumen lain: 51,3 juta parameter yang muat dalam sekitar 22 MB dengan kuantisasi 2-bit mereka. Dalam satu pass, Mirage mendeskripsikan adegan, mendeteksi objek beserta kotaknya, membaca teks, menghasilkan mask segmentasi, mengidentifikasi relasi spasial, dan mengambil keputusan — 74 ms end-to-end di NPU Samsung Galaxy S26 atau 107 ms di CPU-nya. Ia berjalan dalam biner yang sama dengan model Needle dan Whistle mereka, dan demonya berjalan lokal di browser.

Keluaran Mirage berbentuk record terstruktur yang bisa langsung dipakai aplikasi: deskripsi adegan, objek dengan nama dari model bahasa (tidak terbatas daftar kelas detektor tetap) beserta atribut seperti warna dan material, mask per objek, teks dengan kotak dan skor deteksi per wilayah (pembaca teksnya mendukung aksara Latin, 306 karakter termasuk Latin Extended-A), relasi dan peristiwa antarobjek, serta keputusan dan isian formulir dari label yang disediakan pemanggil. Untuk otomasi yang bergantung pada pembacaan layar, kombinasi "satu model kecil di perangkat yang sekaligus membaca teks, menemukan elemen, dan memutuskan" adalah arah yang menarik dibandingkan pipeline OCR terpisah — dengan catatan cakupan bahasanya masih terbatas pada tujuh bahasa Eropa untuk deskripsi dan aksara Latin untuk OCR.

Sumber: [Mirage: VLM + OCR + Detection + Segment + Decide in 22 MB](https://cactuscompute.com/blog/mirage)

## 8. HeadStart: speculative decoding tanpa antre antara drafting dan verifikasi

Speculative decoding mempercepat LLM dengan cara drafter kecil mengusulkan blok token yang kemudian diverifikasi model target. Drafter paralel seperti DFlash dan DSpark menghasilkan blok dengan efisien, tetapi prosesnya masih serial: blok berikutnya tidak bisa di-draft sebelum blok saat ini terverifikasi. Paper HeadStart (Maheshwari, Liu, dan Lin, 3 Desember) menyerang serialisasi itu dengan menumpangtindihkan kedua operasi. Sebuah probe ringan memanfaatkan representasi antara dari verifier untuk memeringkat hasil verifikasi yang mungkin — memprediksi bersama posisi penolakan pertama dan token koreksinya — lalu drafter yang dibekukan menyiapkan kelanjutan untuk tiap hasil yang terkondisi dalam satu pass terpaket, dan kelanjutan yang cocok dengan vonis akhir verifier dipakai ulang.

Karena setiap usulan yang dipakai ulang tetap melewati verifikasi target standar, HeadStart mempertahankan output decoding sekuensial pada pengaturan greedy yang dievaluasi — speedup tanpa mengubah hasil. Pada tujuh suite benchmark dengan eksekusi satu perangkat di satu H200, HeadStart menaikkan speedup ternormalisasi-AR di atas drafting sekuensial hingga 54 poin persentase dengan DFlash dan 44 poin dengan DSpark. Untuk siapa pun yang menyajikan LLM — atau memakai API yang melakukannya — teknik yang memangkas latensi generasi tanpa mengorbankan kesetaraan output seperti ini adalah jenis kemajuan yang langsung terasa di biaya dan pengalaman pengguna.

Sumber: [HeadStart: Verifier-Guided Parallel Drafting for Speculative Decoding](https://arxiv.org/abs/2612.06227)

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
