---
title: "Tech Watch — Minggu, 6 Des 2026"
publishDate: 2026-12-06 07:21:00
description: "Anthropic dan OpenAI mengakui kelemahan kriptografi dan memajukan migrasi PQC ke 2027, OpenSSH mengganti default ssh-keygen ke ECDSA P-384, koleksi DESIGN.md meledak untuk coding agent, dan OpenAI merilis mcpfs yang mengubah server MCP menjadi filesystem."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. Anthropic & OpenAI akui kelemahan kriptografi internet

Kemarin Tech Watch membahas teori bahwa serangan terhadap kurva eliptik 256-bit mungkin sudah lama diketahui dan kini bisa direproduksi LLM. Hari ini ceritanya naik kelas dari teori menjadi pengakuan resmi: Anthropic dan OpenAI menerbitkan pernyataan bersama bahwa dalam beberapa bulan terakhir, saat menguji model yang belum dirilis, peneliti di kedua lab secara terpisah menemukan kelemahan pada sebagian kriptografi yang melindungi internet. Kelemahannya ada di matematika yang mendasarinya dan "sudah selalu ada" — bukan bug implementasi. Kedua lab menegaskan temuan ini tidak memengaruhi standar post-quantum NIST dan bukan ancaman langsung bagi publik.

Temuan itu dilaporkan ke pemerintah AS, yang merujuknya dalam pengumuman NSA tanggal 2 Desember, dan kedua lab mendukung seruan pemerintah untuk mempercepat migrasi ke kriptografi post-quantum (PQC) — standar baru yang bertumpu pada prinsip matematika berbeda. Anthropic dan OpenAI memajukan migrasi sistem mereka sendiri dari "beberapa tahun lagi" menjadi paruh pertama 2027, dengan sistem kritis selesai lebih awal. Mereka membatasi akses ke temuan, memperketat keamanan model terkuatnya, dan tidak menerbitkan metode maupun linimasa persis penemuannya. Bagi developer, pesannya jelas: inventarisasi di mana kriptografi klasik (termasuk ECC 256-bit dan RSA) masih dipakai di stack-mu, dan mulai rencanakan jalur PQC — hybrid key exchange adalah langkah transisi yang paling masuk akal saat ini.

Sumber: [Joint statement from Anthropic and OpenAI on recent advances in cryptography](https://www.anthropic.com/news/joint-statement-cryptography)

## 2. OpenSSH ganti default ssh-keygen ke ECDSA P-384

Sinyal praktis dari dunia infrastruktur: commit OpenSSH tanggal 3 Desember mengubah `DEFAULT_KEY_TYPE_NAME` dari `"ed25519"` menjadi `"ecdsa"` dan `DEFAULT_BITS_ECDSA` dari 256 menjadi 384. Artinya, `ssh-keygen` tanpa flag `-t` pada rilis mendatang akan menghasilkan kunci ECDSA NIST P-384 — kurva dengan level keamanan 192-bit — bukan lagi Ed25519. Kunci yang sudah ada tidak terpengaruh; yang berubah hanya default untuk kunci baru.

Perubahan ini sejalan dengan pola yang dibahas kemarin: daftar CNSA sejak 2015 menuntut level 192-bit khusus untuk ECC, dan P-384 persis memenuhi level itu, sementara kurva 256-bit (termasuk P-256 dan keluarga Curve25519) berada di level 128-bit. Commit-nya sendiri tidak menuliskan motivasi, jadi jangan membacanya sebagai vonis atas Ed25519 — tapi sebagai operator, ada pekerjaan rumah konkret: periksa skrip provisioning, image builder, dan dokumentasi onboarding yang mengasumsikan kunci default adalah ed25519 (mis. parser yang mengharapkan awalan `ssh-ed25519`, atau allowlist tipe kunci di server). Uji juga kompatibilitas klien lama yang mungkin belum menerima `ecdsa-sha2-nistp384`.

Sumber: [openssh-portable commit 5b63da2](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8)

## 3. awesome-design-md: 134 DESIGN.md untuk coding agent

Repo dengan lonjakan star terbesar di trending hari ini (+1.600) adalah koleksi file `DESIGN.md` hasil analisis design system brand-brand populer — Anthropic, Claude, Linear, Vercel, Supabase, Expo, MongoDB, dan 120-an lainnya, terorganisasi per kategori (AI & LLM Platforms, Developer Tools, Backend & DevOps, Fintech, E-commerce, dan seterusnya). Idenya sederhana: `DESIGN.md` adalah dokumen design system teks biasa yang dibaca agen AI untuk menghasilkan UI yang konsisten. Kalau `AGENTS.md` memberi tahu coding agent *bagaimana membangun* proyek, `DESIGN.md` memberi tahu *bagaimana tampilannya* — token warna, tipografi, pola komponen, dan aturan visual, tanpa ekspor Figma atau skema JSON.

Penggunaannya harfiah satu langkah: salin satu file ke root proyek, lalu minta agen "buatkan halaman yang terlihat seperti ini". Karena markdown adalah format yang paling baik dibaca LLM, tidak ada yang perlu di-parse atau dikonfigurasi. Koleksinya sudah 134 file, 134,8 ribu star, lisensi MIT, dan peringkat #150 global di GitHub. Untuk workflow vibe-coding maupun proyek React/TypeScript sungguhan, ini cara murah menaikkan kualitas visual output agen dari "generik" menjadi "punya bahasa desain" — dan pola yang sama bisa diterapkan terbalik: tulis `DESIGN.md` untuk brand-mu sendiri agar semua agen yang menyentuh repo menghasilkan UI yang seragam.

Sumber: [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)

## 4. mcpfs dari OpenAI: server MCP jadi filesystem

OpenAI merilis mcpfs (1 Desember, Rust, Apache-2.0, 1.631 star): alat yang mengekspos satu atau lebih server MCP sebagai filesystem read-only. Server bisa di-mount lokal dengan FUSE di Linux atau disajikan ke guest Linux lewat vhost-user virtio-fs. Setelah ter-mount, resource dan file skill dibuka dengan tool Unix biasa (`ls`, `cat`), dan setiap tool MCP menjadi perintah shell yang bisa dijalankan dengan opsi bernama atau input JSON — lengkap dengan `--help` yang mencetak nama, deskripsi, dan skema tool. Ada juga perintah `search` untuk mencari di katalog tools/resources/skills secara lokal tanpa request MCP.

Statusnya dinyatakan terus terang: ini demo developer, belum production-ready, dan hanya boleh dipakai dengan server MCP yang tepercaya — mounting langsung memproses katalog server sebelum file apa pun dibuka, dan proses yang bisa menjalankan tool ter-mount bertindak dengan kredensial MCP backend-nya. Meski begitu, arah desainnya menarik untuk ekosistem agen: antarmuka filesystem adalah antarmuka paling universal yang ada — setiap bahasa, shell script, dan agen yang bisa membaca file langsung bisa memakai MCP tanpa SDK khusus. Untuk siapa pun yang membangun tooling agen di atas MCP, mcpfs adalah eksperimen yang layak dibedah, terutama model namespace gabungannya untuk multi-server dan pemetaan skill ke `SKILL.md`.

Sumber: [openai/mcpfs](https://github.com/openai/mcpfs)

## 5. Infisical #1 trending: Agent Vault untuk rahasia agen AI

Infisical menempati posisi pertama GitHub trending hari ini (+499 star, total 32 ribu). Platform open-source ini mengelola secrets, sertifikat, kunci, dan privileged access dalam satu tempat — secret management dengan versioning, rotasi, dan dynamic secrets untuk PostgreSQL/MySQL; secret scanning yang memblokir commit berisi rahasia; certificate management dengan CA internal dan ACME; KMS; serta PAM dengan akses just-in-time ke database dan server SSH. Semuanya bisa di-self-host, dengan SDK Node, PHP, Python, Go, dan lainnya, plus CLI untuk injeksi secret ke development lokal dan CI/CD.

Yang membuatnya relevan sekarang adalah fitur Agent Vault: agen AI mengakses API yang mereka panggil (provider LLM, GitHub, Slack) lewat proxy yang menempelkan kredensial asli di batas jaringan — agen tidak pernah memegang kredensial sungguhan, sehingga agen yang ter-prompt-injection tidak punya rahasia untuk dibocorkan. Grant-nya berbasis sesi berbatas waktu yang di-scope ke access bundle, bisa diterbitkan dari CLI untuk cron job dan CI, dengan log sesi terenkripsi. Untuk stack yang menjalankan agen otonom dengan akses API sungguhan, pola "kredensial tidak pernah masuk konteks agen" ini adalah kontrol keamanan yang jauh lebih kuat daripada sekadar menyembunyikan secret di environment variable.

Sumber: [Infisical/infisical](https://github.com/Infisical/infisical)

## 6. Mistral Vibe: Le Chat berubah jadi agen coding

Mistral menggabungkan asisten chat dan coding agent-nya dalam satu produk bernama Vibe — Le Chat kini menjadi Vibe, dengan seluruh percakapan, pengaturan, dan paket pengguna lama terbawa. Untuk coding, Vibe memposisikan diri untuk codebase besar ("chonky codebases" menurut judul Hacker News-nya): ia menalar lintas service, API, dan modul sebelum mengubah apa pun, mempelajari konvensi tim, men-scaffold fitur multi-file lengkap dengan test, tipe, dan dokumentasi dari satu prompt, serta menjalankan agen async yang menulis, menguji, dan membuka PR saat tim offline. Konektornya mencakup 100+ tool (email, kalender, Slack, GitHub, Jira) dengan kompatibilitas MCP penuh; CLI bisa diluncurkan dari terminal, VS Code, JetBrains, atau Zed via ACP, dan tugas remote bisa di-"teleport" kembali ke CLI.

Harga Pro-nya $14,99/bulan untuk akses penuh termasuk tugas long-running, tim $24,99/pengguna/bulan, dan enterprise bisa deploy on-premises atau private cloud dengan data residency penuh serta fine-tuning lewat Mistral Forge. Di pasar coding agent yang makin ramai, pembeda Mistral adalah opsi deployment Eropa yang privasi-sadar — relevan untuk tim yang tidak bisa mengirim codebase ke cloud AS. Layak diuji berdampingan dengan agen yang sudah dipakai, terutama pada tugas refactor dan migrasi framework.

Sumber: [Mistral Vibe](https://mistral.ai/products/vibe/)

## 7. wacrm: CRM WhatsApp self-hosted siap fork

wacrm adalah template CRM WhatsApp open-source (MIT, 3.267 star) yang dibangun di atas WhatsApp Business API resmi (Meta Cloud API) dengan stack Next.js 16, React 19, TypeScript, Tailwind v4, dan Supabase (Postgres + Auth + Storage + RLS). Isinya lengkap untuk operasional penjualan lewat WhatsApp: shared inbox multi-agen dengan assignment dan catatan per percakapan, kontak dengan tag dan custom field plus impor CSV, pipeline penjualan Kanban yang terhubung ke percakapan, broadcast dengan template yang disetujui Meta dan pelacakan delivered/read, automasi no-code berbasis trigger pesan masuk/kata kunci/jadwal, dashboard real-time, serta akun tim dengan role-based access.

Dua fitur membuatnya menonjol untuk era agen: asisten balas AI "bawa kunci sendiri" (OpenAI atau Anthropic, tersimpan terenkripsi) dengan knowledge base dari dokumenmu sendiri dan handoff bersih ke manusia, plus server MCP bawaan (read-only secara default) agar CRM bisa dikendalikan dari Claude, Cursor, dan asisten AI lain. Ada juga public REST API dengan API key ter-scope. Karena ini template, modelnya fork → kustomisasi → deploy: data tinggal di proyek Supabase-mu sendiri, tanpa biaya per-seat ala Kommo/Trengo/WATI. Untuk toko atau bisnis yang chat pelanggannya menumpuk di WhatsApp, ini titik awal yang jauh lebih cepat daripada membangun dari nol — dan stack-nya cukup membosankan (dalam arti baik) untuk dipelihara jangka panjang.

Sumber: [ArnasDon/wacrm](https://github.com/ArnasDon/wacrm)

## 8. PLAIDEval: benchmark instruction-following yang menjatuhkan frontier

Benchmark instruction-following (IF) yang ada memakai kosakata constraint dan scorer yang berbeda-beda, sehingga skornya sulit dibandingkan — dan skornya pun sudah jenuh di 0,70–0,95. PLAIDEval menyerang masalah ini dari akar: para penulis menganalisis 11 benchmark IF, menyusun suite bersama berisi 78 tipe constraint, lalu membangun benchmark 1.450 item dalam lima split — Base, Reason, ICL, Agentic, dan Unsolvable — di mana setiap instruksi digenerate bersama verifier-nya dan disaring filter pengerasan. Split Agentic dan Unsolvable mengisi celah yang hampir tidak ada di benchmark lama: instruksi yang membutuhkan penalaran direktif, contoh in-context, dan instruksi yang memang tidak bisa dipenuhi.

Hasilnya menohok: pada 1.300 item di luar Unsolvable, model frontier terbaik hanya mencapai 0,37 STRICT (item lulus semua verifier) dan model lokal terbaik 0,25 — jauh di bawah kesan "sudah beres" dari benchmark lama, dengan kegagalan terbanyak justru di split-split celah tadi. Benchmark dan verifier-nya dirilis di bawah Apache-2.0. Untuk siapa pun yang membangun agen atau otomasi berbasis LLM, ini alat ukur yang realistis: sebelum mempercayakan tugas berantai ke sebuah model, uji dulu apakah ia benar-benar mematuhi constraint gabungan — karena di situlah model frontier sekalipun masih sering jatuh.

Sumber: [PLAIDEval: A Prompt-Level Axis-controlled Instruction Dataset for Instruction Following with Uniform Evaluation Verifiers](https://arxiv.org/abs/2612.06258)

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
