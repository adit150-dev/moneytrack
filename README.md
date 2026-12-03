# MoneyTrack

MoneyTrack adalah aplikasi pencatatan keuangan pribadi sederhana berbasis Android (Java + XML).

## Fitur aplikasi
- Dashboard menampilkan total saldo, pemasukan, dan pengeluaran.
- Menambahkan transaksi dengan keterangan, nominal rupiah, dan jenis transaksi.
- Validasi agar keterangan tidak kosong dan nominal harus berupa angka lebih dari nol.
- Riwayat transaksi ditampilkan setelah transaksi disimpan.
- Data transaksi disimpan secara lokal menggunakan `SharedPreferences` dalam format JSON, sehingga tetap tersedia setelah aplikasi ditutup dan dibuka kembali.
- Perpindahan halaman menggunakan `Intent` dan hasil halaman tambah transaksi dikirim kembali ke `MainActivity` menggunakan Activity Result API.

## Teknologi dan komponen Android
- Java untuk logika aplikasi.
- XML untuk tampilan.
- `TextView`, `EditText`, `Button`/`MaterialButton`, `Spinner`, `LinearLayout`, dan `ScrollView`.
- `Intent` untuk navigasi dan pengiriman data ant aktivitas.
- `Toast` dan `setError()` untuk umpan balik serta validasi input.
- `SharedPreferences` dan `org.json` untuk penyimpanan data lokal.

## Cara membuka project
1. Ekstrak ZIP ke folder yang mudah ditemukan.
2. Buka Android Studio, pilih **Open**, lalu pilih folder `MoneyTrack` (folder yang berisi `settings.gradle.kts`).
3. Pastikan Gradle JDK di Android Studio menggunakan JDK 17 atau lebih baru (JDK 21 juga dapat digunakan).
4. Tunggu proses Gradle Sync selesai. Android Studio mungkin perlu mengunduh Gradle dan Android SDK yang sesuai.
5. Jalankan aplikasi pada emulator atau perangkat Android.

## Pengujian manual yang disarankan
1. Buka aplikasi: saldo, pemasukan, dan pengeluaran awal harus Rp0.
2. Tekan **Tambah Transaksi**, lalu tekan Simpan tanpa mengisi keterangan: aplikasi harus menampilkan pesan validasi.
3. Isi keterangan tetapi kosongkan nominal: aplikasi harus meminta nominal.
4. Masukkan nominal 0: aplikasi harus menolak.
5. Simpan transaksi pemasukan, misalnya `Uang saku` sebesar `500000`: saldo dan pemasukan harus bertambah.
6. Simpan transaksi pengeluaran, misalnya `Makan` sebesar `75000`: pengeluaran bertambah dan saldo berkurang.
7. Tutup lalu buka kembali aplikasi: transaksi sebelumnya harus tetap tampil.
8. Coba tombol Batal: halaman tambah transaksi harus tertutup tanpa menyimpan data.

## Catatan tugas
Instruksi dosen meminta studi kasus sendiri dan penerapan materi sesi 1 sampai 5. Project ini menggunakan studi kasus pengelolaan keuangan pribadi. Komponen dan alur di atas dapat dijelaskan dalam video beserta source code. Cocokkan kembali istilah/topik sesi 1–5 dengan modul kuliah yang diberikan dosen agar penjelasan video mengikuti materi kelas secara persis.
