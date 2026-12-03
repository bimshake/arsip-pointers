# Arsip Pointers Pimpinan

Dasbor penelusuran pokok arahan pimpinan Kemenkes, dikelola Perpustakaan Kemenkes
(Biro Komunikasi dan Informasi Publik). Situs statis: tanpa server, tanpa build.

## Isi folder
| File | Fungsi |
|---|---|
| `index.html` | Halaman dasbor (tampilan, filter, grafik, detail) |
| `data.js` / `data.json` | Data pointers berstatus Final (data.js yang dipakai halaman) |
| `vendor/chart.umd.min.js` | Chart.js 4.4.1 (lisensi MIT), disimpan lokal |
| `assets/` | Tempat logo resmi (`logo-kemenkes.png`) |

## Deploy ke GitHub Pages
1. Buat repositori publik baru, misalnya `arsip-pointers`.
2. Unggah seluruh isi folder ini (Add file → Upload files), lalu Commit.
3. Settings → Pages → Source: *Deploy from a branch* → Branch `main`, folder `/ (root)` → Save.
4. Tunggu 1–2 menit. Alamatnya: `https://<username>.github.io/arsip-pointers/`

## Menyisipkan ke situs Kemenkes
Tambahkan `?embed=1` agar header dan footer disembunyikan:
```html
<iframe src="https://<username>.github.io/arsip-pointers/?embed=1"
        style="width:100%;height:1800px;border:0" title="Arsip Pointers Pimpinan"></iframe>
```
Tim pengelola situs juga bisa langsung menyalin folder ini ke server kemkes.go.id.

## Memperbarui data
- **Sekarang:** ganti isi `data.js` (format sama dengan yang ada), lalu unggah ulang.
- **Nanti (Google Sheets):** terbitkan tab "Publik" sebagai CSV (File → Bagikan → Publikasikan ke web),
  lalu isi `SHEET_CSV_URL` di bagian KONFIGURASI pada `index.html`. Header kolom mengikuti
  `master_pointers.csv`. Hanya baris berstatus Final yang tampil.

## Tautan langsung
Setiap kegiatan punya tautan sendiri: `.../#PTR-46311-01-017`.
