# Form Permintaan TPK PT SSI + Dashboard

Sistem ini terdiri dari tiga file yang bekerja bersama Google Spreadsheet dan Google Drive.

| File | Fungsi |
|---|---|
| `index.html` | Form permintaan Tanda Pengenal Karyawan (3 section) |
| `dashboard.html` | Dashboard history (Region/Pusat, Unit, Status Proses, Status Kirim) |
| `Code.gs` | Backend Google Apps Script: baca data master, simpan data form, simpan file ke Drive |

Alur kerjanya:

```
index.html ──POST──▶ Apps Script ──▶ sheet "Output" + folder Drive "TPK Upload"
     ▲                    │
     └──── GET master ────┘  (sheet "Master")
dashboard.html ──GET (tiap 10 detik)──▶ Apps Script ──▶ sheet "Output"
```

## Yang dibutuhkan

- Akun Google (Gmail atau Google Workspace) yang akan menjadi pemilik spreadsheet dan folder upload
- File `Data_Pegawai.xlsx` (kolom: Nama, NPP, Departemen, Unit, Lokasi)
- Tempat hosting untuk file HTML (lihat Langkah 6)

---

## Langkah 1. Buat Spreadsheet dan sheet Master

1. Buka https://sheets.google.com lalu buat **Spreadsheet baru**. Beri nama, misalnya `TPK SSI`.
2. Ganti nama sheet pertama menjadi **`Master`** (huruf besar M, tanpa spasi).
3. Buka `Data_Pegawai.xlsx`, salin semua isinya (termasuk baris judul), lalu tempel ke sheet `Master` mulai dari sel **A1**.
4. Pastikan baris 1 berisi judul dengan urutan kolom: `Nama | NPP | Departemen | Unit | Lokasi`.

> Urutan kolom harus sama dengan di atas, karena form membaca kolom berdasarkan urutan.

## Langkah 2. Pasang backend (Apps Script)

1. Di spreadsheet tadi, klik **Extensions > Apps Script**.
2. Hapus kode bawaan, lalu tempel seluruh isi `Code.gs`.
3. Klik ikon simpan, lalu beri nama project, misalnya `TPK Backend`.

## Langkah 3. Jalankan setup (membuat sheet Output)

1. Di editor Apps Script, pilih fungsi **`setup`** pada dropdown di atas editor.
2. Klik **Run**.
3. Saat muncul **Authorization required**, klik **Review permissions** dan pilih akun Google Anda.
4. Jika muncul peringatan "Google hasn't verified this app", klik **Advanced**, lalu **Go to TPK Backend (unsafe)**, lalu **Allow**. Peringatan ini normal karena script dibuat sendiri.
5. Kembali ke spreadsheet. Sekarang ada sheet baru **`Output`** dengan kolom:

| Kolom | Isi |
|---|---|
| Timestamp, Kode TPK | Waktu kirim dan kode permintaan (contoh `TPK-261127-K7M2`). Kode ini sama dengan yang tampil di ID card, layar sukses, dan dashboard |
| NPP Peminta, Nama Peminta/Pimpinan | Dari Section 1 |
| Departemen, Region, Unit | Dari Section 1 dan 2 (Region berisi `-` jika Pusat) |
| Jumlah, NPP Pegawai, Nama Pegawai, Lokasi | Dari Section 2. Jika lebih dari satu pegawai, daftarnya tampil ke bawah (satu pegawai per baris di dalam sel), urutannya sama di ketiga kolom |
| File Nitro, File Foto (RAR/ZIP) | Link file di Google Drive |
| **Proses** | Dropdown: Belum, Diproses, Selesai |
| **Kirim** | Dropdown: Belum, Dikirim, Diterima |

> Jika sheet `Output` sudah berisi data dari versi lama (NPP dan nama pegawai masih dipisah koma), jalankan juga fungsi **`rapikanOutput`** sekali. Fungsi ini mengubahnya menjadi satu pegawai per baris di dalam sel.

## Langkah 4. Deploy sebagai Web App

1. Di Apps Script, klik **Deploy > New deployment**.
2. Klik ikon roda gigi di samping "Select type", lalu pilih **Web app**.
3. Isi:
   - Description: `TPK v1`
   - Execute as: **Me**
   - Who has access: **Anyone**
4. Klik **Deploy**, lalu **salin Web app URL** (berakhiran `/exec`).

> Pilihan "Anyone" diperlukan agar form bisa dipakai tanpa login Google. Pilihan "Execute as: Me" membuat file upload tersimpan di Drive milik Anda.

## Langkah 5. Masukkan URL ke file HTML

Buka `index.html` dan `dashboard.html` dengan editor teks (Notepad, VS Code). Cari baris ini di bagian `<script>`:

```js
const API="GANTI_DENGAN_URL_WEB_APP";
```

Ganti dengan URL dari Langkah 4, misalnya:

```js
const API="https://script.google.com/macros/s/AKfycb.../exec";
```

Lakukan di **kedua** file, dengan URL yang sama, lalu simpan.

## Langkah 6. Hosting file HTML

Pilih salah satu:

- **Server atau hosting perusahaan:** unggah `index.html` dan `dashboard.html` ke folder web. Ini pilihan terbaik jika SSI punya server intranet.
- **GitHub Pages:** buat repository, unggah kedua file, lalu aktifkan Pages di Settings.
- **Netlify Drop:** buka https://app.netlify.com/drop dan seret kedua file ke halamannya.

Hasilnya dua alamat, misalnya `https://domain-anda/index.html` (untuk pegawai) dan `https://domain-anda/dashboard.html` (untuk admin).

## Langkah 7. Uji coba

1. Buka `index.html`. Tunggu beberapa detik agar data master termuat.
2. Isi Section 1 (NPP, nama, file Nitro, pilih Pusat atau Region), lalu klik **Selanjutnya**.
3. Di Section 2, pilih Region (jika ada), Unit, lalu NPP pegawai. Pastikan Nama dan Lokasi terisi otomatis. Coba tombol **+**.
4. Di Section 3, upload file `.zip` atau `.rar`, lalu klik **Selesai**.
5. Muncul kode permintaan TPK, sama dengan yang tampil di ID card. Cek sheet `Output` (ada baris baru dengan Proses dan Kirim "Belum") dan folder Drive **TPK Upload** (ada 2 file).
6. Buka `dashboard.html`. Baris tadi harus tampil.

## Langkah 8. Penggunaan harian (admin)

1. Pantau permintaan masuk lewat `dashboard.html` atau sheet `Output`.
2. Saat TPK sedang dikerjakan, ubah kolom **Proses** di sheet `Output` menjadi `Diproses`, lalu `Selesai` jika sudah jadi.
3. Saat TPK sudah dikirim, ubah kolom **Kirim** menjadi `Dikirim`, lalu `Diterima` jika sudah sampai.
4. Dashboard ikut berubah dalam waktu maksimal 10 detik, tanpa perlu refresh.

---

## Pencegahan permintaan ganda

Satu pegawai hanya boleh diajukan satu kali. Server mencocokkan **NPP Pegawai** dengan seluruh isi sheet `Output` (termasuk data lama yang dipisah koma).

- Saat menekan **Lanjut** di langkah 2, form langsung memberi tahu jika ada NPP yang sudah pernah diajukan, lengkap dengan nama, tanggal dan waktu pengajuan, serta Kode TPK sebelumnya. Baris pegawai tersebut diberi garis merah.
- Saat **Selesai**, server memeriksa lagi dan menolak seluruh permintaan jika masih ada NPP yang sama. Tidak ada baris baru di `Output` dan tidak ada file yang tersimpan di Drive.
- Satu permintaan yang berisi NPP yang sama dua kali juga ditolak.
- Jika pengajuan sebelumnya memang salah dan perlu diulang, hapus NPP pegawai itu dari baris lama di sheet `Output` (atau hapus barisnya), lalu pegawai tersebut bisa diajukan lagi.

## Memperbarui data master

Edit langsung sheet `Master` (tambah, hapus, atau ubah pegawai). Form membaca data terbaru setiap kali halaman dibuka. Pastikan urutan kolom dan baris judul tidak berubah.

## Mengubah kode backend

Setelah mengedit `Code.gs`, perubahan **tidak otomatis aktif**. Lakukan:

1. **Deploy > Manage deployments**
2. Klik ikon pensil pada deployment yang ada
3. Pada Version, pilih **New version**, lalu **Deploy**

URL tidak berubah, jadi file HTML tidak perlu diedit lagi. Jangan memakai "New deployment" karena akan menghasilkan URL baru.

## Pemecahan masalah

| Gejala | Penyebab dan solusi |
|---|---|
| "Data master belum termuat" | URL salah, deployment belum "Anyone", atau sheet `Master` belum ada. Cek Langkah 1, 4, 5 |
| Pilihan Region atau Unit kosong | Isi sheet `Master` tidak sesuai urutan kolom atau tidak ada baris judul |
| "Gagal mengirim" | Cek izin (Langkah 3), file lebih dari 15 MB, atau deployment belum diperbarui (lihat "Mengubah kode backend") |
| Dashboard "Gagal memuat data" | URL salah, atau sheet `Output` belum dibuat (jalankan `setup`) |
| Error `Cannot read properties of null` di Apps Script | Nama sheet harus persis `Master` dan `Output` |
| Dropdown Proses atau Kirim tidak ada | Jalankan ulang fungsi `setup` |
| Link file di sheet tidak bisa dibuka orang lain | File ada di Drive pemilik. Bagikan folder **TPK Upload** ke admin yang perlu melihat |

## Catatan keamanan dan batasan

- Dashboard dan form tidak memakai login. Siapa pun yang tahu URL-nya bisa membuka. Jika perlu, taruh kedua halaman di jaringan internal atau di belakang login perusahaan.
- Dashboard hanya menampilkan data ringkas (tanpa link file dan tanpa daftar NPP pegawai).
- Ukuran tiap file upload dibatasi 15 MB. Untuk file lebih besar, ubah batas di `index.html` (angka `15e6`), tetapi Apps Script punya batas ukuran kiriman sekitar 50 MB.
- Departemen "Cash Management Operation Control Department" diperlakukan sebagai **Pusat**.
- "Realtime" pada dashboard berarti pembaruan otomatis tiap 10 detik. Ubah angka `10000` di `dashboard.html` bila ingin lebih cepat atau lambat.
- Apps Script punya kuota harian (pembuatan file Drive dan jumlah eksekusi). Untuk penggunaan satu perusahaan biasanya cukup.
