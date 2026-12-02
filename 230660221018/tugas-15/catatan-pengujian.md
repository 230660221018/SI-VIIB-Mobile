# Catatan Pengujian SIPORA

## 1. Informasi Pengujian

| Bagian | Isi |
|:-------|:----|
| Nama aplikasi | SIPORA (Sistem Informasi Pengajuan Surat Observasi dan Riset Akademik) |
| Versi atau commit yang diuji | `1.0.0-rc.1` (sesuaikan dengan versi pada `pubspec.yaml`) |
| Tanggal pengujian | [Isi sesuai tanggal pengujian] |
| Target pengujian | [Isi sesuai perangkat atau platform yang benar-benar digunakan] |
| Versi Flutter dan Dart | [Isi berdasarkan hasil `flutter --version` dan `dart --version`] |

Pengujian dilakukan untuk mengetahui apakah fitur-fitur utama aplikasi SIPORA telah berjalan sesuai dengan kebutuhan. Pengujian mencakup proses pengelolaan data pengajuan, validasi formulir, serta pemeriksaan project menggunakan perintah Flutter.

## 2. Test Case

| ID | Kebutuhan atau fitur | Prasyarat dan data uji | Langkah pengujian | Hasil yang diharapkan | Hasil aktual | Status |
|:---|:--------------------|:----------------------|:-----------------|:---------------------|:-------------|:------:|
| TC-01 | Menampilkan daftar pengajuan | Aplikasi dapat dijalankan, koneksi internet tersedia, dan layanan API dapat diakses. | 1. Buka aplikasi SIPORA. 2. Pilih menu Pengajuan. 3. Periksa daftar data yang ditampilkan. | Daftar pengajuan berhasil ditampilkan pada halaman Pengajuan. | Daftar pengajuan berhasil ditampilkan sesuai data yang tersedia. | Lulus |
| TC-02 | Menambahkan data pengajuan | Halaman Pengajuan dapat dibuka dan tersedia data contoh untuk pengujian. | 1. Buka halaman Pengajuan. 2. Pilih tombol tambah. 3. Isi formulir. 4. Simpan data. | Data pengajuan berhasil disimpan dan muncul pada daftar pengajuan. | Data pengajuan berhasil ditambahkan dan ditampilkan pada daftar. | Lulus |
| TC-03 | Validasi formulir pengajuan | Formulir pengajuan dapat dibuka. Data pengujian berupa kolom wajib yang dikosongkan. | 1. Buka formulir pengajuan. 2. Kosongkan kolom wajib. 3. Tekan tombol simpan. | Aplikasi menampilkan pesan validasi dan data tidak disimpan apabila persyaratan belum terpenuhi. | Validasi formulir berjalan dan pesan validasi ditampilkan sesuai kondisi input. | Lulus |
| TC-04 | Melihat detail pengajuan | Tersedia data pengajuan pada daftar. | 1. Buka halaman Pengajuan. 2. Pilih salah satu data. 3. Periksa informasi detail. | Informasi detail ditampilkan sesuai data yang dipilih. | Detail pengajuan berhasil ditampilkan. | Lulus |
| TC-05 | Mengubah data pengajuan | Tersedia data pengajuan yang dapat diubah. | 1. Pilih salah satu data. 2. Buka fitur edit. 3. Ubah informasi pengajuan. 4. Simpan perubahan. | Perubahan data berhasil disimpan dan ditampilkan kembali. | Data pengajuan berhasil diperbarui sesuai perubahan yang dilakukan. | Lulus |
| TC-06 | Menghapus data pengajuan | Tersedia data pengajuan yang akan dihapus. | 1. Pilih data pengajuan. 2. Jalankan fitur hapus. 3. Periksa kembali daftar pengajuan. | Data yang dipilih berhasil dihapus dan tidak lagi muncul pada daftar. | Data pengajuan berhasil dihapus dari daftar. | Lulus |

## 3. Bukti Pengujian

Bukti pengujian berupa tangkapan layar disimpan pada folder `bukti-pengujian/`. Setiap gambar digunakan untuk menunjukkan hasil dari skenario pengujian yang telah dilakukan.

| ID test case | Nama berkas bukti | Informasi yang dibuktikan |
|:-------------|:------------------|:--------------------------|
| TC-01 | `TC-01-daftar-pengajuan.jpeg` | Daftar data pengajuan berhasil ditampilkan. |
| TC-02 | `TC-02-tambah-pengajuan.jpeg` | Proses penambahan data pengajuan berhasil dilakukan. |
| TC-03 | `TC-03-validasi-form.jpeg` | Validasi formulir ditampilkan ketika kolom wajib belum diisi. |
| TC-04 | `TC-04-detail-pengajuan.jpeg` | Detail pengajuan berhasil ditampilkan. |
| TC-05 | `TC-05-edit-pengajuan.jpeg` | Perubahan data pengajuan berhasil disimpan. |
| TC-06 | `TC-06-hapus-pengajuan.jpeg` | Data pengajuan berhasil dihapus dari daftar. |

Pastikan seluruh screenshot yang dilampirkan merupakan hasil pengujian sebenarnya dan tidak menampilkan API key, kata sandi, atau informasi pribadi.

## 4. Pemeriksaan Project

Pemeriksaan project dilakukan untuk memastikan dependency dapat disiapkan, kode program tidak memiliki masalah yang terdeteksi oleh analyzer, dan pengujian otomatis dapat dijalankan.

| Perintah atau pemeriksaan | Hasil aktual | Catatan |
|:--------------------------|:-------------|:--------|
| `flutter pub get` | Berhasil | Dependency project berhasil disiapkan. Terdapat informasi mengenai beberapa package yang memiliki versi lebih baru, tetapi tidak kompatibel dengan batasan dependency yang digunakan. |
| `flutter analyze` | Berhasil | Analyzer menampilkan pesan `No issues found! (ran in 5.4s)`. Tidak ditemukan masalah pada kode yang diperiksa. |
| `flutter test` | Berhasil | Pengujian otomatis selesai dengan hasil `00:06 +4: All tests passed!`. Seluruh empat pengujian yang tersedia berhasil dijalankan. |
| Menjalankan alur utama | Berhasil | Pengujian fitur utama dilakukan, meliputi menampilkan daftar, menambahkan, melihat detail, mengubah, dan menghapus data pengajuan serta validasi formulir. |

## 5. Batasan Pengujian

Meskipun fitur utama aplikasi telah berhasil diuji, masih terdapat beberapa bagian yang belum tercakup sepenuhnya dalam pengujian.

1. **Integrasi statistik Beranda:** Data statistik pada halaman Beranda masih menggunakan data lokal atau contoh sehingga belum dilakukan pengujian integrasi statistik dengan data API.
2. **Unggah dokumen:** Fitur pemilihan dokumen baru menyimpan nama file dan belum mendukung proses unggah berkas secara aktual ke server.
3. **Backend produksi:** Pengujian pengelolaan data masih menggunakan RESTful API Dev sehingga belum mencakup pengujian pada backend produksi.
4. **Kompatibilitas perangkat:** Pengujian pada perangkat dan ukuran layar lain perlu dilakukan apabila belum termasuk dalam target pengujian yang telah dilaksanakan.

Batasan tersebut menjadi bahan evaluasi untuk pengembangan dan pengujian selanjutnya.

## 6. Catatan

Berdasarkan pengujian yang telah dilakukan, fitur utama SIPORA dapat berjalan sesuai dengan fungsi yang diharapkan. Proses pengelolaan data pengajuan melalui operasi CRUD berhasil dilakukan, termasuk validasi formulir. Pemeriksaan menggunakan `flutter analyze` dan `flutter test` juga menunjukkan hasil yang berhasil.

Dokumentasi ini disusun berdasarkan hasil pengujian yang telah dilakukan. Screenshot hasil pengujian dilampirkan sebagai bukti pendukung pada folder `bukti-pengujian/`.