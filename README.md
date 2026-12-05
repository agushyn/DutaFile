# DUTA FILE — Document Workbench

PDF numpuk, dokumen beda format, background gambar masih ganggu? Gas beresin di satu aplikasi.

Dibuat oleh **AGUSHYN (AGUSCABLE)** — tempat ngulik dan RND aplikasi biar kerjaan sehari-hari lebih sat-set.

**DEVELOPE BY [AGUSHYN](https://github.com/agushyn)**  
Versi **0.3.0** · Windows x64 · Rust · UI neobrutalism

## Kenalan dulu, bisa ngapain aja?

- **Split PDF** — pecah PDF per halaman atau pakai rentang pilihan lu.
- **Combine PDF** — gabung beberapa PDF dengan urutan yang lu tentuin.
- **Convert** — konversi PDF, gambar, Word, dan Excel sesuai format yang didukung.
- **Remove BG** — hapus background lewat API Bria, hasilnya PNG transparan.
- **Drag & drop + bulk process** — seret banyak file sekaligus, masukin antrean, lalu proses.

PDF dan Office diproses lokal di komputer lu. Khusus **Remove BG**, gambar dikirim ke Bria dan butuh internet serta API key sendiri.

## Install dulu, baru gas

1. Buka `dist/installer/DocumentWorkbench-Setup-0.3.0-x64.exe`.
2. Izinkan Administrator saat Windows meminta, lalu ikuti petunjuk instalasi.
3. Installer membawa Poppler, paket LibreOffice, dan Visual C++ Runtime. Dependency dipasang sesuai kebutuhan; LibreOffice yang sudah terdeteksi dipakai lagi.
4. Buka **Document Workbench** dari Start Menu.

Buat pemakaian biasa, lu **nggak perlu install Rust atau Python**. Paket installernya offline, sekitar **425 MB**, karena dependency ikut dibawa.

Ada juga executable di `dist/DocumentWorkbench.exe`. Kalau cuma menyalin EXE ini ke komputer lain, LibreOffice dan Poppler perlu disiapkan terpisah. Biar praktis, pakai installer.

## Cara pakai paling cepat

1. Pilih fitur di sidebar kiri.
2. Seret file ke jendela aplikasi, atau klik **Tambah file**. Bisa banyak sekaligus.
3. Atur opsi proses di panel kanan.
4. Tentuin **Folder hasil**. Klik **Pilih folder** kalau mau ganti lokasi.
5. Klik **Proses antrean** dan cek status tiap file.
6. Setelah selesai, klik **Buka file** untuk lihat hasil atau **Buka folder** untuk masuk ke folder hasil file itu.

Kalau satu input menghasilkan beberapa file, buka **Buka file hasil**, lalu pilih file yang mau lu lihat. Tombol **Buka folder hasil** di bagian bawah membuka folder output utama.

Folder default:

```text
%USERPROFILE%\Documents\DocumentWorkbench
```

Setiap pekerjaan punya subfolder sendiri, misalnya `laporan_001`, `laporan_002`, dan seterusnya. Jadi hasil lama nggak ketimpa waktu lu proses ulang.

## Split PDF: ambil halaman yang lu butuhin

1. Pilih **Split PDF**, lalu tambahkan satu atau beberapa PDF.
2. Isi **Grup halaman** di panel kanan.
3. Pilih folder hasil, lalu proses antrean.

Contoh pengisiannya:

| Isi grup | Hasil |
| --- | --- |
| Kosong | Setiap halaman jadi PDF terpisah |
| `1-3` | Satu PDF berisi halaman 1 sampai 3 |
| `1-3;4,6` | Dua PDF: halaman 1–3, lalu halaman 4 dan 6 |
| `3,1,2` | Satu PDF dengan urutan halaman 3, 1, lalu 2 |

Pemisah grup pakai **titik koma**. Kalau inputnya banyak PDF, aturan halaman yang sama diterapkan ke semuanya. Pastikan nomor halamannya ada, ya.

## Combine PDF: gabung, urutin, kelar

1. Pilih **Combine PDF**.
2. Tambahkan minimal dua PDF.
3. Pakai **Naik / Turun** buat atur urutan file.
4. Klik **Proses antrean**.

Urutan atas ke bawah jadi urutan isi PDF gabungan. Satu batch menghasilkan **satu PDF**. Mau mulai gabungan baru? Klik **Kosongkan**, lalu tambahkan file berikutnya.

## Convert: pilih tujuan, cek formatnya

1. Pilih **Convert** dan masukkan file.
2. Pilih **Format hasil** di panel kanan.
3. Untuk PNG atau JPG, atur resolusi **72–300 DPI**. Makin tinggi, gambar makin detail dan ukuran file biasanya ikut naik.
4. Pilih folder hasil, lalu proses.

Format yang tersedia:

| Dari | Ke | Catatan |
| --- | --- | --- |
| PDF | PNG, JPG | Satu gambar untuk setiap halaman |
| PNG, JPG | PDF | Setiap gambar jadi PDF sendiri; transparansi diratakan ke putih |
| DOC, DOCX, XLS, XLSX | PDF | Pakai LibreOffice lokal, mengikuti layout cetak dokumen |
| PDF dengan teks | DOCX | Teks bisa diedit, dengan pemisah halaman |
| PDF dengan teks | XLSX | Satu sheet per halaman; kolom dipisahkan dari tab/spasi berulang |
| PDF dengan teks | DOC, XLS | Ekstraksi teks, lalu ekspor format lama lewat LibreOffice |

**Biar ekspektasinya pas:** PDF ke Word/Excel mengambil teks yang bisa diedit. Layout, gambar, tabel kompleks, font asli, dan rumus Excel belum bisa dipulihkan persis. Nilai Excel diekspor sebagai teks.

PDF hasil scan yang isinya gambar perlu OCR. **OCR dan gambar langsung ke Word/Excel belum tersedia di versi ini.** Tidak semua kombinasi input-output bisa diproses; gunakan tabel di atas sebagai patokan.

## Remove BG: background minggir dulu

### Set API key sekali

1. Klik **Pengaturan**.
2. Tempel API key lu di **Bria API key**.
3. Tunggu notifikasi tersimpan, atau klik **Simpan pengaturan**.
4. Pilih **Remove BG**, lalu pilih model **RMBG2** atau **RMBG3** yang tersedia di paket Bria lu.

Token disimpan otomatis ke file terenkripsi Windows dan dimuat lagi saat aplikasi dibuka. Jadi nggak perlu tempel ulang tiap sesi.

```text
%LOCALAPPDATA%\AGUSCABLE\DocumentWorkbench\bria-token.dpapi
```

File token terikat ke akun Windows yang sesuai. Kosongkan kolom API key kalau mau menghapus token tersimpan. Jangan bagikan API key lu ke orang lain.

### Proses gambarnya

1. Tambahkan gambar **PNG, JPG, JPEG, atau WEBP**.
2. Pastikan ukuran setiap gambar maksimal **30 MB**.
3. Pilih folder hasil, lalu klik **Proses antrean**.
4. Buka PNG transparan yang sudah jadi.

Aplikasi otomatis mengubah gambar lokal ke **Base64**, mengirim request ke Bria, mengecek status jika perlu, lalu mengambil hasil lewat **GET** dari link respons. Lu tinggal pakai UI-nya.

Penggunaan API mengikuti paket Bria lu. **Ulangi gagal** hanya mengantrekan file lagi; klik **Proses antrean** untuk menjalankan ulang. Request ulang bisa memakai kuota atau menimbulkan biaya baru.

## Ngatur antrean tanpa ribet

- **Hapus** mengeluarkan file dari antrean, bukan menghapus file asli.
- **Kosongkan** membersihkan antrean fitur yang sedang aktif.
- **Ulangi gagal** menyiapkan ulang file yang gagal untuk diproses.
- **Batalkan antrean** menghentikan pekerjaan berikutnya dan proses lokal yang bisa dibatalkan. Operasi PDF atau HTTP aktif bisa perlu waktu untuk berhenti.
- Kalau request Bria sudah terkirim, pembatalan di aplikasi tidak menjamin request berhenti atau kuota kembali.

Antrean setiap fitur terpisah dan **belum disimpan saat aplikasi ditutup**. Pengaturan folder, dependency, dan tema tetap disimpan. Hasil yang sudah selesai juga tetap ada.

## Ada kendala? Cek ini dulu

| Kendala | Yang bisa lu coba |
| --- | --- |
| LibreOffice atau Poppler belum ditemukan | Buka **Pengaturan**, klik **Deteksi ulang**, atau pilih executable secara manual |
| Word/Excel gagal jadi PDF | Pastikan LibreOffice tersedia dan dokumennya bisa dibuka |
| PDF gagal jadi PNG/JPG | Cek lokasi `pdftoppm.exe` di Pengaturan |
| PDF scan gagal jadi Word/Excel | File butuh OCR; fitur ini belum tersedia |
| Halaman split ditolak | Cek rentang, nomor halaman, dan penulisan grup |
| Remove BG gagal | Cek internet, API key, akses model, kuota, serta ukuran gambar |
| Buka file gagal | Pastikan hasilnya masih ada dan aplikasi pembuka format tersebut sudah terpasang |
| Folder hasil belum ada | Jalankan proses dulu atau pilih folder yang sudah tersedia |

PDF dengan proteksi password ditolak. Bookmark, tanda tangan digital, dan form interaktif tidak dijamin tetap utuh setelah proses PDF. File gagal mungkin menyisakan hasil parsial di folder pekerjaannya.

## Dukung nguliknya AGUSHYN

Kalau aplikasi ini bantu kerjaan lu, boleh traktir kopi buat **AGUSCABLE**.

Klik gambar **BUY ME A COFFEE** di atas tombol **Pengaturan**. Popup menampilkan QRIS tanpa perlu scroll. Scan pakai aplikasi pembayaran pilihan lu.

> scan disini donasi untuk AGUSCABLE agar lebih rajin RND Aplikasi lain. HEHEHE

Tutup popup lewat **Tutup**, **X**, atau **Escape**. Donasi opsional, pakai aplikasinya tetap gas aja.

Ngintip proyek lain? Mampir ke **[GitHub AGUSHYN](https://github.com/agushyn)**.

## Buat yang mau ikut ngulik source

Bagian ini buat build dari kode. Pengguna installer bisa skip.

Siapkan **Rust stable** dan **Microsoft C++ Build Tools**. Aplikasi menggunakan renderer OpenGL. Dependency Rust dikunci lewat `Cargo.lock`.

```powershell
# Jalankan dari root proyek
cargo run

# Build executable
cargo build --release

# Tes dan pemeriksaan kode
cargo test
cargo clippy --all-targets -- -D warnings
cargo fmt --check

# Tes integrasi LibreOffice, Poppler, dan pembatalan proses
cargo test -- --ignored --test-threads=1
```

Panduan membangun installer ada di [installer/README.md](installer/README.md). Catatan hasil pengujian ada di [docs/verification.md](docs/verification.md).

Aset branding dibaca dari root proyek: `LOGO.png`, `COFFEE.png`, dan `QRIS.png`. Setelah mengganti aset, build ulang agar gambar baru masuk ke executable.

Pengaturan aplikasi tersimpan di:

```text
%LOCALAPPDATA%\AGUSCABLE\DocumentWorkbench\workbench-settings.json
```

Token disimpan terpisah, bukan di JSON pengaturan. Jika file token belum ada, `BRIA_API_TOKEN` dapat dipakai sebagai fallback. Lokasi mesin konversi juga bisa diatur lewat `LIBREOFFICE_PATH` dan `PDFTOPPM_PATH`.

Uninstall mempertahankan dokumen, pengaturan, token, serta dependency bersama seperti LibreOffice dan Visual C++. Tes Bria otomatis memakai mock localhost; bukan request berbayar ke akun pengguna.

**Dibuat dan dikulik oleh AGUSHYN / AGUSCABLE. Selamat ngerjain dokumen, semoga makin sat-set.**
