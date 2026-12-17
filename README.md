# Tools Klaim File Peserta

Website form klaim bonus dengan GitHub Pages sebagai frontend, Google Sheets sebagai database, dan Google Apps Script untuk menyimpan feedback serta mengirim file melalui email sebagai attachment.

## Isi folder
- `index.html` — website responsif, form peserta, dan panel pengaturan admin.
- `Code.gs` — backend Google Apps Script.

## 1. Siapkan Google Sheets dan Apps Script
1. Buat Google Spreadsheet baru, misalnya `Database Klaim Bonus`.
2. Dari spreadsheet, buka **Extensions → Apps Script**.
3. Hapus kode awal, lalu salin seluruh isi `Code.gs` ke editor Apps Script. Simpan.
4. Buka **Project Settings → Script Properties → Add script property**.
5. Tambahkan properti:
   - `ADMIN_PASSWORD` = password rahasia yang akan dipakai di panel admin.
6. Kembali ke editor, pilih fungsi `doGet` lalu jalankan sekali dan berikan izin akses yang diminta. Jika diminta, jalankan `getConfig` untuk memeriksa akses.
7. Klik **Deploy → New deployment → Web app**.
8. Pilih **Execute as: Me**. Untuk **Who has access**, pilih opsi yang memungkinkan peserta mengakses tanpa login (umumnya `Anyone`). Kebijakan akun Google Workspace bisa membatasi pilihan ini.
9. Klik Deploy dan salin URL Web App yang berakhiran `/exec`.

## 2. Hubungkan website
1. Buka `index.html`.
2. Cari baris:
   ```js
   const API_URL = 'PASTE_APPS_SCRIPT_WEB_APP_URL_HERE';
   ```
3. Ganti teks placeholder dengan URL Web App hasil deploy, tetap diapit tanda kutip.
4. Simpan perubahan.

## 3. Publikasikan ke GitHub Pages
1. Buat repository GitHub baru, misalnya `klaim-file-peserta`.
2. Upload `index.html` ke root repository. README boleh ikut di-upload; `Code.gs` hanya perlu dipasang di Apps Script.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu Save.
5. Tunggu sampai URL GitHub Pages aktif.

## 4. Atur event dan file bonus
1. Upload file bonus ke Google Drive milik akun yang sama dengan akun pemilik Apps Script (atau pastikan akun tersebut punya akses).
2. Ambil File ID dari URL Google Drive. Contoh URL `https://drive.google.com/file/d/FILE_ID/view` — salin bagian `FILE_ID`.
3. Buka website, klik **Pengaturan admin**.
4. Masukkan password admin dan ubah nama event, judul/deskripsi, pertanyaan, nama file, keterangan, serta File ID.
5. Klik **Simpan pengaturan**.

## 5. Uji sebelum dibagikan
- Isi form dengan email yang bisa kamu akses.
- Pastikan respons masuk ke tab `Responses` di spreadsheet.
- Pastikan email bonus diterima dan attachment bisa dibuka.
- Coba password admin salah dan benar.
- Coba submit dengan kolom kosong.

## Catatan penting
- Email dikirim dari akun Google yang memiliki Apps Script. Kuota pengiriman Gmail/Apps Script berlaku dan bergantung pada jenis akun Google.
- Lampiran email tunduk pada batas ukuran attachment Gmail. Untuk file besar, sebaiknya ubah metode pengiriman menjadi tautan download Drive.
- Jangan membagikan password admin. Jangan menyimpan password di `index.html`; password hanya diperiksa di Apps Script.
- Deploy ulang Apps Script sebagai versi baru setelah mengubah `Code.gs` (**Deploy → Manage deployments → Edit → New version**).
- Website ini belum memiliki verifikasi OTP WhatsApp/email atau proteksi CAPTCHA. Untuk distribusi publik berskala besar, tambahkan anti-spam dan pembatasan klaim.
- Apps Script yang dipublikasikan sebagai `Anyone` akan menerima kiriman publik. Pastikan spreadsheet dan file Drive tidak dibagikan publik.
