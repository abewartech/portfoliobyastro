---
title: "Tech Watch — Sabtu, 12 Des 2026"
publishDate: 2026-12-12 07:21:00
description: "GPT-6.3 Astra flagship baru OpenAI, katalog 89 API AI gratis terverifikasi, MiniMax Code harness coding agent open-source, dan Weave Router untuk routing model agen yang hemat biaya."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. GPT-6.3 Astra: flagship baru OpenAI

OpenAI memperkenalkan GPT-6.3 Astra sebagai model flagship terbarunya untuk pekerjaan tersulit, dengan klaim lebih pintar, lebih cepat, dan lebih baik sebagai kolaborator. Di Terminal-Bench 4.1 (agentic coding), Astra mencetak 67,3% dengan biaya $4,40 per tugas — di atas Gemini 4 Neon (61,2%, $5,82) dan Claude Fable 5.2 (65,8%, $49,98), alias sekitar sepersepuluh biaya Fable per tugas. Di Vals Code Migration, benchmark yang mengukur kemampuan menulis ulang program ke bahasa lain tanpa mengubah perilakunya, Astra mencapai 89,6%, tertinggi di tabelnya. Untuk pekerjaan frontend, reviewer memilih situs hasil Astra atas pendahulunya di hampir empat dari lima perbandingan atas 855 prompt website.

Dua kemampuan baru menonjol. Pertama, Astra untuk pertama kalinya bisa mempersepsi gerakan dan suara secara langsung: audio diproses sebagai token, dan frame video dikodekan bersama sehingga analisis video lebih cepat dan murah, dengan opsi meninjau ulang beberapa detik video pada frame rate lebih tinggi. Kedua, persistent mode di Codex dan Responses API memberi Astra waktu jauh lebih lama untuk satu request — bisa berjam-jam, kadang lebih dari sehari — mempertanyakan asumsinya sendiri dan belajar dari tiap percobaan; pada evaluasi internal tersulit, mode ini menaikkan skor matematika riset dari 67,3% ke 78,5% dan KernelGen 1P dari 60,8% ke 76,5% dengan jatah hingga 24 jam per soal. Harga API tidak berubah dari GPT-6.2 Astra: $8 input, $0,40 cached input, dan $40 output per juta token, tersedia sebagai `gpt-6.3-astra`, dengan kecepatan serving naik 25%.

Sumber: [OpenAI — Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/)

## 2. awesome-free-ai-apis: katalog API AI gratis terverifikasi

Repo baru RitOnchain/awesome-free-ai-apis mengumpulkan 1.929 star dalam dua hari dengan janji sederhana: daftar API AI yang bisa dipakai gratis, terverifikasi manual. Isinya 89 provider — 32 free tier permanen, 29 dengan kredit yang terisi ulang, 28 trial sekali pakai — dan 82 di antaranya tidak membutuhkan kartu kredit. Di sisi model, ada 458 rute model gratis (263 model berbeda) mencakup chat, reasoning, coding, vision, embedding, speech, gambar, dan video, dengan 10 provider yang berbicara API Anthropic sehingga bisa langsung dipasang ke Claude Code.

Nilai praktisnya ada pada detail operasional: tiap provider punya halaman berisi apa yang gratis, limit riilnya, gesekan sign-up, base URL, semua model ID, serta snippet curl, Python, dan Claude Code. Repo ini juga dirancang failover-ready — model yang sama tersedia gratis di hingga 15 host, plus router yang bisa dijalankan untuk rotasi saat kena HTTP 429 — dan mencatat 259 perubahan beserta "kuburan" 26 free tier yang sudah berakhir, jadi daftarnya tidak berpura-pura abadi. Untuk siapa pun yang menjalankan combo free-tier, ini peta yang menghemat jam riset provider satu per satu; tetap verifikasi limit dan kebijakan privasi tiap provider sebelum mengirim data sensitif.

Sumber: [RitOnchain/awesome-free-ai-apis di GitHub](https://github.com/RitOnchain/awesome-free-ai-apis)

## 3. MiniMax Code (mcode): harness coding agent open-source

MiniMax Code adalah harness coding agent open-source berlisensi MIT (3.327 star) yang menggabungkan agen terminal interaktif dengan runtime agentic in-process. Permukaannya banyak: TUI terminal (`mcode`), headless CLI untuk CI (`mcode exec` dan `exec review` untuk review diff), SDK TypeScript dan Python, serta server Agent Client Protocol (ACP) untuk editor seperti Zed dan JetBrains. Ia bisa dipakai dengan akun MiniMax/Token Plan atau bring-your-own-key lintas protokol OpenAI, Anthropic, dan Google Gemini, termasuk endpoint self-hosted, dengan rotasi multi-key.

Secara teknis, laporan teknisnya (arXiv:2612.13801) memformulasikan efisiensi harness dalam tiga lapis: efisiensi token (menghilangkan baca-ulang konteks kuadratik), efisiensi atensi (mengurangi beban supervisi multi-jendela lewat koordinator asimetris), dan efisiensi leverage (mengemas workflow terbukti jadi skill/plugin yang bisa dipakai ulang). Di 230 tugas, menjalankan checkpoint M4 yang sama di delapan harness menunjukkan skor papan atas berkumpul rapat tetapi biaya token per tugas bervariasi hampir tiga kali lipat; MiniMax Code mengklaim kualitas setara Claude Code dengan token 57% lebih sedikit. Fitur pendukungnya termasuk PTC — orkestrasi tool programatik via QuickJS WebAssembly yang mem-batch panggilan read/grep/glob — subagent untuk eksplorasi dan verifikasi, pertanyaan sampingan `/btw` tanpa mengganggu turn yang berjalan, serta koordinator Bunny (preview) dengan ledger SQLite untuk banyak alur kerja paralel.

Sumber: [MiniMax-AI/minimax-code di GitHub](https://github.com/MiniMax-AI/minimax-code)

## 4. Weave Router: router model self-hostable untuk agen

Weave Router adalah proxy yang memilih model untuk tiap request API, dengan klaim routing di bawah 50ms dan penghematan biaya 40–70% cukup dengan mengganti endpoint. Ia kompatibel dengan API Anthropic, OpenAI, dan Gemini sehingga bisa dipakai dari coding tool (Claude Code, Codex, Copilot, opencode, pi, Cursor) maupun aplikasi sendiri, mendukung streaming, tool call, dan vision. Kebijakan pemilihannya memakai classifier HMM; endpoint `POST /v1/route` memungkinkan memeriksa keputusan routing tanpa benar-benar mengirim request ke model.

Yang membuatnya menarik untuk self-hosting: seluruh stack bisa dijalankan sendiri dengan Docker dan Go, memakai provider key sendiri (misalnya OpenRouter), dengan Postgres menyimpan instalasi, router key, key BYOK terenkripsi, dan usage, plus dashboard di `/ui/` dan tracing OpenTelemetry ke collector sendiri. Versi self-hosted HMM-nya diakui sebagai versi beku yang lebih sederhana dibanding layanan managed-nya — tanpa training dan online learning — jadi perlakukan klaim hematnya sebagai hipotesis yang perlu diukur di beban kerja sendiri, persis seperti pelajaran pengukuran biaya agen minggu ini. Lisensinya Apache-2.0.

Sumber: [weave-os/router di GitHub](https://github.com/weave-os/router)

## 5. Crush v1.0.0: coding agent terminal Charm naik kelas

Crush, coding agent berbasis terminal dari Charm yang bekerja dengan hampir semua model dalam satu binary statis kecil, mencapai v1.0.0. Fitur utamanya adalah terminal interaktif sungguhan: agen bisa menjalankan program yang butuh keyboard — `git commit` dengan editor sendiri, REPL Python, `gh auth login`, TUI layar penuh — di panel yang menempel di atas editor. Keyboard bisa diserahkan ke pengguna untuk bagian yang memang harus dilakukan manusia (pesan commit, password, prompt 2FA) dan diambil kembali dengan `ctrl+t`, sementara agen melihat seluruh outputnya.

Rilis ini juga membawa compaction sesi yang lebih cerdas: bagian percakapan terbaru dipertahankan kata-per-kata dan hanya bagian sebelumnya yang diringkas, output tool lama dipangkas saat konteks penuh, dan tiap compaction tampil sebagai kartu ringkasan dengan transkrip penuh tersimpan di berkas di sebelahnya — ambang dan perilakunya bisa diatur dari `crushrc`. Selain itu, coreutils Turtle buatan Charm kini jadi default di semua platform sehingga perintah seperti `cp`, `mv`, `grep`, dan `sed` berperilaku sama di mana pun, plan di Plan mode tersimpan otomatis sebagai Markdown di `.crush/plans/`, dan Crush kini punya situs dokumentasi sendiri di crush.charm.land.

Sumber: [Crush v1.0.0 di GitHub](https://github.com/charmbracelet/crush/releases/tag/v1.0.0)

## 6. tear: testing deterministik anti race-condition

tear adalah toolkit baru berlisensi MIT (1.506 star, dibuat 10 Desember) untuk menemukan bug konkurensi, state, dan protokol di perangkat lunak nyata, menggabungkan tes deterministik yang menggerakkan aplikasi asli dengan property-based testing multi-bahasa. Polanya: kamu mendeskripsikan aksi yang bisa dilakukan pengguna atau klien, lalu tear menjalankannya dalam ribuan urutan terhadap kode asli dan memeriksa invariant setelah tiap langkah — tanpa mock, kecuali untuk layanan luar seperti LLM atau API pembayaran yang digantikan tear. Karena tear bisa menjalankan aksi secara bersamaan dan memilih urutan task async, race check-then-act, lost update, dan double claim muncul di tes, bukan di produksi.

Sistem utuh juga bisa diuji secara deterministik: klien dan server, browser dan backend-nya, atau Workers dan Durable Objects berjalan bersama dengan tear sebagai network, clock, dan scheduler-nya, dan tear bahkan bisa memilih urutan statement terhadap server MySQL asli. Property test tersedia di TypeScript, Rust, dan Swift dalam test runner yang sudah dipakai (Bun, Vitest, Jest, `node:test`, `cargo test`, Swift Testing, XCTest). Saat tes gagal, tear melakukan shrinking ke input atau urutan langkah terkecil yang masih gagal, dan tiap kegagalan membawa replay token yang mereproduksi kegagalan yang sama persis di mesin mana pun, lengkap dengan viewer untuk melangkah melalui rekaman run. Untuk API dengan klaim saldo, voucher, atau top-up, kelas bug yang diburu tear adalah kelas bug yang paling mahal bila lolos.

Sumber: [anomalyco/tear di GitHub](https://github.com/anomalyco/tear)

## 7. Bagaimana agen AI me-refactor, dan bagaimana kita menilainya

Paper cs.SE ini meneliti praktik refactoring pada pull request (PR) manusia dan agen AI, dari empat sisi: apa yang didokumentasikan, kenapa (intent), bagaimana (operasi refactoring), dan dampaknya terhadap usaha review. Metodenya text mining atas 11.345 PR terkait refactoring dari dataset AIDev, mencakup PR manusia dan lima agen yang banyak dipakai: OpenAI Codex, Devin, GitHub Copilot, Cursor, dan Claude Code. Latar belakangnya sederhana: alat refactoring berbantuan AI makin terintegrasi ke workflow pengembangan, tetapi pemahaman tentang bagaimana developer mengartikulasikan kebutuhan refactoring-nya saat berinteraksi dengan agen di PR GitHub — dan bagaimana agen memproses serta merespons PR refactoring tersebut — masih terbatas.

Untuk tim yang mulai menerima PR dari agen, kerangka empat sisi ini berguna sebagai lensa review: PR refactoring yang baik seharusnya menyatakan intent dan dampaknya dengan jelas, bukan hanya mengubah struktur kode. Studi berskala ribuan PR seperti ini memberi basis empiris untuk membedakan refactoring agen yang membantu dari yang sekadar menambah beban review, sebelum kebiasaan merge-nya terbentuk.

Sumber: [arXiv 2612.17282 — How AI Agents Refactor, and How We Perceive It](https://arxiv.org/abs/2612.17282)

## 8. Typed Plans, Lightweight Judges: verifikasi murah untuk tool-calling agent

Tool-calling agent membiarkan model bahasa bertindak lewat API eksternal, tetapi pendekatan verifikasi yang umum punya dua masalah: reviewer model besar yang memeriksa tiap panggilan itu mahal karena jalan di setiap call, dan tidak deterministik karena reviewer LLM bisa berhalusinasi — menyetujui rencana yang salah atau merusak yang benar. Paper ini mengusulkan arsitektur berbasis JEV: planner Qwen3-4B menulis representasi intermediate (IR) bertipe dengan referensi data eksplisit, return type, dan tag safe/danger; JEV, verifier decision-only yang mengembalikan probabilitas label dan diterapkan dengan threshold tetap, menyaring rencana sebelum eksekusi dan tiap langkah sesudahnya; editor dan judge 27B hanya jalan saat JEV menandai masalah.

Hasilnya di BFCL Non-Live: planner 4B ini menyamai sistem reviewer Reinforced Agent (GPT-4o dengan reviewer o3-mini) — relevansi 91,2 vs 91,8, di atas 90,9 GPT-4o sendirian — sambil memakai 9,5 kali lebih sedikit panggilan reviewer, harm 19 kali lebih rendah (0,6% vs 11,7%), dan rasio help:harm 2,9 kali lebih tinggi (9,1:1 vs 3,1:1). Tuning LoRA menaikkan relevansi ke 94,9, dan IR bertipe lebih jarang dirusak reviewer dibanding rencana berbentuk graf. Polanya relevan untuk pipeline agen mana pun yang memanggil tool berisiko: buat rencananya bertipe dan bisa diperiksa, saring dengan verifier murah yang deterministik, dan panggil model besar hanya saat perlu.

Sumber: [arXiv 2612.17231 — Typed Plans, Lightweight Judges](https://arxiv.org/abs/2612.17231)

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
