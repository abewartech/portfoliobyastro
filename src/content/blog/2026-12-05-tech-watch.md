---
title: "Tech Watch — Sabtu, 5 Des 2026"
publishDate: 2026-12-05 07:21:00
description: "FireAnt mengontrol HP lewat API tanpa screenshot, OpenWorker membawa agen desktop open-source dari Andrew Ng, NoteTaker melatih memori agen dari pengalaman, dan forma meledak sebagai Blender headless untuk agen AI."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. FireAnt: agen kontrol HP tanpa screenshot

Hampir semua riset agen pengontrol HP bertumpu pada antarmuka GUI: screenshot, model vision-language besar, lalu tap. FireAnt membalik asumsinya — efisiensi adalah properti end-to-end dari lingkungan dan agen sekaligus, bukan cuma soal mengecilkan model. Framework ini API-first: aplikasi target dimock sebagai server FastAPI ringan untuk generasi data dan training, agen merencanakan dan bertindak murni lewat API terstruktur (tidak pernah lewat piksel), dan sebuah Portable Action Layer menjembatani perbedaan antara lingkungan mock saat training dan aplikasi asli di perangkat.

Hasilnya, policy yang dilatih dengan cara ini mendominasi baseline GUI-grounded maupun frontier general-purpose dalam trade-off success rate vs efisiensi di MobileWorld dan MobileGym++, sekaligus mampu mengontrol aplikasi HP sungguhan dalam batas memori dan latensi on-device. Buat siapa pun yang membangun otomasi HP berbasis screenshot dan OCR, ini argumen kuat bahwa jalur API terstruktur — bila tersedia — jauh lebih murah dan andal daripada membaca piksel.

Sumber: [FireAnt: Efficient on-device agentic phone control](https://arxiv.org/abs/2612.06285)

## 2. OpenWorker dari Andrew Ng: agen desktop open-source

OpenWorker adalah aplikasi desktop agen AI open-source (MIT, 20,4 ribu star) dari tim Andrew Ng, tersedia untuk macOS Apple Silicon (signed & notarized) dan Windows. Ia bisa meneliti, menulis, me-review code, dan menjalankan tugas lintas tool yang terhubung — GitHub, Slack, email, kalender — dengan tambahan tool lewat MCP. Modelnya bebas pilih: OpenAI, Anthropic, Gemini, OpenRouter, atau model lokal via Ollama, LM Studio, llama.cpp, dan vLLM.

Yang membedakannya adalah tata kelolanya. Ada "hard floors" — operasi berbahaya dan ireversibel yang selalu human-only dan tidak bisa diturunkan mode apa pun; tangga otonomi berbasis approval yang bisa naik menjadi standing rule; audit trail untuk setiap tool call; dan sandbox NVIDIA OpenShell yang mengurung perintah agen di kontainer berisi hanya folder sesinya. Aplikasi ini local-first: agent loop, percakapan, token konektor, dan kunci model tinggal di mesin sendiri. Untuk developer, ada Harness SDK (TypeScript via npm dan engine Rust) untuk membangun aplikasi agen desktop/web sendiri di atas agent loop, approval, dan sesi durabel yang sama.

Sumber: [andrewyng/openworker](https://github.com/andrewyng/openworker)

## 3. NoteTaker: memori agen yang belajar dari pengalaman

Model bahasa masih lemah dalam membaik dari aliran tugas: harness memori yang ada cenderung mencatat detail spesifik tugas yang tidak generalisasi, bukan aturan yang bisa dipakai ulang. Paper ini mengusulkan agar policy pembaruan memori itu sendiri yang dilatih. NoteTaker adalah notebook model yang menulis ulang notebook persisten setelah tiap tugas, dilatih dua tahap — SFT dari update buatan teacher, lalu RL di aliran tugas pendek di mana setiap update hanya menerima kredit dari reward tugas-tugas sesudahnya yang bisa ia pengaruhi.

Pada aliran 40 tugas dari AppWorld, ALFWorld, dan MiniGrid dengan Qwen3.5-9B sebagai task model, notebook 9B yang terlatih menaikkan rata-rata keberhasilan held-out dari 33,6 ke 53,8 — mengalahkan harness memori sebelumnya dan beberapa notebook model yang jauh lebih besar. Kenaikannya transfer ke tool dan lingkungan held-out, ke trajektori dari task model lain, dan ke aliran yang lebih panjang dari masa training. Pelajarannya buat sistem agen: memori yang baik bukan soal mencatat lebih banyak, tapi belajar apa yang layak dicatat.

Sumber: [Learning to Learn Experiential Knowledge](https://arxiv.org/abs/2612.06319)

## 4. OpenUI: standar terbuka Generative UI

Thesys mendorong OpenUI sebagai standar terbuka untuk Generative UI — antarmuka yang dihasilkan agen AI, bukan sekadar teks. Repositorinya (TypeScript, 17,2 ribu star, +231 hari ini) memposisikan diri sebagai fondasi bersama agar output UI dari model bisa dirender secara konsisten lintas aplikasi, alih-alih tiap produk mengarang format komponennya sendiri.

Arah ini makin relevan seiring agen masuk ke produk web: jawaban agen yang berupa kartu, tabel, atau form interaktif jauh lebih berguna daripada paragraf panjang, tapi butuh kontrak yang stabil antara model dan frontend. Standar terbuka di lapisan ini berpotensi menjadi semacam "HTML-nya UI generatif" — layak dipantau untuk stack React/TypeScript.

Sumber: [thesysdev/openui](https://github.com/thesysdev/openui)

## 5. forma: Blender headless 1,2 MB untuk agen AI

Repo baru teratas minggu ini: forma, rewrite murni Rust sebesar 1,2 MB dari Blender headless yang dibangun khusus untuk agen AI. Di dalamnya ada engine pemodelan 3D B-rep, CLI, dan server MCP, dengan dukungan format seperti STEP dan glTF. Dibuat 2 Desember, repo ini sudah mengumpulkan 7.721 star dan 629 fork dalam tiga hari (lisensi GPL-3.0).

Ini contoh pola yang makin umum: tool berat warisan era GUI ditulis ulang menjadi binary kecil yang ramah agen — bisa dipanggil lewat CLI/MCP, cepat start, dan mudah diorkestrasi. Untuk workflow yang butuh generasi atau manipulasi aset 3D/CAD secara programatik, forma adalah kandidat menarik untuk dievaluasi.

Sumber: [wrong-nebula/forma](https://github.com/wrong-nebula/forma)

## 6. keystone: AI lokal untuk kamera UniFi Protect

keystone adalah "AI Key/AI Port" virtual yang gratis dan open-source untuk UniFi Protect: pencarian rekaman dengan bahasa natural, deskripsi event, dan deteksi kamera pihak ketiga — semuanya dengan AI lokal, self-hosted. Stack-nya memakai Ollama untuk inferensi dan pgvector untuk pencarian semantik, dengan dukungan ONVIF dan integrasi Home Assistant (621 star, Apache-2.0).

Buat penggemar homelab dan self-hosting, ini pola yang pas: fitur AI premium ala cloud (cari "orang membawa paket kemarin sore") tanpa mengirim video ke server vendor. Privasi terjaga, biaya nol, dan seluruh pipeline bisa diaudit karena open-source.

Sumber: [seeARMS/keystone](https://github.com/seeARMS/keystone)

## 7. Ark: tidak semua token butuh softmax

Softmax attention menyimpan setiap token di KV cache (memori tumbuh linear), sedangkan linear attention memadatkan masa lalu ke state rekuren berukuran tetap tapi recall-nya terbatas. Ark (Attention Routing Kernels) memilih kernel per token: router terlatih mengirim tiap token ke salah satu dari dua memori — token yang butuh kernel eksponensial tinggal di KV cache, sisanya dilipat ke state rekuren — dan setiap query membaca kedua memori itu.

Pada skala 400M–2B parameter, Ark kompetitif dengan Transformer dan hybrid softmax/linear, sambil menyimpan memori sekitar 90% dan 25–53% lebih sedikit. Di konteks 64K, model 2B-nya 1,8× lebih cepat dari hybrid GLA dan 3,8× lebih cepat dari FlashAttention-4. Kode dirilis publik — kandidat menarik untuk inferensi konteks panjang yang lebih murah.

Sumber: [Not Every Token Deserves Softmax](https://arxiv.org/abs/2612.06276)

## 8. Teori ECC: serangan kurva 256-bit yang diduga lama diketahui NSA

Analisis teratas Hacker News hari ini (719 poin) membahas advisory NSA soal "penemuan terbaru" yang berdampak pada keamanan kriptografi kurva eliptik. Penulisnya berargumen ini kemungkinan bukan penemuan baru, melainkan penemuan ulang: ada dugaan NSA sudah mengetahui kelemahan ECC sejak 2015 yang memungkinkan serangan mahal-tapi-feasible pada kurva 256-bit, dan kini LLM telah menunjukkan kemampuan mereproduksinya sehingga rahasia itu tak lagi bisa dijaga.

Bukti tidak langsung yang diajukan: daftar CNSA 1.0 (2015) menuntut level keamanan 192-bit (P-384) khusus untuk ECC sementara RSA/DH cukup 128-bit; P-256 "menghilang" dari Suite B; pada 2015 NSA menyarankan vendor yang belum pindah ke ECC untuk menunggu PQC saja; dan NSA/GCHQ menentang skema hybrid ECC+PQC. Ini masih teori, bukan fakta terkonfirmasi — tapi relevansinya nyata karena Curve25519 adalah fondasi WireGuard, Signal, WhatsApp, dan browser modern. Sambil menunggu kejelasan dan transisi PQC, ini pengingat untuk memantau postur kriptografi stack yang dipakai sehari-hari.

Sumber: [Did AI rediscover a cryptographic attack NSA had known since 2015?](https://an.dywa.ng/ecc.html)

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
