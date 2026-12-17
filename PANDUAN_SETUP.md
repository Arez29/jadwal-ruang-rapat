# Panduan Menghubungkan Dashboard ke Google Form

Dashboard ini mengambil data langsung dari Google Sheet yang menampung hasil inputan **Google Form** pengguna.

## 1. Struktur Pertanyaan Google Form yang Disarankan

Buat Google Form dengan pertanyaan berikut (atau jalankan fungsi `buatGoogleFormOtomatis` di `google-apps-script/Code.gs` untuk membuatnya otomatis dalam 1 klik):

1. **Ruang Rapat** *(Dropdown / Pilihan Ganda)*:
   - `R.R. GOVERNANCE`
   - `RISK ROOM`
   - `TRANSFORMASI ROOM`
   - `COBIT ROOM`
   - `OPTIMUS ROOM`
2. **Tanggal Rapat** *(Date / Tanggal)*
3. **Waktu Mulai** *(Time / Waktu)*
4. **Waktu Selesai** *(Time / Waktu)*
5. **Kegiatan** *(Short Answer / Jawaban Singkat)*
6. **Unit** *(Short Answer / Jawaban Singkat)*

> **Catatan:** Jika Anda menambahkan kolom **Status** (misalnya diisi `Batal` atau `Ditolak` oleh admin di Google Sheet), baris tersebut otomatis tidak akan ditampilkan di dashboard.

---

## 2. Menghubungkan ke Google Sheet (Pilih Salah Satu Cara)

### Cara A: Via Google Apps Script Web App *(Paling Direkomendasikan)*
Cocok untuk lingkungan internal kantor/Kemenkeu karena Google Sheet **tidak perlu dibuat publik**.

1. Buka Google Form Anda -> tab **Responses (Jawaban)** -> klik ikon **Link to Sheets** (Spreadsheet hijau).
2. Di Google Sheet tersebut, klik menu **Extensions (Ekstensi)** -> **Apps Script**.
3. Hapus kode bawaan, lalu salin-tempel isi file [Code.gs](google-apps-script/Code.gs).
4. Klik **Save**, lalu klik **Deploy** -> **New deployment**.
5. Pilih tipe **Web app**:
   - **Execute as**: `Me`
   - **Who has access**: `Anyone` (atau `Anyone within ...` jika dashboard dibuka dengan akun kantor yang sama).
6. Salin **Web App URL** (berakhiran `/exec`).
7. Buka dashboard (`index.html`), klik **Pengaturan** di pojok kanan atas -> pilih **Google Apps Script Web App URL** -> tempel URL tersebut -> klik **Simpan & Terapkan**.

---

### Cara B: Via Publish to Web (CSV) *(Tanpa Apps Script)*
Cocok jika Google Sheet diperbolehkan untuk dipublikasikan sebagai CSV.

1. Di Google Sheet hasil Google Form, klik **File** -> **Share (Bagikan)** -> **Publish to web (Publikasikan ke web)**.
2. Pilih tab **Form Responses 1**, lalu ubah format dari *Web page* menjadi **Comma-separated values (.csv)**.
3. Klik **Publish** dan salin URL CSV-nya.
4. Di dashboard, klik **Pengaturan** -> pilih **Google Sheet Published CSV URL** -> tempel URL -> **Simpan & Terapkan**.

---

## 3. Tips Penggunaan di Layar TV / Lobby

- Klik tombol **Mode TV** di pojok kanan atas untuk menyembunyikan seluruh tombol kontrol dan masuk ke mode layar penuh (`ESC` untuk keluar).
- Anda juga dapat membuka dashboard langsung dengan parameter URL:
  - `index.html?demo=1` -> melihat contoh tampilan jadwal terisi.
  - `index.html?tv=1` -> langsung masuk tampilan bersih tanpa toolbar.
  - `index.html?api=URL_APPS_SCRIPT` -> langsung terhubung ke API tanpa perlu setting manual per perangkat.
