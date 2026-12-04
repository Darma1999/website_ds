# Mine Software

Website penjualan MineMap dan MineGeo (GitHub Pages).

## Yang bisa diubah sendiri (di `index.html`, bagian PENGATURAN)
- `price` : harga tiap aplikasi
- `API` : URL web app Apps Script (akhiran `/exec`). Kalau kosong, tombol Beli membuka WhatsApp.
- Harga yang ditagih diambil dari tab **Produk** di Google Sheet, jadi samakan dengan `price` di sini.

## Alur pembayaran (DOKU)
Beli → isi nama & email → halaman bayar DOKU → kembali ke website (`?pesanan=...`)
→ halaman status otomatis berubah menjadi "Pembayaran berhasil" + kode lisensi.

## Video promosi
Video ada di folder `assets`:
- `MineGeo_Iklan_v2_musik.mp4`
- `MineMap_v9.9_Perkenalan_Iklan.mp4`

Kalau ingin mengganti video, upload file baru dengan **nama yang sama persis** (maks. 25 MB lewat web GitHub).
