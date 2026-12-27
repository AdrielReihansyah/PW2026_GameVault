# Panduan Lengkap Mekanisme Git & Pembagian Fitur Tim — PW2026_GameVault

Dokumen ini menjadi pegangan resmi tim agar alur Git di `https://github.com/AdrielReihansyah/PW2026_GameVault` **100% memenuhi kriteria Tugas Besar Praktikum Web (Bagian 6 & Bagian 8 PDF)** dan bebas miskomunikasi.

---

## 1. Aturan Wajib Penilaian Git (Sesuai PDF Halaman 11 & 14)

1. **Dilarang push langsung ke `main`.** Branch `main` hanya menerima kode lewat **Pull Request (PR)**.
2. **Tiap anggota bekerja di branch masing-masing:**
   - **Adriel Reihansyah Setiawan (`243040091`)** → `feat/adriel-auth`
   - **Dimas Muhammad Fadhil (`243040023`)** → `feat/dimas-katalog`
   - **Destrian Graha Pratama (`243040069`)** → `feat/destrian-detail-ulasan`
   - **Akbar Putra Pamungkas (`243040093`)** → `feat/akbar-backlog`
   - **Muhammad Aditya Prahaz (`243040096`)** → `feat/aditya-dashboard`
3. **Minimal 10 commit per anggota**, **tersebar di beberapa hari** (bagi menjadi minimal 2–4 hari berbeda, jangan 10 commit di jam yang sama).
4. **Minimal 2 Pull Request yang di-merge ke `main`** per anggota (PR #1 berisi 5 commit pertama, PR #2 berisi 5 commit berikutnya).
5. **Review Silang Wajib:** Setiap PR harus di-review (**Approve**) oleh **minimal 1 anggota lain** sebelum di-merge.
6. **Metode Merge Wajib:** Saat merge PR di GitHub, **WAJIB pilih `Create a merge commit`** (JANGAN pilih *Squash and merge*, karena *Squash* menggabungkan 5 commit menjadi 1 sehingga hitungan commit individu berkurang).
7. **Akun GitHub Masing-Masing:** `user.email` di Git lokal tiap anggota wajib sama dengan email akun GitHub-nya agar tercatat di tab *Contributors*.
8. **File `.env` Dilarang Ter-commit:** Pastikan `.env` tidak pernah masuk ke `git status`. Yang di-commit hanya `.env.example`.

---

## 2. Urutan Kerja Tim (Anti Bentrok & Anti Konflik — Merge Terpusat oleh Ketua)

```text
[Fase 0] Adriel (Ketua) invite 4 anggota + mentor jadi Collaborator, lalu kirim ZIP kode jadi (tanpa .git, node_modules, .env)
   ↓
[Fase 1 - WAJIB DULUAN] Adriel selesaikan PR #1 & PR #2 di branch feat/adriel-auth
   └── Dimas klik Approve Review → Adriel klik Merge (Create a merge commit) ke main
   ↓
[Fase 2 - PARALEL] Dimas, Destrian, Akbar, & Aditya masing-masing `git pull origin main` ke branch sendiri
   ├── Hari 1-2: Cicil 5 commit → Push → Buka PR #1 → Reviewer Approve → Adriel (Ketua) Merge ke main
   └── Hari 3-4: `git pull origin main` → Cicil 5 commit → Push → Buka PR #2 → Reviewer Approve → Adriel (Ketua) Merge ke main
```

### Aturan Review & Merge (Ketua Sebagai Gatekeeper `main`)
- **Seluruh tombol `Merge pull request` (`Create a merge commit`) hanya boleh ditekan oleh Adriel (Ketua)** agar urutan masuk ke `main` terkontrol dan bebas konflik.
- **Pembagian Reviewer (wajib klik *Approve* sebelum Adriel merge):**
  - PR **Adriel** (`feat/adriel-auth`) → di-review **Dimas**, lalu di-merge **Adriel**
  - PR **Dimas** (`feat/dimas-katalog`) → di-review **Destrian / Adriel**, lalu di-merge **Adriel**
  - PR **Destrian** (`feat/destrian-detail-ulasan`) → di-review **Akbar / Adriel**, lalu di-merge **Adriel**
  - PR **Akbar** (`feat/akbar-backlog`) → di-review **Aditya / Adriel**, lalu di-merge **Adriel**
  - PR **Aditya** (`feat/aditya-dashboard`) → di-review **Adriel**, lalu di-merge **Adriel**

---

## 3. Setup Awal di Laptop Masing-Masing Anggota

Jalankan sekali saja di awal:

```bash
# 1. Clone repo baru (jangan di folder lama)
git clone https://github.com/AdrielReihansyah/PW2026_GameVault.git
cd PW2026_GameVault

# 2. Set identitas Git sesuai akun GitHub masing-masing
git config user.name "Nama Lengkap Kamu"
git config user.email "email-yang-dipakai-di-github@gmail.com"

# 3. Pindah ke branch masing-masing (ganti sesuai namamu)
git checkout feat/NAMA-BRANCH-KAMU
```

---

## 4. Rincian 10 Commit & 2 PR per Anggota

> **Catatan:** Setiap kali selesai menyalin file dari folder ZIP kode jadi ke folder `PW2026_GameVault`, jalankan:
> `git status` → pastikan file sesuai & `.env` tidak muncul → `git add <file>` → `git commit -m "..."`.

### A. Adriel Reihansyah Setiawan (`243040091`) — `feat/adriel-auth` *(Dikerjakan Pertama)*

**PR #1 — Fondasi Database, Auth & Health Check (Hari 1)**
1. `chore: tambah dependensi prisma, better-auth, dan lucide-react`
   - File: `package.json`, `package-lock.json`, `next.config.ts`, `.env.example`, `.gitignore`
2. `feat: buat skema prisma 5 model dan migrasi awal postgresql`
   - File: `prisma/schema.prisma`, `prisma/migrations/`
3. `feat: tambah helper koneksi prisma, tipe dto, dan format respons api`
   - File: `lib/prisma.ts`, `lib/utils.ts`, `lib/routes.ts`, `lib/api-response.ts`, `lib/api-auth.ts`, `types/gamevault.ts`
4. `feat: konfigurasi better-auth dan proteksi route pada proxy`
   - File: `lib/auth.ts`, `lib/auth-client.ts`, `app/api/auth/`, `proxy.ts`
5. `feat: buat endpoint health check live, ready, startup, dan dependencies`
   - File: `app/health/`
   → `git push -u origin feat/adriel-auth` → Buat **PR #1** → Dimas Approve → Merge (`Create a merge commit`).

**PR #2 — Layout Utama, Login/Register, Seed & Dokumentasi (Hari 2)**
6. `style: atur palet warna, tipografi, dan komponen ui dasar`
   - File: `app/globals.css`, `app/layout.tsx`, `components/ui/`
7. `feat: buat navbar responsif dengan status login dan footer`
   - File: `components/layout/`
8. `feat: buat halaman masuk dan daftar akun pengguna`
   - File: `app/login/`, `app/register/`, `components/auth/`
9. `feat: buat script seed 12 game dan akun demo admin user`
   - File: `lib/seed-data.ts`, `prisma/seed.ts`
10. `docs: tambah readme, diagram erd, dan pembagian fitur kelompok`
    - File: `README.md`, `docs/erd.svg`
    → `git push origin feat/adriel-auth` → Buat **PR #2** → Dimas Approve → Merge (`Create a merge commit`).

---

### B. Dimas Muhammad Fadhil (`243040023`) — `feat/dimas-katalog`
*(Mulai setelah PR #2 Adriel masuk `main`. Jalankan `git pull origin main` dulu di branch `feat/dimas-katalog`)*

**PR #1 — Halaman Beranda & Katalog Dasar (Hari 1–2)**
1. `feat: buat query pengambilan data game dan genre dari prisma` → `lib/data.ts`
2. `feat: buat komponen kartu game dengan sampul, genre, dan rating` → `components/games/game-card.tsx`
3. `feat: buat section hero dan pilihan katalog di beranda` → `components/home/home-sections.tsx`
4. `feat: hubungkan halaman beranda ke daftar game unggulan` → `app/page.tsx`
5. `feat: buat halaman statis tentang arsitektur gamevault` → `app/tentang/page.tsx`
   → `git push -u origin feat/dimas-katalog` → **PR #1** → Destrian Approve → Merge.

**PR #2 — Live Search, Filter Genre & Halaman 404 (Hari 3–4)**
*(Jalankan `git pull origin main` dulu sebelum mulai commit ke-6)*
6. `feat: tambah komponen live search dan filter genre di katalog` → `components/games/catalog-explorer.tsx`
7. `feat: buat halaman katalog publik /games dengan filter awal` → `app/games/page.tsx`
8. `feat: tambah loading skeleton dan error boundary halaman katalog` → `app/games/loading.tsx`, `app/games/error.tsx`
9. `feat: buat halaman 404 custom saat judul game tidak ditemukan` → `app/not-found.tsx`
10. `fix: perjelas teks empty state saat hasil pencarian tidak ditemukan` → rapikan 1 baris pesan empty state di `components/games/catalog-explorer.tsx`
   → `git push origin feat/dimas-katalog` → **PR #2** → Destrian Approve → Merge.

---

### C. Destrian Graha Pratama (`243040069`) — `feat/destrian-detail-ulasan`
*(Mulai setelah PR #2 Adriel masuk `main`. Jalankan `git pull origin main` dulu)*

**PR #1 — Halaman Detail Game & API Publik CheapShark (Hari 1–2)**
1. `feat: buat modul integrasi api publik cheapshark di server` → `lib/cheapshark.ts`
2. `feat: buat panel perbandingan harga dan diskon toko digital` → `components/games/cheapshark-deals-panel.tsx`
3. `feat: buat halaman detail game memakai dynamic route slug` → `app/games/[slug]/page.tsx`
4. `feat: tambah loading dan error boundary untuk halaman detail game` → `app/games/[slug]/loading.tsx`, `app/games/[slug]/error.tsx`
5. `feat: tambah validasi input server untuk payload aplikasi` → `lib/validators.ts`
   → `git push -u origin feat/destrian-detail-ulasan` → **PR #1** → Akbar Approve → Merge.

**PR #2 — Rating, Ulasan Pembaca & Automated Test (Hari 3–4)**
*(Jalankan `git pull origin main` dulu sebelum mulai commit ke-6)*
6. `feat: buat endpoint GET dan POST /api/v1/reviews` → `app/api/v1/reviews/route.ts`
7. `feat: tambah endpoint PATCH dan DELETE ulasan dengan cek pemilik` → `app/api/v1/reviews/[id]/route.ts`
8. `feat: buat form rating bintang dan daftar ulasan komunitas` → `components/games/review-section-client.tsx`
9. `fix: pastikan tombol hapus ulasan hanya muncul untuk penulis atau admin` → rapikan kondisi/komentar di `components/games/review-section-client.tsx`
10. `test: tambah unit test vitest untuk validasi payload dan envelope api` → `vitest.config.ts`, `tests/validators.test.ts`
   → `git push origin feat/destrian-detail-ulasan` → **PR #2** → Akbar Approve → Merge.

---

### D. Akbar Putra Pamungkas (`243040093`) — `feat/akbar-backlog`
*(Mulai setelah PR #2 Adriel masuk `main`. Jalankan `git pull origin main` dulu)*

**PR #1 — REST API Backlog & Widget Halaman Detail (Hari 1–2)**
1. `feat: buat endpoint GET dan POST /api/v1/backlogs untuk user login` → `app/api/v1/backlogs/route.ts`
2. `feat: buat endpoint PATCH dan DELETE /api/v1/backlogs/[id]` → `app/api/v1/backlogs/[id]/route.ts`
3. `fix: tolak akses ubah backlog milik user lain dengan kode 403` → rapikan komentar/validasi ABAC di `app/api/v1/backlogs/[id]/route.ts`
4. `feat: buat form simpan wishlist dan status bermain di detail game` → `components/games/backlog-quick-form.tsx`
5. `fix: tampilkan ajakan login jika pengunjung belum masuk akun` → rapikan copy tombol di `components/games/backlog-quick-form.tsx`
   → `git push -u origin feat/akbar-backlog` → **PR #1** → Aditya Approve → Merge.

**PR #2 — Papan Backlog & Wishlist Pribadi (Hari 3–4)**
*(Jalankan `git pull origin main` dulu sebelum mulai commit ke-6)*
6. `feat: buat papan filter tab wishlist, sedang dimainkan, dan tamat` → `components/backlog/backlog-board-client.tsx`
7. `feat: buat halaman /backlog dengan verifikasi session di server` → `app/backlog/page.tsx`
8. `feat: tambah kartu ringkasan total judul dan akumulasi jam bermain` → rapikan label ringkasan di `components/backlog/backlog-board-client.tsx`
9. `fix: tambah konfirmasi sebelum menghapus item dari wishlist pribadi` → rapikan pesan konfirmasi di `components/backlog/backlog-board-client.tsx`
10. `docs: perbarui panduan pembagian fitur tim pada folder docs` → `docs/PANDUAN-TIM-DAN-GIT.md`
   → `git push -u origin feat/akbar-backlog` → **PR #2** → Aditya Approve → Merge.

---

### E. Muhammad Aditya Prahaz (`243040096`) — `feat/aditya-dashboard`
*(Mulai setelah PR #2 Adriel masuk `main`. Jalankan `git pull origin main` dulu)*

**PR #1 — REST API Master Data & Proteksi Dashboard (Hari 1–2)**
1. `feat: buat rest api CRUD game di /api/v1/games` → `app/api/v1/games/route.ts`, `app/api/v1/games/[id]/route.ts`
2. `feat: buat rest api CRUD genre di /api/v1/genres` → `app/api/v1/genres/route.ts`, `app/api/v1/genres/[id]/route.ts`
3. `feat: buat rest api CRUD publisher dengan cek relasi game` → `app/api/v1/publishers/route.ts`, `app/api/v1/publishers/[id]/route.ts`
4. `feat: kunci akses dashboard agar hanya bisa dibuka role admin` → `app/dashboard/layout.tsx`, `components/dashboard/dashboard-nav.tsx`
5. `feat: buat halaman ringkasan statistik dan distribusi genre admin` → `app/dashboard/page.tsx`
   → `git push -u origin feat/aditya-dashboard` → **PR #1** → Adriel Approve → Merge.

**PR #2 — Halaman CRUD Admin, Moderasi & Postman (Hari 3–4)**
*(Jalankan `git pull origin main` dulu sebelum mulai commit ke-6)*
6. `feat: buat halaman kelola game dengan relasi select dan pagination` → `components/dashboard/admin-games-manager.tsx`, `app/dashboard/games/page.tsx`
7. `feat: buat halaman CRUD genre pada dashboard admin` → `components/dashboard/admin-genres-manager.tsx`, `app/dashboard/genres/page.tsx`
8. `feat: buat halaman CRUD publisher pada dashboard admin` → `components/dashboard/admin-publishers-manager.tsx`, `app/dashboard/publishers/page.tsx`
9. `feat: buat halaman moderasi dan hapus ulasan pengguna` → `components/dashboard/admin-reviews-manager.tsx`, `app/dashboard/reviews/page.tsx`
10. `docs: ekspor koleksi pengujian postman untuk seluruh endpoint api` → `docs/postman-collection.json`
   → `git push -u origin feat/aditya-dashboard` → **PR #2** → Adriel Approve → Merge.
