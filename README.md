# HADI PONSEL

Website statis HADI PONSEL. File utama situs adalah `index.html` di root repository.

## Deploy ke Cloudflare Workers

Nama service pada `wrangler.jsonc` disetel ke `hadiponselpay` agar sesuai dengan service yang disebutkan.

1. Clone repository dan masuk ke foldernya.
2. Jalankan `npm install`.
3. Jalankan `npm run build` untuk memastikan `index.html` tersedia.
4. Jalankan `npx wrangler login` untuk menghubungkan akun Cloudflare.
5. Jalankan `npm run deploy`.

Untuk mencoba secara lokal, jalankan `npm run dev`, lalu buka alamat lokal yang ditampilkan Wrangler.

Jika memakai dashboard Cloudflare, pilih service `hadiponselpay` dan deploy berkas statis dari repository ini dengan `index.html` sebagai halaman root. Pengaturan nama service harus sama dengan nama di `wrangler.jsonc`.

## Deploy ke cPanel

URL `...:2083/.../filemanager/index.html` adalah antarmuka File Manager cPanel, bukan alamat situs untuk mengunggah aplikasi melalui browser. Di File Manager, buka folder document root domain (umumnya `public_html`), unggah `index.html` dan `.htaccess`, lalu akses domain publik Anda melalui HTTPS. Jangan mengunggah berkas ke URL sesi cPanel atau membagikan URL tersebut.

## Catatan penting sebelum menerima transaksi nyata

- Situs ini saat ini berupa aplikasi statis. Data pesanan, katalog hasil edit, dan bukti pembayaran disimpan di `localStorage` browser; data tersebut tidak otomatis dibagikan atau disinkronkan antar-pengunjung/perangkat.
- Sinkronisasi Firebase hanya dicoba jika variabel `__firebase_config` disediakan oleh lingkungan hosting. cPanel dan Cloudflare Workers statis tidak menyediakannya secara otomatis. Tanpa backend dan konfigurasi yang sesuai, admin tidak akan menerima pesanan pengunjung lain.
- Kode saat ini memiliki metode pembayaran contoh/default dan PIN admin sisi-klien. Nilai ini bukan perlindungan atau konfigurasi pembayaran produksi. Ganti/hapus data contoh dan jangan menerima pembayaran atau menyimpan bukti transaksi nyata sebelum autentikasi serta penyimpanan server-side yang aman disiapkan.

Perubahan di atas menyiapkan konfigurasi dan langkah deploy; ini tidak mengubah alur transaksi menjadi backend produksi.
