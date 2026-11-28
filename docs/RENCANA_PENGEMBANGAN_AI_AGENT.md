# Rencana implementasi SAMP MODLAB

Dokumen ini menjadi spesifikasi penerimaan sebelum fitur diimplementasikan ke aplikasi desktop. Ini bukan klaim bahwa fitur sudah tersedia.

## 1. Pengelolaan aset

- Penjelajah aset harus menampilkan nama, tipe, ukuran, lokasi, hash, dan status validasi.
- Pengguna dapat memilih satu atau banyak aset untuk mengganti, menghapus, memindahkan, atau mengekspor.
- Untuk aset di dalam arsip IMG, aplikasi harus memakai parser/penulis IMG yang sesuai; jangan memperlakukan arsip IMG sebagai folder biasa.
- Perubahan konfigurasi IDE/IPL/DAT harus menampilkan referensi dan dependensi yang terdampak.
- Sebelum perubahan, tampilkan rencana perubahan dan daftar file yang akan terdampak.

## 2. Mesin arsip

- Deteksi 7-Zip secara otomatis dari lokasi instalasi umum dan PATH.
- Sediakan pilihan executable 7-Zip manual di pengaturan.
- Validasi arsip dan tampilkan pesan khusus untuk arsip rusak, terenkripsi, format tidak didukung, atau executable tidak ditemukan.
- Ekstrak ke direktori staging kosong; validasi setiap path hasil ekstraksi terhadap Zip Slip, symlink, bentrokan nama Windows, dan batas ukuran/jumlah file.
- Pindahkan hasil ke workspace hanya setelah validasi berhasil. Kegagalan harus membersihkan staging tanpa mengubah sumber.

## 3. AI Provider Center

- Dukungan provider melalui adapter terpisah: Gemini, OpenAI, Anthropic, serta endpoint OpenAI-compatible yang dikonfigurasi pengguna.
- Simpan API key secara lokal dengan proteksi sistem operasi bila tersedia; jangan pernah memasukkannya ke log, crash report, Git, atau manifest publik.
- Pengguna memilih provider/model, menguji koneksi, mengatur timeout, dan membatasi biaya/token.
- Jangan menyamakan Codex dengan endpoint API universal; dukung hanya metode autentikasi dan API yang didokumentasikan provider.

## 4. AI Agent dan pencarian aset

- AI menerima inventaris, metadata, hash, log, dan konteks dependensi yang diperlukan; jangan mengirim seluruh isi folder secara otomatis.
- Pencarian web menghasilkan kandidat beserta URL sumber, lisensi bila diketahui, versi, hash, dan alasan kecocokan.
- YouTube dipakai sebagai sumber panduan/referensi, bukan dianggap sebagai sumber unduhan aset yang tervalidasi.
- Unduhan dari internet masuk karantina/staging, dipindai dan divalidasi sebelum dapat dipasang.
- AI menghasilkan rencana/skrip terstruktur (aksi yang diizinkan, path relatif, hash sumber, target, alasan). Jangan menjalankan shell bebas atau kode arbitrer dari model.
- Pengguna dapat melihat diff dan menyetujui satu per satu atau satu batch sesuai kebijakan izin.

## 5. Undo, Redo, dan riwayat

- Setiap transaksi menyimpan manifest sebelum/sesudah, hash, objek file, waktu, pelaku (pengguna/AI), dan alasan.
- Penghapusan adalah operasi tombstone/karantina; objek asli tidak langsung dihapus.
- Undo dan Redo harus transaksional, idempoten, dan memverifikasi hash sebelum menimpa file.
- Riwayat bertahan setelah aplikasi ditutup dan menyediakan pemulihan per transaksi maupun titik pemulihan.
- Sediakan kebijakan retensi dan pemeriksaan kapasitas disk; jangan menghapus objek riwayat diam-diam.
- Bila rollback tidak lengkap, aplikasi masuk mode pemulihan dan menampilkan langkah pemulihan.

## 6. Crash diagnosis

- Simpan crash report lokal dengan waktu, versi game/aplikasi, modul yang terdeteksi, dan log relevan.
- Pisahkan fakta, dugaan, dan tingkat keyakinan AI.
- Diagnosis tidak boleh mengklaim sebab pasti hanya dari satu alamat crash.
- Perbaikan hanya melalui transaksi yang dapat dibatalkan dan diverifikasi.

## 7. Pembaruan aplikasi

- Updater memeriksa manifest HTTPS, membandingkan versi, mengunduh paket ke staging, memverifikasi SHA-256, menolak path traversal, membuat backup aplikasi, lalu mengganti file program.
- Data pengguna, workspace, snapshot, object store, dan folder GTA SA harus berada di luar direktori aplikasi dan tidak tersentuh updater.
- Jika verifikasi atau startup gagal, pulihkan versi aplikasi sebelumnya.
- Jangan tampilkan update tersedia sebelum rilis binary yang valid dipublikasikan.

## Kriteria rilis

Rilis publik baru boleh diterbitkan setelah source aplikasi berada di repository, GitHub Actions berhasil membangun paket Windows, tes otomatis lulus, paket ZIP dan checksum tersedia di GitHub Releases, serta updater diuji pada instalasi versi sebelumnya.