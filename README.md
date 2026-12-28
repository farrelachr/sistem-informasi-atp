# Sistem Informasi Reservasi dan Layanan ATP IPB

Pengunjung dapat memilih layanan, memeriksa jadwal, dan mengajukan reservasi di **Agribusiness and Technology Park (ATP) IPB**. Tim ATP meninjau pengajuan dari daftar reservasi atau kalender, lalu mencatat keputusan yang bisa dilihat kembali oleh pemohon.

![Beranda ATP IPB dengan akses ke formulir dan riwayat reservasi](docs/screenshots/beranda.jpg)

## Latar belakang dan kebutuhan

Kebutuhan sistem ini digali melalui **wawancara langsung dengan pemangku kepentingan Agribusiness and Technology Park (ATP) IPB**. Saat wawancara berlangsung, pemohon mengisi formulir dan berkomunikasi langsung dengan petugas. Petugas memeriksa berkas, mencocokkan jadwal, dan menyampaikan keputusan secara manual.

Formulir reservasi, SOP, dan dokumen pendukung dari ATP IPB menjadi acuan untuk menentukan pilihan layanan, sesi kunjungan, data yang perlu diisi, serta surat yang harus dilampirkan untuk setiap layanan.

Tabel berikut menunjukkan bagaimana fitur aplikasi memenuhi **20 kebutuhan fungsional** sesuai urutan dalam dokumen spesifikasi kebutuhan sistem.

| No. | Kebutuhan | Implementasi |
| --- | --- | --- |
| 1 | Masuk ke sistem | Pengguna masuk dengan akun Google melalui Supabase Auth. |
| 2–5 | Mengenal ATP sebelum berkunjung | Pengunjung dapat membaca profil, melihat fasilitas dan kegiatan, serta mencari produk di katalog. |
| 6 | Memeriksa ketersediaan | Kalender menampilkan status per tanggal, sesi, dan ruangan sesuai filter layanan. |
| 7–9 | Mengajukan reservasi | Pemohon memilih layanan, mengisi formulir yang sesuai, dan mengunggah surat pendukung. |
| 10–11 | Memantau pengajuan | Riwayat menampilkan detail, status, dan alasan penolakan jika tersedia. Pemohon dapat menyaring daftar berdasarkan status. |
| 12–16 | Meninjau dan memutuskan permohonan | Admin melihat daftar pengajuan, membuka dokumen, memeriksa jadwal, lalu menyetujui atau menolak permohonan. |
| 17–19 | Memperbarui informasi publik | Admin mengatur kontak dan jam operasional pada profil ATP serta mengelola katalog produk dan kegiatan. |
| 20 | Membedakan akses pemohon dan admin | Riwayat pemohon difilter berdasarkan akun yang masuk. Panel admin memeriksa peran pengguna sebelum membuka daftar seluruh pengajuan. |

## Alur reservasi

### 1. Periksa jadwal

Buka **Cek Jadwal**, pilih layanan, lalu klik tanggal yang diinginkan. Hijau berarti **tersedia**, kuning berarti **menunggu persetujuan**, dan merah berarti **penuh**. Untuk peminjaman ruangan, periksa juga status ruangan yang dituju di panel sebelah kanan.

![Kalender bulanan dengan filter layanan dan rincian ketersediaan per tanggal](docs/screenshots/jadwal.jpg)

### 2. Pilih layanan dan lengkapi berkas

Masuk dengan akun Google untuk mengirim reservasi. Isi nama, instansi, email, nomor telepon, tanggal kegiatan, dan jumlah pengunjung. Pilihan berikutnya bergantung pada jenis layanan.

| Layanan | Informasi khusus | Lampiran |
| --- | --- | --- |
| Agroedutourism | Satu dari tiga sesi kunjungan | Surat kunjungan |
| Agripreneurcamp | Paket Beginner, Middle, atau Custom dan sesi pelatihan | Surat pelatihan |
| Peminjaman ruangan | Balai Rakyat Indonesia, Ruang Meeting, atau Ruang VIP untuk setengah hari atau sehari penuh | Surat peminjaman |
| Camping | Paket Basic, Premium, atau Custom dan tanggal selesai | Surat permohonan acara |
| Survei atau wawancara | Tujuan dan waktu kegiatan | Surat kegiatan |

![Formulir reservasi dengan lima pilihan layanan dan kolom kontak pemohon](docs/screenshots/reservasi.jpg)

### 3. Pantau keputusan

Pengajuan baru masuk ke daftar **Menunggu Persetujuan**. Admin meninjau jadwal dan dokumen pendukung sebelum mengambil keputusan. Pemohon dapat membuka **Riwayat** untuk melihat apakah pengajuan masih menunggu, disetujui, atau ditolak.

## Dashboard admin

Masuk dengan akun Google yang memiliki akses admin, lalu buka `/admin`. Aplikasi memeriksa email yang terdaftar sebagai admin atau peran `admin` pada tabel `profiles`. Pengunjung tanpa akses admin diarahkan kembali ke beranda.

![Dashboard admin ATP IPB dengan empat pintasan dan navigasi ke pengaturan profil](docs/screenshots/dashboard-admin.jpg)

| Tugas | Menu | Alamat |
| --- | --- | --- |
| Memeriksa berkas dan memutuskan permohonan | [Reservasi](#reservasi) | `/admin/reservasi` |
| Mencocokkan tanggal, sesi, dan ruangan | [Visualisasi Jadwal](#visualisasi-jadwal) | `/admin/jadwal` |
| Mengatur harga, foto, dan kategori produk | [Kelola Produk](#kelola-produk) | `/admin/katalog` |
| Memperbarui program yang tampil di beranda | [Kelola Kegiatan](#kelola-kegiatan) | `/admin/kegiatan` |
| Mengubah kontak dan jam operasional ATP | [Profil ATP](#profil-atp) | `/admin/profil` |

Empat menu pertama tersedia sebagai kartu di dashboard. **Profil** dapat dibuka dari bilah navigasi. Di layar kecil, buka ikon menu untuk berpindah halaman. Pilih **Dashboard** untuk kembali ke halaman utama admin atau **Logout** untuk mengakhiri sesi.

> Kelima tangkapan layar berikut menggunakan data contoh. Tampilan tabel reservasi diperlebar agar semua kolom terlihat.

### Reservasi

![Daftar pengajuan yang menunggu keputusan dan riwayat reservasi beserta statusnya](docs/screenshots/admin-reservasi.jpg)

Halaman ini memisahkan **Menunggu Persetujuan** dari **Riwayat Reservasi**. Pengajuan terbaru muncul lebih dahulu. Pilih **Refresh Data** untuk memuat ulang daftar.

1. **Periksa pemohon.** Cocokkan nama, instansi, email, nomor telepon, dan jumlah pengunjung dengan permohonan.
2. **Periksa layanan.** Baca jenis kebutuhan, rincian layanan, dan tanggal kegiatan. Pilih **Lihat Dokumen** untuk membuka surat pendukung jika tersedia.
3. **Ambil keputusan.** Pilih **Setujui** untuk menjalankan pemeriksaan bentrok, lalu konfirmasi. Jika memilih **Tolak**, admin dapat mengisi alasan yang akan terlihat di riwayat pemohon. Membatalkan dialog mempertahankan status semula.
4. **Periksa hasil.** Setelah keputusan tersimpan, pengajuan berpindah ke riwayat dengan status disetujui atau ditolak. Tombol keputusan hanya tersedia untuk pengajuan yang masih menunggu.

#### Pemeriksaan bentrok

Daftar reservasi dan kalender menggunakan [aturan yang sama](lib/reservation/conflict.ts). Sistem membandingkan pengajuan dengan reservasi **yang sudah disetujui**, untuk layanan yang sama dan tanggal yang beririsan. Jika ada bentrok, aplikasi menampilkan peringatan dan menghentikan persetujuan.

| Layanan | Kondisi yang menghalangi persetujuan |
| --- | --- |
| Agroedutourism | Sesi kunjungan yang sama sudah dipesan. |
| Agripreneurcamp | Sesi pelatihan yang sama sudah dipesan. |
| Peminjaman ruangan | Ruangannya sama dan pilihan waktunya sama, atau salah satu pemesanan di ruangan itu berlangsung sehari penuh. |
| Camping | Rentang tanggal bertumpang tindih, termasuk jika tanggal mulai bertepatan dengan tanggal selesai reservasi lain. |
| Survei atau wawancara | Jam mulai sama persis. |

### Visualisasi Jadwal

![Kalender reservasi dengan filter layanan, daftar pengaju, dan tombol persetujuan](docs/screenshots/admin-jadwal.jpg)

Gunakan kalender saat ingin memeriksa kapasitas sebelum mengambil keputusan. Pindah bulan dengan tombol panah, pilih **Hari Ini** untuk kembali ke tanggal sekarang, atau gunakan **Daftar Tabel Reservasi** untuk memeriksa dokumen. **Refresh Data** memuat ulang jadwal.

- **Filter layanan.** Pilih **Semua Layanan** atau salah satu dari lima layanan. Reservasi yang ditolak tidak memengaruhi ketersediaan.
- **Warna tanggal.** Hijau berarti tersedia, kuning berarti ada pengajuan yang menunggu, dan merah berarti setidaknya satu pengajuan sudah disetujui. Kotak tanggal menampilkan hingga dua pengajuan dan jumlah sisanya.
- **Detail Layanan & Booking.** Klik tanggal untuk melihat seluruh pengajuan hari itu, termasuk yang ditolak dan yang berada di luar filter layanan. Setiap entri menampilkan layanan, status, data kontak, instansi, dan jumlah pengunjung. Admin dapat memilih **Setujui** atau **Tolak** untuk pengajuan yang menunggu.
- **Ketersediaan Slot Layanan.** Panel ini merinci tiga sesi Agroedutourism dan tiga ruangan, yaitu Balai Rakyat Indonesia, Ruang Meeting, dan Ruang VIP. Untuk layanan lain, periksa rincian pada daftar pengaju.

Sebagai contoh, jika Sesi 1 Agroedutourism sudah disetujui, tanggal tersebut bisa berwarna merah. Periksa Sesi 2 dan Sesi 3 sebelum menyimpulkan bahwa seluruh sesi telah terisi.

### Kelola Produk

![Daftar produk dengan pencarian, filter kategori, harga, dan status publikasi](docs/screenshots/admin-katalog.jpg)

1. **Temukan produk.** Cari nama atau deskripsi, lalu saring berdasarkan kategori dan status. Urutkan nama A–Z atau Z–A, atau harga dari terendah maupun tertinggi.
2. **Buka editor.** Pilih **Tambah Produk** untuk membuat entri atau klik baris produk untuk mengeditnya. Pilih kategori yang tersedia atau ketik nama kategori baru.
3. **Lengkapi detail.** Isi nama, harga jual dalam rupiah, deskripsi, dan galeri foto. Foto pertama menjadi sampul.
4. **Simpan atau terbitkan.** Untuk **Draft**, cukup isi nama. Untuk **Publish**, lengkapi juga kategori, harga lebih dari Rp0, deskripsi, dan foto sampul.

### Kelola Kegiatan

![Daftar kegiatan terbit dan draf dengan pilihan edit dan hapus](docs/screenshots/admin-kegiatan.jpg)

Pilih **Tambah Kegiatan** untuk membuat program baru. Untuk memperbarui program yang sudah ada, cari nama atau deskripsinya, saring berdasarkan status, lalu urutkan nama A–Z atau Z–A. Klik baris kegiatan untuk membuka editor.

- **Draft** memerlukan nama kegiatan. **Publish** juga memerlukan deskripsi dan foto sampul.
- Beranda menampilkan hingga lima kartu kegiatan dan memprioritaskan Agroedutourism. Jika jumlah kegiatan terbit kurang dari lima, aplikasi melengkapi daftar dengan kegiatan bawaan. Karena itu, nama kegiatan bawaan masih bisa muncul setelah entri terkait dijadikan draf.

#### Kontrol yang sama di editor produk dan kegiatan

| Kontrol | Cara kerja |
| --- | --- |
| **Semua**, **Published**, **Drafts** | Saring daftar berdasarkan status. Pada tab Semua, entri terbit muncul sebelum draf. Pengurutan berlaku di setiap kelompok. Jika pencarian tidak menghasilkan entri, pilih **Reset Filter**. |
| **Galeri** | Pilih atau seret hingga 10 foto per entri. Geser foto untuk mengubah urutan dan gunakan tombol hapus pada foto yang ingin dikeluarkan. |
| **Draft** dan **Publish** | Simpan pekerjaan sebagai draf atau terbitkan setelah semua kolom wajib lengkap. Menyimpan entri terbit sebagai draf mengubah statusnya kembali menjadi draf. |
| **Batal** pada entri baru | Formulir tanpa perubahan langsung ditutup. Jika sudah ada perubahan, aplikasi mencoba menyimpan draf otomatis, termasuk saat nama masih kosong. |
| **Batal** saat mengedit | Perubahan yang belum disimpan dibuang. Jika entri sudah terbit, aplikasi meminta konfirmasi terlebih dahulu dan versi terbit tetap tampil. |
| **Hapus** | Buka dari daftar atau editor, lalu pilih **Ya, Hapus** untuk menghapus entri secara permanen. Pilih **Batal** untuk mempertahankannya. |

### Profil ATP

![Formulir kontak ATP, jam operasional, dan tautan Instagram](docs/screenshots/admin-profil.jpg)

Menu **Profil** mengatur informasi publik ATP. Formulir memuat data yang tersimpan dan memeriksa empat kolom sebelum menyimpan perubahan.

| Kolom | Ketentuan |
| --- | --- |
| Email | Wajib diisi dengan alamat email yang valid. |
| Nomor telepon | Minimal delapan karakter. Gunakan angka, spasi, tanda hubung, atau tanda tambah untuk kode negara. |
| Jam operasional | Wajib diisi, misalnya “Senin–Jumat, 08.00–16.00 WIB”. |
| Tautan Instagram | Wajib berupa URL lengkap, misalnya `https://www.instagram.com/nama_akun/`. |

Pilih **Simpan Perubahan** untuk memperbarui profil. Jika validasi gagal, perbaiki kolom yang ditandai. **Reset Data** memuat kembali nilai terakhir dari database dan membuang perubahan yang belum disimpan.

## Fasilitas dan produk

Halaman **Fasilitas** memperkenalkan lokasi yang dapat dipelajari pengunjung, seperti Smart Greenhouse Nursery, Plant Factory, dan kebun hidroponik.

![Daftar fasilitas ATP dengan foto dan deskripsi tiap lokasi](docs/screenshots/fasilitas.jpg)

Di **Katalog Produk**, pengunjung dapat mencari hasil panen berdasarkan nama dan membandingkan harga sebelum membuka detail produk.

![Pencarian produk dan daftar hasil panen beserta harga](docs/screenshots/katalog.jpg)

## Menjalankan aplikasi secara lokal

Aplikasi menggunakan Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, dan React Hook Form. Supabase menyediakan PostgreSQL, autentikasi, dan penyimpanan berkas.

Siapkan Node.js 20.9 atau lebih baru, npm, serta akses ke proyek Supabase yang sudah dikonfigurasi. Repositori ini belum menyertakan migrasi untuk membuat skema dari awal.

```bash
git clone https://github.com/farrelachr/sistem-informasi-atp.git
cd sistem-informasi-atp
npm ci
```

Buat berkas `.env.local` di direktori utama proyek.

```dotenv
NEXT_PUBLIC_SUPABASE_URL=https://<project-ref>.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=<anon-key>
# Khusus server untuk pengelolaan katalog dan kegiatan oleh admin
SUPABASE_SERVICE_ROLE_KEY=<service-role-key>
```

Simpan `SUPABASE_SERVICE_ROLE_KEY` hanya di server. Jangan beri awalan `NEXT_PUBLIC_` pada kunci ini atau memasukkan `.env.local` ke Git.

> [!IMPORTANT]
> Aplikasi menggunakan basis data Supabase bersama. Pengajuan reservasi, perubahan status, dan penyuntingan konten akan memengaruhi data bersama. Gunakan lingkungan terpisah untuk pengujian yang mengubah data.

Jalankan `npm run dev` lalu buka [localhost:3000](http://localhost:3000). Untuk login Google, pastikan Supabase Auth mengizinkan alamat callback lokal `http://localhost:3000/auth/callback`.

## Panduan kode

| Lokasi | Isi |
| --- | --- |
| [Halaman pengunjung](app/%28user%29) | Beranda, fasilitas, produk, formulir, jadwal, dan riwayat |
| [Panel admin](app/%28admin%29/admin) | Peninjauan reservasi, kalender, katalog, dan kegiatan |
| [Komponen reservasi](components/reservation) | Kolom umum dan formulir khusus tiap layanan |
| [Logika reservasi](lib/reservation) | Validasi tanggal, tipe data, dan pemetaan nilai formulir ke tabel reservasi |

Jalankan `npm run lint`, `npx tsc --noEmit`, dan `npm run build` untuk memeriksa kode sebelum rilis.
