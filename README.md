# KosKu — Manajemen Kos 30 Kamar (Versi Folder Terpisah)

Proyek ini adalah hasil pemisahan file tunggal `kos-ku-prototype.html` menjadi struktur folder modular yang rapi, mudah dibaca, dan mudah dikembangkan.

## Struktur Folder

```text
kosku/
├── index.html          # Struktur halaman utama & pemuatan CSS/JS
├── css/
│   └── style.css       # Animasi marquee, bounce dock, bottom sheet & CSS print
├── js/
│   ├── utils.js        # Helper format Rupiah, escape HTML, inisial, toast & clipboard
│   ├── icons.js        # Koleksi ikon inline SVG & ikon Bottom App Dock
│   ├── data.js         # Konstanta status, arus kas, aturan, generator 30 kamar & state
│   ├── components.js   # Komponen UI reusable (cover kamar, sub-tab, pagination)
│   ├── views.js        # Render Header, Portal Publik, Admin, Penghuni, Footer & Dock
│   ├── modals.js       # Sistem Bottom Sheet / Modal (Booking, QRIS, WA, Kwitansi, dll.)
│   └── actions.js      # Handler navigasi, filter, transaksi bisnis, CSV & inisialisasi
└── README.md           # Panduan penggunaan ini
```

## Cara Menjalankan

1. Ekstrak `kosku.zip` (jika diunduh sebagai ZIP) ke komputer Anda.
2. Buka folder `kosku/`.
3. Klik dua kali file **`index.html`** di browser (Chrome, Edge, Firefox, atau Safari).
   - Atau gunakan ekstensi **Live Server** di VS Code agar otomatis reload saat mengedit kode.

## Catatan Teknis

- **Tanpa Local Server / Bebas CORS:** Proyek sengaja menggunakan pemuatan `<script src="...">` klasik (bukan ES Module `import/export`) sehingga dapat langsung dijalankan melalui protokol `file://`.
- **Urutan Script:** Pastikan urutan tag `<script>` pada `index.html` tetap berurutan (`utils.js` → `icons.js` → `data.js` → `components.js` → `views.js` → `modals.js` → `actions.js`).
- **Kustomisasi Data:** Ubah data harga, nama kamar, kontak WhatsApp, atau jadwal arus kas pada file `js/data.js`.
- **Kustomisasi Tampilan:** Ubah warna/animasi marquee atau aturan cetak PDF pada `css/style.css`, serta struktur komponen HTML pada `js/views.js` dan `js/modals.js`.