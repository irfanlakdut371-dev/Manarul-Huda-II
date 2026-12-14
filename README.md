# Website + Panel Admin Pondok Pesantren Manarul Huda II Cikijing

## Struktur
- `index.html`  : website publik (statis)
- `admin/`      : panel admin di alamat `/admin`
- `api/`        : server (Vercel Functions): login, pendaftar, konten
- Database      : Upstash Redis (gratis)

## Setup di Vercel (sekali saja)
1. Upload semua file ke GitHub, import repo di Vercel (Framework: Other).
2. Project > Storage (atau Marketplace) > tambah **Upstash Redis** > hubungkan ke project. Variabel database terisi otomatis.
3. Project > Settings > Environment Variables, tambahkan:
   - `ADMIN_PASSWORD`: password login admin (buat yang kuat)
   - `AUTH_SECRET`: teks acak minimal 32 karakter
4. Redeploy. Buka `https://domain-anda/admin`.

## Fitur admin
- Pendaftar: lihat, cari, filter, ubah status (baru/diverifikasi/diterima/ditolak), hapus, hubungi wali via WA, ekspor CSV (Excel).
- Berita: tambah/ubah/hapus, langsung terbit di website.
- Pengaturan: nomor WA, email, IG, maps, rekening donasi, biaya pendaftaran.

## Catatan
- Jika database belum terhubung, website publik tetap jalan memakai data bawaan `CFG` di index.html.
- Data pendaftar berisi data pribadi anak: pakai password kuat dan jangan dibagikan.
