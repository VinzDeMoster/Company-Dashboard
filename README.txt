VINZTRADE — PATCH LOGIN & KODE PERUSAHAAN

Perubahan:
1. Login/daftar kedua website kini dipusatkan secara vertikal dan horizontal.
2. Website Business: pendaftar membuat kode perusahaan sendiri (4–16 karakter: huruf besar, angka, _ atau -). Kode harus unik.
3. Tidak perlu membuat kode undangan melalui admin. Admin tetap perlu menyetujui profil perusahaan sebelum produk/berita dapat diterbitkan.
4. Tambahan node companyCodes pada database.rules.json untuk klaim kode unik.
5. Pesan error inisialisasi Realtime Database dibuat lebih jelas.

PENTING — DATABASE URL
Di file firebase-config.js, databaseURL sebelumnya salah karena berisi alamat halaman Firebase Console. Itu bukan endpoint database. Buka Firebase Console > Realtime Database > Data, salin URL endpoint yang tampil di bagian atas, lalu ganti TEMPEL_URL_REALTIME_DATABASE_DI_SINI dengan URL tersebut (tanpa path /data atau parameter ?utm_source).
Jangan menebak URL atau menyalin URL halaman console.

SETUP
- Kedua website harus memakai firebase-config.js yang sama.
- Upload database.rules.json melalui Realtime Database > Rules.
- Pastikan Authentication Email/Password aktif.
- Deploy masing-masing HTML sebagai index.html di repository GitHub Pages masing-masing.

CATATAN
Masih prototipe paper-trading. PIN hanya demonstrasi, dan saldo/portofolio client-side tidak aman untuk uang sungguhan. Jangan gunakan untuk transaksi/deposit nyata.
