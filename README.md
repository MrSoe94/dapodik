# Dapodik Web Service Explorer

Aplikasi web untuk menarik dan mengeksplorasi data dari **Web Service Dapodik** lokal: siswa, GTK, rombongan belajar, profil sekolah, dan pengguna.

Tersedia dalam dua versi:

| File | Kegunaan |
|------|----------|
| `index.html` | Versi statis — untuk **GitHub Pages** / hosting gratis |
| `Webservice Dapodik.php` | Versi PHP — untuk server lokal (`php -S`) |

---

## Fitur

- Tarik semua endpoint sekaligus (Dashboard, Siswa, GTK, Rombel, Sekolah, Pengguna)
- Dashboard statistik: per rombel, per kelas, agama
- Pencarian data & export **CSV** / **XLSX**
- Bridge lokal untuk akses dari hosting online (GitHub Pages, dll.)
- Konfigurasi tersimpan otomatis di browser (`localStorage`)

---

## Deploy ke GitHub Pages

### 1. Buat repository GitHub

1. Login ke [github.com](https://github.com)
2. Klik **New repository**
3. Isi nama repo, misalnya: `dapodik-explorer`
4. Pilih **Public**
5. Klik **Create repository**

### 2. Upload file

Upload file berikut ke **root** repository:

```
index.html
.nojekyll
README.md
```

> File `.nojekyll` mencegah GitHub memproses situs dengan Jekyll sehingga `index.html` langsung terbaca.

**Via Git (disarankan):**

```bash
cd "d:\Aplikasi Buatanku\DAPODIK"
git init
git add index.html .nojekyll README.md
git commit -m "Deploy Dapodik Web Service Explorer ke GitHub Pages"
git branch -M main
git remote add origin https://github.com/USERNAME/dapodik-explorer.git
git push -u origin main
```

Ganti `USERNAME` dan `dapodik-explorer` sesuai repo Anda.

### 3. Aktifkan GitHub Pages

1. Buka repo → **Settings** → **Pages**
2. **Source**: Deploy from a branch
3. **Branch**: `main` → folder `/ (root)` → **Save**
4. Tunggu 1–2 menit

Situs akan tersedia di:

```
https://USERNAME.github.io/dapodik-explorer/
```

---

## Cara pakai (pengguna akhir)

### Persiapan sekali (wajib untuk GitHub Pages)

1. **Jalankan Dapodik** di komputer
2. Buka aplikasi online → klik **Download File Bridge Lokal**
3. Simpan sebagai `bridge.html` ke folder:

   ```
   C:\Program Files (x86)\Dapodik\dataweb\apps\web\files\dapo
   ```

4. Buat folder `dapo` jika belum ada (butuh akses Administrator)
5. Di Dapodik: **Pengaturan → Web Service** → daftarkan aplikasi → salin **Token**

### Tarik data

1. Buka halaman GitHub Pages di browser (**komputer yang sama** dengan Dapodik)
2. Isi **IP** (`localhost`), **Port** (`5774`), **NPSN**, dan **Token**
3. Klik **Tarik Semua Data**
4. Lihat dashboard & export data sesuai kebutuhan

---

## Alur koneksi

```
GitHub Pages (HTTPS)
       ↓
  Browser pengguna
       ↓  postMessage
  bridge.html (di folder Dapodik)
       ↓  fetch same-origin
  localhost:5774/WebService/...
```

Browser tidak bisa langsung memanggil Dapodik karena **CORS**. File `bridge.html` berfungsi sebagai jembatan di komputer lokal.

---

## Menjalankan versi PHP (lokal)

```bash
cd "d:\Aplikasi Buatanku\DAPODIK"
php -S localhost:8008
```

Buka: **http://localhost:8008/**

Versi PHP memiliki fallback server-side (`curl`) jika JavaScript tidak aktif.

---

## Troubleshooting

| Masalah | Solusi |
|---------|--------|
| Gagal tarik data dari GitHub Pages | Pasang `bridge.html` versi terbaru, pastikan Dapodik berjalan |
| Bridge tidak terdeteksi | Ganti file bridge lama, refresh halaman, cek IP/port |
| HTTP 401 / 403 | Periksa Token Web Service di Pengaturan Dapodik |
| Data kosong | Periksa NPSN, pastikan Web Service aktif |
| Mixed content (HTTPS → HTTP) | Gunakan Chrome/Edge; akses dari komputer yang sama dengan Dapodik |

---

## Struktur file

```
DAPODIK/
├── index.html              ← Deploy ke GitHub Pages
├── .nojekyll               ← Wajib untuk GitHub Pages
├── README.md
├── bridge.html             ← Referensi (unduh dari aplikasi untuk versi terbaru)
├── index.php               ← Entry point PHP lokal
└── Webservice Dapodik.php  ← Versi PHP lengkap
```

---

## Lisensi

Gunakan secara bebas untuk keperluan pendidikan dan administrasi sekolah.
