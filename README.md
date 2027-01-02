# Catatan Uang

Aplikasi Android untuk mencatat pengeluaran harian, dibuat dengan Kotlin dan Jetpack Compose untuk pemakaian pribadi.

## Fitur

- Total pengeluaran hari ini, kemarin, bulan ini, dan bulan lalu, dengan persentase naik atau turun
- Diagram batang 7 hari terakhir serta 6 atau 12 bulan
- Diagram lingkaran pengeluaran per keterangan
- Cek pengeluaran pada tanggal tertentu
- Riwayat per bulan dengan pencarian keterangan
- Salin semua catatan untuk ditempel ke Google Sheets
- Latar dahan sakura merah di atas hitam

Catatan disimpan di HP. Aplikasi tidak meminta izin internet.

## Isi repository

| File | Isi |
|---|---|
| `proyek.zip` | Kode aplikasi |
| `.github/workflows/build-apk.yml` | Perintah untuk merakit APK di GitHub Actions |
| `README.md` | Dokumen ini |

## Merakit APK

1. Unggah `proyek.zip` lewat **Add file > Upload files**, lalu **Commit changes**. Nama file harus persis `proyek.zip`.
2. Buka tab **Actions** dan tunggu proses **Rakit APK** sampai centang hijau.
3. Klik proses itu, lalu unduh **CatatanUang** di bagian **Artifacts**.
4. Ekstrak file unduhan. Hasilnya `app-debug.apk`.

## Memasang di HP (Ubuntu + ADB)

Butuh Android 8 atau lebih baru.

1. Pasang ADB (cukup sekali):

   ```bash
   sudo apt update
   sudo apt install adb
   ```

2. Di HP, aktifkan **Opsi pengembang** dengan mengetuk **Versi MIUI/OS** (atau **Nomor bentukan**) 7 kali.
3. Nyalakan **USB debugging**. Di Xiaomi, nyalakan juga **Instal via USB**.
4. Sambungkan HP dengan kabel USB, lalu cek:

   ```bash
   adb devices
   ```

   Pilih **Izinkan** di HP sampai statusnya `device`.

5. Pasang aplikasinya:

   ```bash
   adb install -r ~/Downloads/app-debug.apk
   ```

6. Setelah selesai, matikan lagi **USB debugging**.

## Memperbarui aplikasi

Ulangi langkah merakit dengan `proyek.zip` yang baru, lalu pasang dengan `adb install -r`. Opsi `-r` menimpa aplikasi lama sehingga catatan tetap ada.

## Kalau ada masalah

| Pesan | Solusi |
|---|---|
| `no permissions` | `sudo apt install android-sdk-platform-tools-common`, lalu colok ulang |
| `unauthorized` | Buka kunci HP, pilih **Izinkan** |
| Daftar perangkat kosong | Cek USB debugging, pilih mode **Transfer file**, atau ganti kabel |
| `INSTALL_FAILED_USER_RESTRICTED` | Nyalakan **Instal via USB**, lalu ketuk **Instal** di HP |
| Silang merah di Actions | Buka langkah yang merah dan baca pesan error-nya |

## Catatan penting

- Menghapus aplikasi ikut menghapus semua catatan. Cadangkan sesekali lewat **Riwayat > Salin untuk Google Sheets**.
- `proyek.zip` berisi kunci untuk menandatangani APK. Simpan repository ini sebagai **Private**.
