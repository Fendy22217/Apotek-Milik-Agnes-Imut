APOTEK AGNES FARMA — FINANCIAL DASHBOARD

ISI PAKET
- index.html       Aplikasi utama
- manifest.json    Konfigurasi PWA agar dapat diinstal
- sw.js            Cache/offline service worker
- icon-192.png     Ikon aplikasi
- icon-512.png     Ikon aplikasi

CARA MENJALANKAN
1. Untuk uji coba komputer: buka index.html di browser modern.
2. Untuk instalasi Android: unggah SELURUH isi folder ini ke hosting HTTPS (contoh GitHub Pages, Netlify, atau hosting web sendiri).
3. Buka alamat HTTPS tersebut melalui Chrome Android.
4. Pilih menu browser > Install app / Tambahkan ke layar utama. Jika tombol Instal Aplikasi muncul di header, tombol tersebut juga dapat digunakan.

FITUR
- Input penjualan dan HPP, beban operasional, pembelian persediaan, pendapatan lain-lain.
- Laporan laba rugi bulanan dan tahunan.
- Grafik omzet dan laba, komposisi biaya.
- Analisis margin serta saran otomatis.
- Riwayat, ekspor CSV, backup dan restore JSON.
- Cache untuk penggunaan offline setelah pertama kali dibuka melalui HTTPS.

PENTING
Versi ini menyimpan data pada browser/perangkat yang digunakan (localStorage). Data tidak otomatis sinkron ke perangkat lain. Gunakan tombol Cadangkan Data secara berkala. Jika cache/browser dihapus tanpa backup, data lokal dapat hilang. Untuk penggunaan multi-user dan sinkronisasi lintas perangkat dibutuhkan backend/database dan autentikasi.

Catatan akuntansi: pembelian persediaan dicatat terpisah; HPP dihitung saat barang terjual. Akurasi laba sangat bergantung pada pencatatan HPP, retur, diskon, pajak, dan penyesuaian persediaan yang benar.
