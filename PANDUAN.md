# 📖 PANDUAN PENGGUNAAN — Selvina Cake Ordering System

---

## 📁 Struktur File

```
selvina-cake/
├── index.html          ← File utama (buka ini di browser)
├── PANDUAN.md          ← Panduan ini
└── images/             ← Buat folder ini untuk foto kue (belum ada)
    ├── klepon.jpg
    ├── onde-onde.jpg
    └── dst...
```

---

## 🌐 Cara Membuka Sistem

### Cara 1 — Buka Langsung (Offline)
1. Klik dua kali file `index.html`
2. Otomatis terbuka di browser (Chrome/Firefox/Edge)
3. Sistem langsung bisa digunakan!

### Cara 2 — Upload ke Hosting (Online, bisa diakses dari HP pelanggan)
**Gratis menggunakan Netlify:**
1. Buka [netlify.com](https://netlify.com) → Daftar gratis
2. Seret (drag & drop) folder `selvina-cake` ke halaman Netlify
3. Dapat link seperti: `https://selvina-cake.netlify.app`
4. Bagikan link ke pelanggan!

**Alternatif hosting gratis:**
- [GitHub Pages](https://pages.github.com)
- [Vercel](https://vercel.com)
- [000webhost](https://www.000webhost.com)

---

## 🖼️ Cara Mengganti Foto Kue

### Langkah 1 — Siapkan Foto
- Format: JPG, PNG, atau WebP
- Ukuran ideal: **400 × 300 piksel** atau lebih besar
- Nama file: tanpa spasi, huruf kecil (contoh: `klepon.jpg`)

### Langkah 2 — Buat Folder images
Buat folder bernama `images` di samping file `index.html`:
```
selvina-cake/
├── index.html
└── images/         ← buat folder ini
    └── klepon.jpg  ← masukkan foto di sini
```

### Langkah 3 — Edit file index.html
Buka `index.html` dengan **Notepad** atau **Notepad++**, cari bagian:
```
const PRODUCTS = [
```

Untuk setiap produk, ubah bagian `image: ''` menjadi path foto:
```javascript
// Sebelum (tanpa foto):
image: ''

// Sesudah (dengan foto):
image: 'images/klepon.jpg'
```

**Contoh lengkap:**
```javascript
{
  id: 1, name: 'Klepon', emoji: '🟢',
  category: 'kue-basah', price: 15000,
  desc: 'Bola ketan hijau pandan isi gula merah',
  image: 'images/klepon.jpg'   ← GANTI DI SINI
},
```

---

## 🛍️ Cara Menambah/Mengubah Produk

Cari bagian `const PRODUCTS = [` di file `index.html`, lalu salin format ini:

```javascript
{
  id: 13,                          // nomor unik (urut dari yang terakhir)
  name: 'Nama Kue',                // nama produk
  emoji: '🍡',                     // emoji cadangan jika tidak ada foto
  category: 'kue-basah',          // pilih: kue-basah | kue-lapis | snack | snack-box
  price: 15000,                    // harga (angka saja, tanpa titik)
  desc: 'Deskripsi singkat kue',   // deskripsi pendek (tampil di kartu)
  detail: 'Deskripsi panjang...',  // deskripsi panjang (tampil di detail produk)
  unit: 'pcs',                     // satuan: pcs | porsi | box | loyang | potong
  tags: ['Tradisional', 'Manis'],  // tag/label produk
  popular: false,                  // true = tampil di bagian "Terlaris"
  isNew: true,                     // true = tampil badge "BARU"
  image: 'images/nama-kue.jpg'    // path foto (kosongkan jika belum ada)
},
```

---

## ⚙️ Pengaturan Toko

Cari bagian `const CONFIG = {` di `index.html`:

```javascript
const CONFIG = {
  storeName: 'Selvina Cake',       // nama toko
  whatsapp:  '6281234567890',      // nomor WA owner (awali 62, bukan 0)
  ongkir:    5000,                 // ongkos kirim default
  freeOngkir: 150000,              // minimum belanja untuk gratis ongkir
  adminPass: 'selvina2024',        // PASSWORD OWNER — WAJIB GANTI!
  storageKey: 'selvinacake_v1',    // jangan diubah
};
```

---

## 🔐 Cara Login sebagai Owner

1. Klik ikon **⚙️** di pojok kanan atas header
2. Masukkan password: `selvina2024` (atau yang sudah kamu ganti)
3. Masuk ke **Dashboard Owner**

Di Dashboard Owner kamu bisa:
- Lihat semua pesanan yang masuk
- Update status pesanan (Menunggu → Diproses → Selesai)
- Lihat statistik (total pesanan, pendapatan, dll)
- **Export data ke Excel/CSV** (klik tombol Download)

---

## 💾 Data Pesanan Disimpan Di Mana?

Data pesanan disimpan di **localStorage browser** — artinya:

| Kondisi | Penjelasan |
|---------|-----------|
| ✅ Refresh halaman | Data tetap ada |
| ✅ Tutup browser, buka lagi | Data tetap ada |
| ❌ Ganti browser lain | Data tidak muncul |
| ❌ Private/Incognito mode | Data hilang setelah tutup |
| ❌ Hapus data browser | Data hilang |

**Saran:** Rajin klik **Export CSV** di panel Admin untuk backup data pesanan ke file Excel!

---

## 📊 Export Data ke Excel

1. Login sebagai owner (⚙️ → password)
2. Klik tombol **"Export Data Pesanan (CSV/Excel)"**
3. File CSV akan otomatis terdownload
4. Buka dengan **Microsoft Excel** atau **Google Sheets**

---

## 🔄 Cara Update/Upgrade di Masa Depan

Jika ada versi baru dikirimkan:
1. Backup dulu folder `images/` kamu
2. Ganti file `index.html` dengan yang baru
3. Masukkan kembali folder `images/`
4. Sesuaikan kembali data produk dan CONFIG

---

## 📞 Butuh Bantuan?

Hubungi melalui pesan atau tanyakan lagi ke Claude (AI) yang membuatkan sistem ini!

---
*Selvina Cake Ordering System v1.0 — Dibuat dengan ❤️*
