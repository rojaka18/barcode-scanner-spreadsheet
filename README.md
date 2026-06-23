# Barcode Scanner → Spreadsheet

Aplikasi web sederhana untuk memindai barcode/QR lewat kamera, mencatat hasilnya otomatis dengan timestamp, dan mengekspor atau menyinkronkannya ke spreadsheet.

🔗 **Demo langsung (setelah GitHub Pages aktif):**
`https://<username-github-kamu>.github.io/<nama-repo>/`

## Fitur

- Scan barcode/QR lewat kamera (depan/belakang) menggunakan [html5-qrcode](https://github.com/mebjas/html5-qrcode)
- Input manual / kompatibel dengan scanner USB fisik
- Tabel hasil scan: `Timestamp | Hasil Barcode`
- Cegah duplikat saat barcode yang sama ke-scan ulang dalam waktu singkat
- Unduh hasil sebagai **Excel (.xlsx)** atau **CSV**
- Auto-sync setiap scan baru ke **Google Sheets** lewat Google Apps Script (opsional)
- 100% jalan di browser — tidak ada server/backend yang perlu di-host

## Cara Pakai

1. Buka `index.html` (atau link GitHub Pages di atas) lewat browser yang mendukung akses kamera (Chrome/Safari versi terbaru).
2. Klik **Mulai Scan**, izinkan akses kamera.
3. Setiap barcode yang terbaca otomatis masuk ke tabel.
4. Unduh hasil lewat tombol **Unduh Excel** / **Unduh CSV**, atau aktifkan sinkronisasi ke Google Sheets (lihat di bawah).

## Setup Sinkronisasi ke Google Sheets (opsional)

1. Buat spreadsheet baru di Google Sheets, beri header baris 1: `Timestamp` | `Hasil Barcode`.
2. Di spreadsheet itu: **Extensions → Apps Script**, lalu ganti kode default dengan:

   ```javascript
   function doPost(e) {
     const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
     const data = JSON.parse(e.postData.contents);
     if (Array.isArray(data)) {
       data.forEach(r => sheet.appendRow([r.timestamp, r.code]));
     } else {
       sheet.appendRow([data.timestamp, data.code]);
     }
     return ContentService.createTextOutput("ok");
   }
   ```

3. **Deploy → New deployment → Web app**
   - Execute as: `Me`
   - Who has access: `Anyone`
4. Copy URL hasil deploy (`https://script.google.com/macros/s/.../exec`).
5. Tempel URL itu ke kolom "Sinkron ke Google Sheets" di app, klik **Tes**, lalu centang **Auto-kirim tiap scan baru**.

> Catatan: URL Apps Script harus diisi ulang setiap kali membuka app (tidak disimpan permanen di browser demi privasi).

## Teknologi

- [html5-qrcode](https://github.com/mebjas/html5-qrcode) — pemindaian barcode/QR via kamera
- [SheetJS (xlsx)](https://github.com/SheetJS/sheetjs) — ekspor ke file Excel
- Vanilla HTML/CSS/JS, tanpa framework, tanpa build step

## Lisensi

MIT — bebas dipakai dan dimodifikasi.
