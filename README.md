# Sistem Informasi Reservasi dan Layanan ATP IPB

Pengunjung dapat memilih layanan, memeriksa jadwal, dan mengajukan reservasi di **Agribusiness and Technology Park (ATP) IPB**. Tim ATP meninjau pengajuan dari daftar reservasi atau kalender, lalu mencatat keputusan yang bisa dilihat kembali oleh pemohon.

![Beranda ATP IPB dengan akses ke formulir dan riwayat reservasi](docs/screenshots/beranda.jpg)

## Latar belakang dan kebutuhan

Tim proyek melakukan **wawancara langsung dengan pemangku kepentingan Agribusiness and Technology Park (ATP) IPB**. Saat itu, pemohon mengisi formulir dan berkomunikasi langsung dengan petugas. Petugas perlu memeriksa berkas, mencocokkan jadwal, dan menyampaikan keputusan secara manual.

Tim mempelajari formulir yang digunakan ATP dan dokumen pendukung dari pengelola. Setelah mengevaluasi versi pertama bersama tim, pihak ATP memberikan SOP reservasi yang lebih rinci. Tim kemudian menambah pilihan layanan, menyesuaikan sesi kunjungan, dan membedakan kolom serta lampiran untuk setiap layanan.

Repositori ini melanjutkan [proyek tim](https://github.com/Syaamil29/Project-RPL-2026) secara individu. Tabel berikut memetakan fitur yang dikembangkan untuk memenuhi **20 kebutuhan fungsional** dalam *Laporan Akhir Project RPL Kelompok 6 Paralel 3*, bagian III.1.1–III.1.2 (halaman PDF 10–11). Nomor mengikuti urutan dalam dokumen tersebut.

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
> Versi individu ini masih menggunakan Supabase proyek tim. Pengajuan reservasi, perubahan status, dan penyuntingan konten akan memengaruhi data bersama. Gunakan lingkungan terpisah untuk pengujian yang mengubah data.

Jalankan `npm run dev` lalu buka [localhost:3000](http://localhost:3000). Untuk login Google, pastikan Supabase Auth mengizinkan alamat callback lokal `http://localhost:3000/auth/callback`.

## Panduan kode

| Lokasi | Isi |
| --- | --- |
| [Halaman pengunjung](app/%28user%29) | Beranda, fasilitas, produk, formulir, jadwal, dan riwayat |
| [Panel admin](app/%28admin%29/admin) | Peninjauan reservasi, kalender, katalog, dan kegiatan |
| [Komponen reservasi](components/reservation) | Kolom umum dan formulir khusus tiap layanan |
| [Logika reservasi](lib/reservation) | Validasi tanggal, tipe data, dan pemetaan nilai formulir ke tabel reservasi |

Jalankan `npm run lint`, `npx tsc --noEmit`, dan `npm run build` untuk memeriksa kode sebelum rilis.
