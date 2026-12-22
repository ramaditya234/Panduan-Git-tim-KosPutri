# SOP & Tutorial Git Tim — ProjekKosPutri

**Repository:** `https://github.com/ramaditya234/ProjekKosPutri`  
**Tim:** Joya (PM / UI-UX), Ridho (Database / Backend), Sandy (System Analyst / Backend / QA)

---

## Aturan Wajib (Baca Sebelum Mulai Ngoding)

1. **Nama branch utama tim adalah `Dev` (huruf `D` besar).** Git membedakan huruf besar/kecil — jangan gunakan `dev`.
2. **Dilarang *commit*, *push*, atau membuat PR langsung ke `main`.** Branch `main` khusus untuk versi stabil akhir sprint. Saat membuat PR di GitHub, **wajib ganti `base:` ke `Dev` secara manual**.
3. **Dilarang mengedit atau *push* langsung ke `Dev`.** Setiap tugas atau perbaikan bug wajib memakai **branch baru** dari `Dev` terbaru.
4. **Jangan gunakan kembali branch lama yang sudah di-*merge*** (contoh: `fitur-login`, `fitur-verifikasi`, `fitur-role-pemilik`, `fix/sinkronisasi-skema-dan-bug`, `layout-utama`, `feat/integrasi-layout-utama`).
5. **Satu sumber kebenaran database:** jangan impor file `.sql` manual dan jangan ubah struktur tabel sepihak. Semua perubahan skema wajib lewat **1 PR migrasi + seeder** yang disepakati tim.

---

## Urutan Kerja Harian

*(Jalankan seluruh perintah terminal di dalam folder `ProjekKosPutri` lokal masing-masing.)*

### 1. Cek Perubahan Lokal Sebelum Pindah Branch
```cmd
git status
```
* **Tanda selesai:** tertulis `nothing to commit, working tree clean`.

### 2. Pindah ke `Dev` dan Tarik Kode Terbaru (*Pull*)
```cmd
git checkout Dev
git pull origin Dev
```
* **Tanda selesai:** muncul `Already up to date.` atau daftar file terbaru berhasil ditarik tanpa konflik.

### 3. Sinkronkan Database & Frontend Setelah *Pull*
* **Jika ada perubahan di `database/migrations/` atau `database/seeders/`:**
  ```cmd
  php artisan migrate:fresh --seed
  ```
* **Jika ada perubahan di `package.json`, `package-lock.json`, `resources/css/`, atau `resources/js/`:**
  ```cmd
  npm install
  npm run build
  ```
* **Tanda selesai:** migrasi/seeder `DONE` tanpa error merah dan `npm run build` selesai bersih.

### 4. Buat Branch Baru dari `Dev`
```cmd
git checkout -b feat/nama-fitur
```
* Gunakan awalan **`feat/`** untuk fitur baru atau **`fix/`** untuk perbaikan bug (huruf kecil semua, tanpa spasi, pisahkan dengan `-`). Contoh: `feat/crud-kamar`, `fix/validasi-tagihan`.
* **Tanda selesai:** `git branch --show-current` menampilkan nama branch barumu (bukan `Dev` dan bukan `main`).

### 5. Ngoding & Uji Lokal Sebelum *Commit*
Patokan proyek di `Dev` yang wajib diikuti:
* **Kolom nama user:** pakai **`->nama`** (bukan `->name`).
* **Nama rute aktif saat ini:** `dashboard`, `penghuni.index`, `penyewaan.index`, `tagihan.index`, `verifikasi.index`, `kos.profile`.
* **Layout Blade:** halaman Admin/Pemilik memakai `@extends('layouts.app')`; halaman Penyewa memakai `@extends('layouts.penyewa')`.
* **Skema `pembayaran` & `tagihan`:** `metode_pembayaran`, `bukti_tf`, `created_at`, `status_tagihan`, serta enum `pembayaran.status` = `menunggu`, `diterima`, `ditolak`.

Sebelum *commit*, jalankan pengujian:
```cmd
php artisan route:list
php artisan view:clear
php artisan test
```
*(Tambahkan `npm run build` jika menyentuh CSS/JS/Blade.)*

### 6. Periksa Daftar File Sebelum *Commit*
```cmd
git status -s
```
**DILARANG ikut masuk ke repository:**
* `.env`
* File dump `.sql` manual (mis. `db_kosputri.sql`)
* File alat bantu/konfigurasi lokal: `CLAUDE.md`, `boost.json`
* `composer.json` / `composer.lock` (kecuali tim sepakat menambah paket PHP)
* File uji/dummy sementara, `vendor/`, dan `node_modules/`

### 7. *Stage*, *Commit*, dan *Push* ke GitHub
```cmd
git add -A
git commit -m "feat: deskripsi singkat perubahan"
git push -u origin feat/nama-fitur
```
*(Ganti `feat:` dengan `fix:` jika memperbaiki bug.)*

### 8. Buat Pull Request (PR) di GitHub
1. Buka repo `ProjekKosPutri` di GitHub → klik **Compare & pull request** (atau tab **Pull requests → New pull request**).
2. **Pastikan arah branch sudah benar:**
   * **`base:`** wajib **`Dev`** *(bukan `main`!)*
   * **`compare:`** nama branch kerjamu (`feat/nama-fitur`)
3. Isi judul dan deskripsi ringkas (termasuk catatan bila tim perlu menjalankan `migrate:fresh --seed` atau `npm install && npm run build`).
4. Pastikan status hijau (**Able to merge**), lalu klik **Create pull request**.

### 9. Setelah PR Di-*merge* ke `Dev`
```cmd
git checkout Dev
git pull origin Dev
```

---

## Panduan Anti-Salah

| Kesalahan | Cara Menghindari / Mengatasi |
| :--- | :--- |
| **PR salah arah ke `main`** | **Jangan klik *Resolve conflicts* atau *Merge*!** Klik **Edit** (ikon pensil) di samping judul PR → ganti `base: main` ke **`base: Dev`** → klik **Change base**. |
| **Lupa `npm install && npm run build`** | Wajib dijalankan setiap ada perubahan pada `package.json` atau aset frontend. |
| **Pakai file `.sql` lama / kolom tidak sinkron** | Jangan impor `.sql` manual; jalankan `php artisan migrate:fresh --seed`. Gunakan kolom `nama`, bukan `name`. |
| **File lokal ikut terbawa** | Selalu cek `git status -s` sebelum `git add`. Jika terlanjur masuk *stage*, keluarkan dengan `git reset HEAD nama-file`. |