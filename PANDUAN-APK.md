# Lembar V9 sebagai aplikasi Android (APK)

APK dibuat otomatis oleh GitHub dari `index.html` yang sama. Jadi Anda tetap
mengedit `index.html` di VS Code seperti biasa. Setiap kali `index.html` dikirim
ke GitHub, GitHub membuatkan APK baru dalam kira-kira 5 sampai 8 menit.

## A. Sekali saja: memasukkan file APK ke repo `ut-scandoc`

Isi paket ini (taruh di folder utama repo, sejajar dengan `index.html`):

| File / folder | Gunanya |
|---|---|
| `index.html` | Aplikasi Lembar V9 (ganti yang lama) |
| `.github/workflows/buat-apk.yml` | "Resep" agar GitHub membuat APK otomatis |
| `package.json`, `package-lock.json`, `capacitor.config.json` | Pengaturan pembungkus Android (Capacitor) |
| `assets/` | Ikon dan layar pembuka aplikasi |
| `kunci/lembar.keystore` | Tanda tangan APK, supaya APK baru bisa menimpa yang lama tanpa hapus aplikasi |
| `.gitignore` | Supaya folder sementara tidak ikut terkirim |

Cara termudah lewat VS Code:
1. Ekstrak `lembar-apk.zip` ke folder repo `ut-scandoc` di komputer (timpa `index.html`).
   Pastikan folder `.github` ikut tersalin (di Windows, folder berawalan titik kadang tersembunyi;
   nyalakan View > Hidden items di File Explorer).
2. Di VS Code buka tab **Source Control** (Ctrl+Shift+G), tulis pesan misalnya `Lembar V9 + APK`,
   klik **Commit**, lalu **Sync Changes / Push**.

Kalau lewat situs GitHub: buka repo, **Add file > Upload files**, seret semua isi folder hasil ekstrak
(termasuk folder `.github`, `assets`, `kunci`), lalu **Commit changes**.

## B. Mengambil APK

1. Buka repo di GitHub, tab **Actions**. Tunggu proses "Buat APK Lembar" bercentang hijau.
2. Buka halaman **Releases** (kanan halaman utama repo), pilih rilis paling atas, unduh **Lembar.apk**.
   Alamat tetap untuk APK terbaru:
   `https://github.com/HARYONOUT/ut-scandoc/releases/latest/download/Lembar.apk`
   (buka alamat ini langsung dari Chrome di HP).

## C. Memasang APK di HP Android

1. Unduh `Lembar.apk` di HP (lewat alamat di atas), lalu ketuk file-nya di notifikasi unduhan atau aplikasi **File**.
2. Muncul peringatan "Demi keamanan, ponsel Anda tidak diizinkan menginstal aplikasi tak dikenal dari sumber ini".
   Ketuk **Setelan**, nyalakan **Izinkan dari sumber ini** (untuk Chrome atau aplikasi File), lalu kembali.
3. Ketuk **Instal**. Jika Google Play Protect bertanya, pilih **Instal saja / Tetap instal**
   (wajar, karena aplikasi ini tidak berasal dari Play Store).
4. Ikon **Lembar** (biru-kuning) muncul di layar HP.

Update berikutnya: unduh `Lembar.apk` terbaru lalu pasang lagi. Aplikasi lama tertimpa otomatis.

## Bedanya versi APK

- Kamera: tombol Foto membuka kamera HP langsung dengan resolusi penuh.
- Simpan PDF/JPG: file masuk ke folder **Documents/Lembar** di HP, dan ada tombol **Bagikan** untuk mengirim ke WhatsApp, Drive, dan lainnya.
- Tombol **Kembali** di HP: dari layar edit kembali ke layar potong, dari layar potong membatalkan.
- Berjalan tanpa internet (huruf sudah tertanam di `index.html`).

## Kalau proses di tab Actions berwarna merah

Klik proses yang merah, salin pesan error di langkah yang gagal, lalu kirim ke Claude.
