# Deactivation Planner — PLN Icon Plus

Aplikasi ringkas khusus bikin plan PA dan salin reminder WhatsApp, sebagai versi percobaan pengganti IDMS untuk fitur yang benar-benar dipakai: bikin batch plan, salin, kirim ke WhatsApp. Tampilannya memakai identitas PLN Icon Plus (biru PLN + aksen hijau energi).

## Login

Data PA bersifat pribadi, jadi aplikasi dibuka dengan halaman login. **Hanya ada satu akun admin. Tidak ada pendaftaran (register), tidak ada tambah akun, dan tidak ada akun/kata sandi bawaan.**

- Pertama kali dibuka di sebuah browser, admin membuat satu akun tunggal: nama pengguna (minimal 3 karakter) dan kata sandi (minimal 6 karakter, diulang). Kata sandi disimpan sebagai hash SHA-256 + salt di `localStorage` browser itu, bukan sebagai teks biasa.
- Sesudah itu, membuka aplikasi harus memasukkan nama pengguna dan kata sandi akun tunggal tersebut. Data PA tidak ditampilkan sebelum login.
- Browser yang sudah punya kata sandi versi lama (tanpa nama pengguna) akan diminta melengkapi nama pengguna sekali dengan kata sandi yang sekarang; data PA dan riwayat tetap utuh.
- Di dalam aplikasi ada tombol **Ganti Kata Sandi** dan **Keluar**. Nama pengguna yang sedang masuk tampil di bilah atas.

Catatan jujur: prototipe ini masih statis tanpa server/database, jadi login-nya hanya mengunci tampilan di browser tersebut. Perlindungan data yang sungguhan membutuhkan versi server, misalnya Cloudflare Pages + Workers + D1 dengan akun admin, supaya kata sandi dan data PA tersimpan di server, bukan di browser.

## Cara pakai

Buka `index.html` di browser (klik dua kali file-nya). Tidak perlu server/hosting dan tidak perlu install apa pun. Koneksi internet hanya dibutuhkan untuk memuat pustaka pembaca Excel (SheetJS) dari CDN; file CSV tetap bisa dibaca dengan parser bawaan bila CDN tidak terjangkau.

1. Login dengan satu akun admin (buat dulu nama pengguna dan kata sandinya pada pembukaan pertama).
2. Upload file Excel/CSV data PA dengan kolom: NO PA, ID PELANGGAN, NAMA PELANGGAN, ID PLN, TELEPON, ALAMAT, WILAYAH, KP, KATEGORI PA, STATUS. File lama yang masih mempunyai kolom TANGGAL PA, CATATAN, LATITUDE, dan LONGITUDE tetap bisa dibaca; keempat kolom itu diabaikan. Tombol **Download CSV Template** menyediakan formatnya, dan **Load Sample Data** mengisi 35 data dummy untuk coba-coba.
3. Saring data pakai pencarian, KP, status plan, atau kategori. Tabel menampilkan 20 PA per halaman.
4. Centang PA yang mau di-plan — PA terkumpul di langkah 3 dan bisa dikeluarkan lagi satu-satu lewat tombol ✕.
5. (Opsional) Isi satu nama petugas. Semua PA di batch untuk petugas itu, tanpa dibagi rata.
6. Klik **Salin Semua PA di Batch**, lalu tempel ke WhatsApp. Teks diawali judul plan otomatis, misalnya `PLAN CIAMIS 27/11/2026 (DIKI)`: nama kota dari wilayah PA (kalau wilayah kosong, dari KP), tanggal adalah hari saat menyalin (format dd/mm/yyyy), dan nama petugas selalu kapital walau diketik huruf kecil. Kalau nama petugas dikosongkan, judul plan tanpa nama petugas. Batch yang berisi beberapa kota dikelompokkan per kota, masing-masing dengan judul plannya sendiri. Blok PA di bawah judul formatnya persis format reminder IDMS.
7. Setelah menyalin, PA otomatis ditandai sudah di-plan dan dicatat di **Riwayat Plan**. Perilaku ini bisa dimatikan lewat kotak centang di bawah langkah 3.
8. PA yang sudah pernah di-plan **tetap boleh di-plan lagi**. Saat menyalin atau menandai batch yang berisi PA seperti itu, aplikasi menampilkan dialog konfirmasi yang menyebut berapa PA yang sudah pernah di-plan beserta contoh No PA-nya; pilih lanjut untuk meneruskan (plan ulang tercatat di riwayat) atau batal untuk membatalkan. PA yang belum pernah di-plan tidak memicu konfirmasi. Tanda dan filter sudah di-plan tetap ada sebagai informasi, bukan penghalang.

## Data

- Data hanya tersimpan di browser perangkat yang dipakai (`localStorage`). Tidak dikirim ke server mana pun.
- No PA yang sama saat upload ulang akan diperbarui, tidak menjadi dobel, dan tanda sudah di-plan-nya tidak hilang.
- Gunakan **Cadangkan Data (JSON)** untuk backup/pindah perangkat, dan **Pulihkan Cadangan** untuk mengembalikannya.
- Karena data menempel di satu browser, versi ini cocok untuk percobaan satu admin. Kalau nanti dipakai bersama, datanya bisa dipindah ke Cloudflare D1 (gratis) tanpa mengubah tampilan dan alurnya.

## Catatan

- Tidak ada fitur QC, BAST, pembayaran, atau evidence — memang sengaja, sesuai pemakaian nyata IDMS.
- Jangan commit file data PA asli ke repo ini; isinya nama, alamat, dan nomor telepon pelanggan.
