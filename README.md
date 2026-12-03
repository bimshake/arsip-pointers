# Arsip Pointers Pimpinan

Katalog bahan pimpinan (pointers, brief, dan bahan paparan) Biro Komunikasi dan Informasi Publik, Kementerian Kesehatan RI.
Dikelola oleh Tim Kerja Pengelolaan Perpustakaan bersama Tim Kerja Hubungan Media dan Kelembagaan.

Situs: https://bimshake.github.io/arsip-pointers/

## Isi folder

| File | Fungsi |
|---|---|
| `index.html` | Halaman dasbor (tampilan, filter, grafik, detail) |
| `data.js` | Data katalog. Dibuat dari skrip, jangan diedit manual bila memakai skrip |
| `data.json` | Data yang sama dalam format JSON |
| `assets/logo-kemenkes.png` | Logo Kemenkes |
| `vendor/chart.umd.min.js` | Pustaka grafik Chart.js 4.4.1 (disimpan lokal) |

## Dokumen asli

Dokumen asli ada di folder Google Drive "Backend Arsip Pointers", disusun per tahun lalu per kegiatan:

```
Backend Arsip Pointers/
  2026/
    2026-08-04_Media Briefing Capaian CKG/
      V5_04082026_Media Briefing.docx
      V3_04082026_Media Briefing (Paparan).pptx
```

Aturan penamaan file: `V[versi]_[DDMMYYYY]_[Nama kegiatan singkat].[ekstensi]`.
Revisi diunggah sebagai versi baru (V2, V3), tidak menimpa versi lama.

## Menambah kegiatan baru

1. Buat folder kegiatan di Drive: `YYYY-MM-DD_Nama Kegiatan`, lalu unggah dokumennya.
2. Isi baris baru di spreadsheet sesuai Panduan Pengisian.
3. Tambahkan data kegiatan ke `data.js` (atau minta Claude memperbaruinya dari spreadsheet), lalu unggah ke repositori ini.
4. Situs diperbarui otomatis sekitar 1 menit setelah unggah.

## Memasang di situs Kemenkes (mode sematan)

Dasbor bisa ditampilkan di dalam halaman situs lain dengan kode iframe. Tambahkan `?embed=1` di akhir alamat
agar menu navigasi disembunyikan; logo dan kredit tetap tampil.

```html
<iframe src="https://bimshake.github.io/arsip-pointers/?embed=1"
        style="width:100%;height:1600px;border:0" title="Arsip Pointers Pimpinan"></iframe>
```

Alternatif: tim web menyalin seluruh isi repositori ini ke server situs Kemenkes.

## Tautan langsung

- Detail satu kegiatan: `.../arsip-pointers/#PTR-46238-01-011`
- Ketentuan penggunaan: `.../arsip-pointers/#ketentuan`
