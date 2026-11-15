# Portal MA Al-Riyadhul Janah

Sistem informasi akademik, bimbingan karier (*career guidance*), dan *tracer study* alumni berbasis web untuk
MAS Riyadhul Janah Maja, Kabupaten Lebak, Banten. Dikembangkan pada Kerja Praktik Teknik Informatika, Universitas Pamulang
(Farriz Raehan dan Moh. Fachri Hasan) dengan metode *Waterfall*.

Alamat aplikasi: <https://masalriyadhuljanah.sch.id>

## Fitur utama

| Subsistem | Isi |
| --- | --- |
| Akademik | Data induk (siswa, guru, kelas, jadwal, mapel, tahun ajaran), impor Excel/EMIS, akun siswa massal, presensi harian, input nilai, rapor cetak, rekap presensi |
| Career guidance | Asesmen minat RIASEC (12 pernyataan), konseling BK, info kampus, beasiswa, dan karier (termasuk dari mitra) |
| Tracer study | Proses kelulusan, kuesioner tahunan alumni, rekap per angkatan, ekspor Excel |
| Pembayaran | Master biaya, keringanan, tagihan massal, pencatatan pembayaran, kuitansi, laporan penerimaan dan tunggakan |
| Beranda | Profil, visi, misi, pengumuman, prestasi; identitas madrasah (nama kepala, alamat, akreditasi) diatur dari menu **Identitas & kepala** |
| Aplikasi ponsel | Dapat dipasang di Android/iPhone sebagai PWA lewat tombol **Pasang aplikasi** di halaman masuk |

## Peran pengguna (9)

`admin`, `kepala` (Kepala Madrasah, hanya melihat), `operator` (Operator TU), `guru`, `bk` (Guru BK), `siswa`, `alumni`,
`ortu` (Orang tua/wali), dan `mitra` (mitra eksternal). Akses dijaga berlapis: `src/proxy.ts` (sesi, status aktif, peran),
`requireRole()` pada setiap halaman dan aksi server, kewenangan kelas dan mata pelajaran guru (`src/lib/akses.ts`),
serta *Row Level Security* di PostgreSQL.

Login siswa memakai NISN; kata sandi awal berupa tanggal lahir `DDMMYYYY` dan wajib diganti pada login pertama.
Guru dan Guru BK cukup mengetik kode login (mis. `aip033`), staf lain memakai email.

## Teknologi

Next.js 16 (App Router) · React 19 · TypeScript 5 · Tailwind CSS 4 · Supabase (PostgreSQL, Auth, RLS) ·
Upstash Redis (cache profil, opsional) · ExcelJS · Zod · Vercel (wilayah `sin1`).

## Menjalankan di komputer sendiri

```bash
npm install
npm run dev   # http://localhost:3000
```

Buat berkas `.env.local` (tidak disimpan di repositori) berisi variabel berikut:

| Nama | Keterangan |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Alamat proyek Supabase |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Kunci publik Supabase |
| `SUPABASE_SERVICE_ROLE_KEY` | Kunci layanan, **hanya server** (akun massal, ekspor, pengaturan akun) |
| `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN` | Opsional; tanpa ini aplikasi membaca profil langsung dari basis data |

## Basis data

Skema disimpan sebagai berkas SQL berurutan yang dijalankan sekali di Supabase SQL Editor:
`schema.sql`, `seed.sql`, lalu `patch-1` sampai `patch-10` (peran baru pada `patch-8`, pembayaran pada `patch-9`,
pengaturan beranda pada `patch-10-pengaturan-situs.sql`). Selama tabel `pengaturan_situs` belum dibuat, beranda memakai
nilai bawaan dari `src/lib/situs.ts`.

## Penerapan

Setiap `push` ke cabang `main` dibangun dan diterapkan otomatis oleh Vercel. Pastikan variabel lingkungan sudah diisi pada
pengaturan proyek Vercel. Header keamanan (HSTS, CSP, `X-Frame-Options`, dan lainnya) diatur di `next.config.ts`.

## Struktur singkat

```
src/proxy.ts          penjaga sesi, status aktif, dan peran
src/app/              halaman (beranda publik, masuk, dashboard per peran)
src/app/dashboard/    actions.ts (aksi tulis), admin/, pembayaran/, identitas/, data/[resource]/ (CRUD generik)
src/components/       komponen antarmuka bersama
src/lib/              roles, akses, resources, pembayaran, situs, aktivitas-akun, riasec, redis, supabase/
public/               logo, ikon PWA
```

## Aturan akun tidak aktif

Pada beranda admin, akun ditandai bila belum pernah masuk lebih dari 7 hari sejak dibuat, atau tidak masuk lebih dari
60 hari. Batas diubah pada `src/lib/aktivitas-akun.ts`.

## Pengujian

Pemeriksaan otomatis (Playwright) dan skenario uji dijelaskan pada laporan kerja praktik, Bab III. Hasil akhir
dilengkapi uji manual pada data produksi oleh pengembang dan pihak madrasah.
