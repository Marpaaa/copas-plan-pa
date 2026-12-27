# Copas Plan PA

Aplikasi ringkas khusus bikin plan PA dan salin reminder WhatsApp, sebagai versi percobaan pengganti IDMS untuk fitur yang benar-benar dipakai: bikin batch plan, salin, kirim ke WhatsApp.

## Cara pakai

Buka `index.html` di browser (klik dua kali file-nya). Tidak perlu server/hosting dan tidak perlu install apa pun. Koneksi internet hanya dibutuhkan untuk memuat pustaka pembaca Excel (SheetJS) dari CDN; file CSV tetap bisa dibaca lewat pustaka yang sama.

1. Upload file Excel/CSV data PA (kolom sama seperti template IDMS: NO PA, ID PELANGGAN, NAMA PELANGGAN, ID PLN, TELEPON, ALAMAT, WILAYAH, KP, TANGGAL PA, CATATAN, LATITUDE, LONGITUDE, KATEGORI PA, STATUS). Tombol **Unduh Template CSV** menyediakan formatnya, dan **Isi Data Contoh** mengisi data dummy untuk coba-coba.
2. Saring data pakai pencarian, KP, status plan, atau kategori.
3. Centang PA yang mau di-plan — PA masuk ke panel **Batch Plan** di kanan. PA bisa dikeluarkan lagi satu-satu lewat tombol ✕.
4. (Opsional) Isi nama petugas, satu nama per baris. PA di batch dibagi rata bergiliran dan bisa disalin per petugas.
5. Klik **Salin Semua PA di Batch** (atau Salin per petugas), lalu tempel ke WhatsApp. Format teksnya persis format reminder IDMS.
6. Setelah menyalin, PA otomatis ditandai sudah di-plan dan dicatat di **Riwayat Plan** supaya tidak ke-plan dobel. Perilaku ini bisa dimatikan lewat kotak centang di bawah panel batch.

## Data

- Data hanya tersimpan di browser perangkat yang dipakai (`localStorage`). Tidak dikirim ke server mana pun.
- No PA yang sama saat upload ulang akan diperbarui, tidak menjadi dobel.
- Gunakan **Cadangkan Data (JSON)** untuk backup/pindah perangkat, dan **Pulihkan Cadangan** untuk mengembalikannya.
- Karena data menempel di satu browser, versi ini cocok untuk percobaan satu admin. Kalau nanti dipakai bersama, datanya bisa dipindah ke Cloudflare D1 (gratis) tanpa mengubah tampilan dan alurnya.

## Catatan

- Tidak ada fitur QC, BAST, pembayaran, evidence, atau login petugas — memang sengaja, sesuai pemakaian nyata IDMS.
- Jangan commit file data PA asli ke repo ini; isinya nama, alamat, dan nomor telepon pelanggan.
