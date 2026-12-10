# UT ScanDoc — prototipe Android (PWA-ready)

## Menjalankan
1. Ekstrak folder ini.
2. Hosting `index.html` pada HTTPS (misalnya GitHub Pages) atau jalankan melalui server lokal.
3. Buka alamatnya di Chrome Android.
4. Pilih **Tambahkan ke layar utama** dari menu Chrome agar mudah dibuka seperti aplikasi.

## Fitur versi awal
- Ambil gambar dengan kamera belakang atau pilih dari galeri.
- Crop manual dengan menggeser batas potong.
- Putar gambar.
- Mode warna, warna diperjelas, grayscale, hitam putih.
- Pengaturan kecerahan dan kontras.
- Ekspor satu halaman menjadi JPG atau PDF.

## Catatan
- Ini prototipe web/PWA, bukan APK native.
- Memerlukan koneksi internet saat pertama kali memuat pustaka CropperJS dan jsPDF dari CDN.
- Pemrosesan gambar berlangsung di browser perangkat; gambar tidak dikirim ke server oleh aplikasi ini.
- Versi ini belum memiliki deteksi tepi otomatis, koreksi perspektif empat titik, penghilangan bayangan/noise tingkat lanjut, dan PDF multi-halaman.
- Untuk penggunaan rutin, selanjutnya kita dapat membuat versi offline-first dan/atau APK Android.
