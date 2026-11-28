# SAMP Modpack Deconstructor & Reconstructor

**Perangkat desktop Windows sumber terbuka untuk mengelola modpack GTA San Andreas.**

SAMP MODLAB dikembangkan untuk membantu pemain memeriksa, mengelompokkan, membongkar, mengubah, memvalidasi, dan menyusun kembali modpack GTA San Andreas dengan operasi berkas yang dapat dipulihkan.

## Fitur dan area pengembangan

- Inventaris folder dan arsip modpack GTA SA.
- Pengelompokan aset dan pemeriksaan metadata.
- Penyuntingan melalui ruang kerja salinan, dengan pilihan penyuntingan langsung ke folder sumber.
- Penggantian dan penghapusan berkas dengan snapshot, cadangan, dan pemulihan perubahan.
- Jurnal transaksi dan pemulihan jika proses terhenti.
- Pemeriksaan duplikasi dan potensi konflik konfigurasi tertentu.
- Pemeriksaan log crash dengan bantuan diagnosis AI opsional.
- Usulan perbaikan yang dapat dibatalkan, misalnya mengarantina mod yang dicurigai atau memulihkan versi tersimpan.
- Pembuatan paket aplikasi Windows dan rancangan pembaruan yang memeriksa integritas berkas.

## Status repository

Repository ini berisi dokumentasi proyek, kerangka manifest pembaruan, dan alur kerja GitHub Actions untuk membangun aplikasi Windows. Source code aplikasi desktop lengkap dan rilis Windows yang siap diunduh belum dipublikasikan di repository ini. Karena itu, halaman ini belum menjadi tempat mengunduh EXE siap pakai.

## Rencana pengembangan lanjutan

Spesifikasi pengembangan Asset Explorer, Archive Engine, AI Provider Center, AI Agent, pencarian aset, Undo/Redo, dan crash recovery tersedia di [docs/RENCANA_PENGEMBANGAN_AI_AGENT.md](docs/RENCANA_PENGEMBANGAN_AI_AGENT.md). Dokumen tersebut adalah target implementasi, bukan daftar fitur yang sudah tersedia.

## Rancangan pembaruan aplikasi

Aplikasi desktop direncanakan membaca `latest.json`, membandingkan versi, mengunduh ZIP rilis melalui HTTPS, memeriksa SHA-256, menyiapkan pembaruan, menjaga data pengguna, dan mengembalikan berkas aplikasi ke versi sebelumnya jika pemasangan atau pemeriksaan awal gagal.

Manifest saat ini sengaja belum berisi alamat unduhan dan checksum. Aplikasi harus memberi tahu bahwa belum ada rilis yang tersedia, bukan mencoba mengunduh pembaruan.

## Keamanan dan privasi

- Cadangkan folder GTA SA sebelum melakukan perubahan.
- Utamakan ruang kerja salinan daripada mengedit instalasi game secara langsung.
- Diagnosis AI hanya berupa saran; setiap perbaikan harus dapat dibatalkan dan diverifikasi.
- Proses pembaruan aplikasi tidak boleh menimpa berkas GTA SA.
- Jangan mengunggah kunci API, token akses, log crash pribadi, executable game, aset game berhak cipta, atau mod privat.

## Kontribusi

Laporan masalah dan kontribusi kode sangat terbuka. Sertakan langkah untuk mengulang masalah, log yang sudah disamarkan, serta versi aplikasi yang digunakan. Jangan mengunggah berkas game berhak cipta atau informasi rahasia.

## Penafian

Proyek komunitas tidak resmi ini tidak berafiliasi dengan, didukung oleh, atau disponsori oleh Rockstar Games maupun tim SA-MP.
