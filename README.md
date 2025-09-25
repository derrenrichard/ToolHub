# Proyek UX Research and Design: Aplikasi ToolHub

Dokumentasi ini berisi detail proyek untuk mata kuliah **ISYS6596003 – USER EXPERIENCE RESEARCH AND DESIGN** di Universitas Bina Nusantara, yang berfokus pada perancangan aplikasi penyewaan alat konstruksi bernama ToolHub.

---

## Informasi Mata Kuliah

- **Universitas**: BINUS UNIVERSITY
- **Fakultas**: Information System
- **Laboratorium**: JAKARTA Laboratory
- **Mata Kuliah**: ISYS6596003 – USER EXPERIENCE RESEARCH AND DESIGN
- **Semester**: GENAP 2023/2024

---

## Deskripsi Proyek: ToolHub

> Tempat tinggal adalah salah satu kebutuhan hidup manusia yang paling mendasar. Seiring dengan pertumbuhan jumlah penduduk Indonesia, kebutuhan akan pembangunan tempat tinggal yang layak terus meningkat. Namun, proses pembangunan membutuhkan alat konstruksi yang harganya tidak murah.
>
> Sebagai solusi, **PT Sumber Mas Jaya** menciptakan **ToolHub**, sebuah aplikasi penyewaan alat konstruksi berbasis Android dan iOS. Melalui ToolHub, pengguna dapat menyewa berbagai jenis alat konstruksi sesuai kebutuhan, melihat tips & trik konstruksi, serta berdiskusi dengan pengguna lain.

### Tujuan Proyek
Sebagai seorang UI/UX Designer, tugasnya adalah merancang tampilan mobile application ToolHub dengan antarmuka yang menarik serta *user-friendly* sehingga mudah digunakan oleh target pengguna.

### Target Pengguna
- **Demografi**: Masyarakat Indonesia, laki-laki maupun perempuan.
- **Usia**: 25 – 45 tahun.
- **Kebutuhan**: Ingin menyewa alat konstruksi bangunan secara mudah dan efisien.

---

## Proses Bisnis & Fitur Aplikasi

### Alur Pengguna Awal (Onboarding & Pendaftaran)
1.  **Splash Screen**: Saat aplikasi dibuka, logo ToolHub akan muncul selama beberapa detik.
2.  **Onboarding**: Pengguna akan melihat 3 slide show berisi ilustrasi alat konstruksi. Di setiap slide, terdapat tombol **“sign-in”** dan **“sign-up”**.
3.  **Sign-Up**: Pengguna baru mengisi form pendaftaran (nama lengkap, tanggal lahir, jenis kelamin, email, password). Setelah berhasil, notifikasi pop-up akan muncul.
4.  **Sign-In**: Pengguna masuk menggunakan email dan password yang telah terdaftar untuk diarahkan ke halaman utama (Home).

### Menu Utama Aplikasi
Aplikasi memiliki 5 menu utama yang dapat diakses melalui footer:

#### 1. Home
- **Slideshow**: Menampilkan informasi alat konstruksi terbaru (horizontal scroll).
- **Artikel Tips & Trik**: Daftar artikel seputar konstruksi bangunan dalam bentuk *card*. Pengguna dapat melakukan *vertical scroll* dan menekan salah satu artikel untuk membaca detailnya.

#### 2. Rent
- **Kategori Alat**: Menampilkan kategori alat (excavator, pavers, bulldozer, dll.) dalam bentuk *card*.
- **List Alat**: Setelah memilih kategori, aplikasi menampilkan daftar alat konstruksi beserta foto, nama, harga sewa/jam, dan status ketersediaan.
- **Detail Alat**: Menampilkan informasi lengkap alat, termasuk deskripsi, rating, dan status.
- **Form Penyewaan**: Pengguna menekan tombol "rent", lalu mengisi form (tanggal sewa, alamat, total harga) dan memilih metode pembayaran (kartu debit/kredit, transfer bank, e-wallet) untuk menyelesaikan transaksi.

#### 3. Transaction
- **Tab "Ongoing"**: Menampilkan daftar transaksi penyewaan yang sedang berlangsung.
- **Tab "Done"**: Menampilkan riwayat transaksi yang sudah selesai.
- **Fitur Review**: Pengguna dapat menekan tombol "review" pada transaksi yang sudah selesai untuk memberikan rating (skala 1-5 bintang) dan ulasan.

#### 4. Forum
- **Diskusi Pengguna**: Menampilkan daftar pembahasan seputar alat konstruksi dari pengguna lain.
- **Buat Forum Baru**: Pengguna dapat membuat topik diskusi baru dengan menekan ikon "+", lalu mengisi judul, pesan, dan foto (opsional).
- **Membalas Forum**: Pengguna dapat masuk ke sebuah forum dan membalas diskusi yang ada.

#### 5. Profile
Terdiri dari 3 sub-menu:
- **a. Edit Profile**: Pengguna dapat memperbarui informasi email dan password akun.
- **b. About Us**: Berisi informasi kontak Customer Service (telepon, WhatsApp, email) dan lokasi kantor dengan peta interaktif (*draggable maps*).
- **c. FAQ**: Berisi daftar pertanyaan yang sering diajukan dengan jawaban yang bisa dibuka-tutup (*accordion control*).

---

## Tugas & Deliverables Proyek

### Link Hasil Desain (Figma)
Seluruh hasil perancangan, mulai dari wireframe, wireflow, navigation map, hingga prototipe interaktif, dapat diakses melalui link Figma berikut:

- **[Buka Desain ToolHub di Figma](https://www.figma.com/design/5cGpDepRjiaBwTz2fQa83s/ToolHub_Wireframe--Wireflow--Navigation-Map?node-id=0-1&p=f)**

### Tahap 1: Artefak Desain (Design Artifacts)
1.  **Persona** (LO1)
2.  **User Journey** (LO1)
3.  **Task flow** (LO2)
4.  **Wireframe 1: Wireframe** (LO2)
5.  **Wireframe 2: Wireframe, Navigation Map** (LO2)

### Tahap 2: Implementasi Fitur Desain (Figma)
Rancangan UI aplikasi harus dibuat secara kreatif dengan menggunakan fitur-fitur Figma berikut:
1.  Component Style
2.  Page Style
3.  Master Component
4.  Prototype Animations
5.  Smart Animate
6.  Overflow Behavior
7.  Auto Layout
8.  Overlay Actions
9.  Tab Control
10. Accordion Control
11. Light Box
12. Photo Carousel
13. Draggable Maps

---

## Ketentuan Pengumpulan
- **Format**: Softcopy berupa file Word (`.docx`) dan file Figma (`.fig`).
- **Dokumentasi**: Menyertakan link referensi untuk aset tambahan (gambar, foto, dll).
- **Jumlah Halaman**: Minimal 5 halaman utama dan 5 sub-halaman.

---

## Referensi
1.  Anthony Conta. (2023). *The Art and Science of UX Design*.
2.  Akshay Kore. (2022). *Designing Human- Centric AI Experiences*.
3.  Ben Coleman, Dan Goodwin. (2017). *Designing UX: Prototyping*.
4.  Eric Hibit. (2022). *Color Theory For Dummies*.
5.  Fabio Staiano. (2022). *Designing and Prototyping Interfaces with Figma*.
6.  Gavin Lew, Robert M. Schumacher Jr.. (2020). *AI and UX: Why Artificial Intelligence Needs User Experience*.
