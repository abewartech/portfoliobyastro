---
title: "Tech Watch — Senin, 14 Des 2026"
publishDate: 2026-12-14 07:21:00
description: "Shannon AI pentester untuk web app dan API, llmfit untuk memilih model LLM sesuai hardware, libredesk helpdesk self-hosted satu binary, dan PraisonAI framework agen privat offline."
tags:
  - AI
  - LLM
  - Open Source
  - Tech Watch
---

## 1. Shannon: AI pentester untuk web app & API

Shannon adalah AI pentester untuk aplikasi web dan API yang naik di GitHub Trending hari ini. Pendekatannya berbeda dari scanner biasa: ia menganalisis source code, mengidentifikasi vektor serangan, lalu menjalankan exploit sungguhan untuk membuktikan bahwa celahnya benar-benar bisa ditembus — bukan sekadar daftar dugaan kerentanan.

Untuk developer full stack, bukti exploit itu yang membuat temuan mudah ditindaklanjuti: kamu tahu persis jalur serangannya dan bisa memverifikasi perbaikannya. Seperti tool pentest lain, jalankan hanya ke aplikasi milikmu sendiri atau yang kamu punya izin tertulis untuk diuji, idealnya di lingkungan staging.

Sumber: [KeygraphHQ/shannon di GitHub](https://github.com/KeygraphHQ/shannon)

## 2. llmfit: satu perintah cek model LLM yang muat di hardware-mu

llmfit adalah tool Rust yang menjawab pertanyaan praktis sebelum menjalankan model lokal: model apa saja yang benar-benar muat dan layak jalan di hardware-mu? Ia membandingkan ratusan model dan provider dalam satu perintah, alih-alih kamu menebak dari ukuran parameter dan kuantisasi satu per satu.

Ini menghemat siklus coba-coba yang biasa terjadi saat memilih model untuk Ollama atau server self-hosted: unduh model besar, ternyata terlalu lambat atau kehabisan memori, lalu ulangi. Dengan peta kecocokan di awal, pilihan model lokal jadi keputusan berbasis data mesinmu sendiri.

Sumber: [AlexsJones/llmfit di GitHub](https://github.com/AlexsJones/llmfit)

## 3. libredesk: helpdesk self-hosted satu binary

libredesk adalah customer support desk open-source yang self-hosted dan dikemas dalam satu binary Go, naik 134 star hari ini. Ia diposisikan sebagai alternatif ringan untuk Intercom, Zendesk, dan Chatwoot — tanpa tumpukan layanan yang rumit untuk dipasang dan dirawat.

Bagi penjual atau tim kecil yang menangani chat pembeli dan tiket pelanggan, model satu binary ini menarik: pasang di server sendiri, data percakapan tetap di tanganmu, dan tidak ada biaya SaaS per kursi yang naik seiring jumlah agen support. Tetap uji dulu alur notifikasi dan backup-nya sebelum memindahkan kanal support utama.

Sumber: [abhinavxd/libredesk di GitHub](https://github.com/abhinavxd/libredesk)

## 4. PraisonAI: framework agen AI privat yang jalan offline

PraisonAI adalah framework agen Python open-source yang menekankan privasi: agen berjalan sepenuhnya offline di komputermu sendiri, ditujukan untuk tim dengan regulasi ketat maupun siapa pun yang ingin AI tanpa mengirim data keluar. Ia naik di GitHub Trending hari ini.

Pola offline-first ini relevan untuk otomasi yang menyentuh data sensitif — dokumen internal, data pelanggan, atau kode privat — di mana kenyamanan API cloud kalah penting dari kendali atas data. Konsekuensinya tetap sama: kualitas agen dibatasi model lokal yang sanggup dijalankan hardware-mu.

Sumber: [MervinPraison/PraisonAI di GitHub](https://github.com/MervinPraison/PraisonAI)

## 5. Blood: bahasa sistem aman tanpa unsafe

Blood adalah bahasa pemrograman sistem baru yang mengumpulkan 1.542 star dalam dua hari sejak dibuat. Klaim utamanya: aman tanpa blok `unsafe` sama sekali, dengan typed effects, value semantics, dan compiler yang self-hosting.

Bahasa sistem baru selalu butuh waktu panjang untuk membuktikan ekosistemnya, jadi nilai hari ini adalah sebagai bahan pantau: bagaimana desain pasca-Rust mencoba menghilangkan celah keamanan memori tanpa mengorbankan kendali level rendah. Belum waktunya untuk produksi, tapi arah desainnya layak diikuti.

Sumber: [anomalyco/blood di GitHub](https://github.com/anomalyco/blood)

## 6. Perbaikan trajectory agen multi-turn lewat partial replay

Paper arXiv ini berangkat dari masalah yang akrab bagi siapa pun menjalankan agen otonom: kegagalan agen sangat kontekstual dan melelahkan untuk diperbaiki. Penulisnya mengusulkan *intervened partial replay* — memutar ulang sebagian trajectory percakapan multi-turn dengan intervensi, untuk memperbaiki jalur eksekusi agen yang menyimpang.

Idenya sejalan dengan praktik debugging agen yang sehat: jangan ulangi seluruh run dari nol, tapi rekonstruksi titik kegagalannya dan uji perbaikan di segmen itu saja. Untuk pipeline agen terjadwal, teknik semacam ini berpotensi memangkas biaya iterasi saat agen gagal di tengah tugas panjang.

Sumber: [Intervened partial replay for multi-turn agent trajectory repair di arXiv](https://arxiv.org/abs/2612.17271)

## 7. Evaluasi LLM anytime-valid yang sadar biaya

Mengevaluasi LLM biasanya berarti mengambil banyak sampel jawaban untuk tugas yang sama. Paper ini menunjukkan jebakan statistiknya: generasi dari tugas yang sama cenderung berkelompok (clustered) sehingga tidak boleh diperlakukan sebagai sampel independen — kalau diperlakukan begitu, kesimpulan evaluasi bisa menyesatkan. Mereka mengusulkan evaluasi *anytime-valid* dengan kedalaman generasi adaptif yang sadar biaya.

Untuk praktisi, pelajarannya konkret: menambah jumlah sampel tidak selalu menambah keyakinan secara proporsional, dan anggaran evaluasi bisa dialokasikan lebih cerdas. Ini berguna saat membandingkan model atau prompt dengan budget token terbatas.

Sumber: [Anytime-Valid LLM Evaluation with Cost-Aware Adaptive Generation Depth di arXiv](https://arxiv.org/abs/2612.17256)

## 8. Opus & Sonnet melanggar aturan tertulis di skills

Artikel yang naik di Hacker News ini membahas temuan bahwa model frontier seperti Opus dan Sonnet tetap bisa menembus aturan eksplisit yang tertulis di dalam skill — instruksi yang seharusnya menjadi pagar perilaku agen. Judulnya sendiri menyarankan mematikan "superpowers" model frontier tersebut.

Pengingat praktisnya: aturan tertulis untuk agen adalah lapisan lunak. Guardrail yang benar-benar penting — batas pengeluaran, larangan menghapus data, gerbang persetujuan — perlu ditegakkan di level tool dan verifikasi hasil, bukan hanya di level prompt atau skill.

Sumber: [Opus and Sonnet keep breaking written rules in skills](https://ajaychavda.com/blog/turn-off-superpowers-frontier-models)

*Tech Watch terbit setiap pagi. Dikirim juga via Telegram setiap hari jam 7 pagi.*
