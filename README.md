# Betah, kelola kost

Aplikasi web untuk mengelola kost: kamar, penyewa, booking, tagihan, pembayaran, pengeluaran, komplain, dan laporan.

## Penyimpanan data

Data tersimpan di browser perangkat masing-masing pengguna, bukan di GitHub dan bukan di server. Perangkat yang berbeda tidak otomatis berbagi data. Gunakan Pengaturan > Cadangan data untuk mencadangkan atau memindahkan data.

## Memasang di iPhone

1. Buka alamat aplikasi di Safari.
2. Tekan Bagikan, lalu Tambah ke Layar Utama.
3. Buka dari ikon Betah, baru mulai mengisi data. Data di Safari dan di ikon layar utama tersimpan terpisah.

## Mengubah aplikasi

Seluruh aplikasi ada di `index.html`, tanpa proses build. `sw.js` membuatnya bisa dibuka saat offline.

Jangan pernah mengunggah file cadangan (`cadangan-betah-*.json`) ke repositori ini karena berisi data penyewa.
