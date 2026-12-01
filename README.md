Saya sudah membuat dua file, code.gs untuk Apps Script dan index.html untuk repo GitHub. Belum saya jalankan atau uji di spreadsheet Anda.

Login WhatsApp tidak bisa dilakukan hanya dari index.html dan Apps Script, karena butuh server yang menjaga sesi WhatsApp Web. Saya menyambungkannya ke gateway WAHA (open source, bisa di-host sendiri). Anda perlu menjalankan WAHA di VPS atau Docker. Setelah itu aplikasi menampilkan QR, status koneksi, dan mengirim pesan lewat WAHA.

Cara pasang

Buka spreadsheet, lalu Extensions → Apps Script, dan tempel isi code.gs.
Ganti ADMIN_PASSWORD di bagian atas, lalu jalankan fungsi setup() sekali dan beri izin akses. Ini membuat sheet Users, sheet importURL jika belum ada, dan akun admin.
Pilih Deploy → New deployment → Web app, dengan Execute as Me dan Who has access Anyone. Salin URL /exec-nya.
Di index.html, ganti konstanta API dengan URL tadi, lalu upload ke repo GitHub dan aktifkan GitHub Pages.
Masuk sebagai admin dan isi URL serta API key WAHA di menu Admin → Gateway WhatsApp. Lalu buka tab WhatsApp dan scan QR dari ponsel.

Yang sudah ada

Edit data: aplikasi hanya menulis ke importURL!A2.
Tampilan data: isi sheet Hasil Pencarian ditampilkan dengan pencarian. Header yang dibaca adalah Name dan Phone_Number, dan baris tanpa nomor HP disembunyikan.
Unduh: Excel, CSV, dan PDF, sesuai data yang sedang tampil.
Kirim massal:
Kolom isi pesan mendukung {nama} yang diganti dengan isi kolom Name (kosong menjadi "Kak").
Jeda antar pesan acak, dengan minimum dan maksimum yang bisa diatur.
Ada tombol jeda dan stop, progres, dan log hasil per nomor.
Nomor duplikat hanya dikirimi sekali, dan nomor berawalan 0 diubah ke format 62.
Login berbatas waktu: admin menambah pengguna dengan masa aktif dalam hari, minggu, bulan, atau tahun. Admin juga bisa memperpanjang, menonaktifkan, mengganti sandi, dan menghapus pengguna. Akun yang kedaluwarsa tidak bisa masuk dan tidak bisa mengirim pesan.
Responsif: di ponsel navigasi pindah ke bawah, dan tabel bisa digeser.

Batasan

Semua pengguna memakai satu akun WhatsApp pengirim, karena versi gratis WAHA hanya mendukung satu sesi.
Pengiriman berjalan selama tab browser terbuka, karena batas waktu Apps Script tidak cocok untuk satu proses panjang.
Kirim massal berisiko membuat nomor dibatasi WhatsApp. Jeda awal saya set 15–45 detik, dan sebaiknya jangan terlalu pendek.
