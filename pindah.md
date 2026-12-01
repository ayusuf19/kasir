# Memindahkan Kasir UMKM ke Tablet

Aplikasi ini terdiri dari beberapa berkas yang saling terhubung. Pindahkan **seluruh folder proyek**, bukan hanya `index.html`. Data transaksi tersimpan di browser komputer, jadi data itu tidak ikut tersalin bersama folder aplikasi.

## 1. Siapkan salinan aplikasi dan data

1. Di komputer, buka aplikasi Kasir UMKM lalu pilih **Atur → Data → Backup JSON**.
2. Simpan file backup tersebut. File ini berisi data toko, produk, transaksi, kasir, dan PIN; simpan dengan aman dan jangan dibagikan.
3. Buat ZIP dari seluruh folder `kasir-umkm-main`, lalu salin ZIP dan file backup ke tablet menggunakan kabel USB, AirDrop, atau penyimpanan file pribadi.
4. Di tablet, ekstrak ZIP ke folder biasa, misalnya `Download/kasir-umkm`. Jangan menjalankan aplikasi langsung dari dalam ZIP.

## 2. Android: jalankan lokal dengan Termux

Cara ini menjalankan server hanya di tablet itu sendiri. Aplikasi tetap dapat dipakai tanpa hosting dan alamatnya hanya dapat dibuka dari tablet tersebut.

1. Pasang Termux dari sumber resmi Termux, lalu buka aplikasinya.
2. Jalankan perintah berikut satu per satu:

   ```sh
   pkg update
   pkg install python
   termux-setup-storage
   ```

   Izinkan akses berkas saat diminta.

3. Masuk ke folder aplikasi. Sesuaikan nama folder jika berbeda:

   ```sh
   cd ~/storage/shared/Download/kasir-umkm
   ```

4. Jalankan server lokal:

   ```sh
   python -m http.server 8000 --bind 127.0.0.1
   ```

   Biarkan Termux tetap berjalan saat pertama kali membuka aplikasi.

5. Di Chrome pada tablet, buka:

   ```text
   http://127.0.0.1:8000/index.html
   ```

6. Untuk memasang ikon aplikasi, buka menu Chrome (⋮), lalu pilih **Instal aplikasi** atau **Tambahkan ke layar utama** jika tersedia.
7. Untuk membawa data dari komputer, masuk sebagai admin, pilih **Atur → Data → Pulihkan JSON**, lalu pilih file backup. Setelah pemulihan, masuk lagi dengan PIN dari data backup.
8. Uji aplikasi sekali saat server berjalan. Setelah itu, coba mode pesawat dari ikon aplikasi untuk memastikan asetnya sudah tersimpan offline. Jangan hapus data situs/browser karena data kasir tersimpan di penyimpanan browser tablet.

Gunakan alamat dan port yang sama (`127.0.0.1:8000`) setiap kali. Jika alamat atau port berubah, browser menganggapnya sebagai lokasi aplikasi berbeda dan datanya tidak akan terlihat di sana. Untuk memperbarui berkas aplikasi, jalankan lagi server lokal, salin berkas baru ke folder tersebut, lalu buka ulang aplikasi.

## 3. iPad

Pindahkan ZIP melalui AirDrop atau aplikasi Files, lalu ekstrak foldernya. Membuka `index.html` langsung dari Files mungkin dapat menampilkan halaman, tetapi alamat `file://` tidak mendukung instalasi PWA/offline dengan andal.

Untuk memasang aplikasi dan memakai cache offline di iPad, sajikan berkas melalui HTTPS (misalnya hosting statis) atau gunakan aplikasi server lokal yang menyediakan alamat localhost. Buka alamat tersebut di Safari, tambahkan ke Layar Utama bila tersedia, dan buka sekali sebelum mencoba mode pesawat. Data kasir tetap tersimpan di browser/perangkat yang digunakan dan tidak otomatis tersinkron ke komputer.

## Catatan data

- Backup komputer dan pulihkan di tablet untuk memindahkan transaksi serta pengaturan. Jangan memilih **Hapus semua data** jika ingin mempertahankan data.
- Data baru di tablet dan komputer terpisah. Buat backup berkala dari perangkat yang sedang dipakai.
- PIN bawaan hanya berlaku jika memulai dari data contoh baru: **Admin / 1234**. Setelah pemulihan, gunakan PIN yang tersimpan di backup.
