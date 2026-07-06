# Panduan Membuat Dashboard SIGERTA Online

Folder **`docs/`** berisi `index.html` = salinan dashboard terbaru. Inilah yang dipublikasikan. Tugas screening harian selalu menyalin dashboard terbaru ke `docs/index.html`, jadi cukup deploy sekali lalu update mengalir otomatis.

> ⚠️ **Perhatian data:** mempublikasikan dashboard membuat seluruh isinya (lokasi kejadian, jumlah korban, tautan sumber) dapat diakses siapa saja. Pastikan sesuai kebijakan PVMBG/ESDM. Bila hanya untuk internal, gunakan Netlify berproteksi password atau repo GitHub privat — bukan situs publik. (File `.gitignore` sudah diatur agar JSON mentah, hasil screening, dan folder prototipe TIDAK ikut terpublikasi — hanya `docs/` dan panduan ini.)

---

## Cara tercepat (otomatis): jalankan `deploy_sigerta.bat`

Di folder proyek sudah ada **`deploy_sigerta.bat`**. Langkah:

1. **Buat token GitHub (PAT):** github.com → Settings → Developer settings → *Personal access tokens* → *Fine-grained tokens* → *Generate*. Beri akses **Contents: Read and write** ke repo tujuan. Salin token-nya.
2. **Buat repo kosong** di github.com (mis. `sigerta-dashboard`).
3. Klik-kanan **`deploy_sigerta.bat`** → *Edit*, isi 3 baris paling atas:
   - `GH_USER` = username GitHub Anda
   - `GH_REPO` = nama repo (mis. `sigerta-dashboard`)
   - `GH_TOKEN` = token dari langkah 1
   Simpan, lalu **klik dua kali** file itu untuk menjalankannya.
4. Setelah push pertama berhasil: repo → **Settings → Pages → Source: Deploy from a branch → Branch: `main`, Folder: `/docs` → Save**.
5. URL publik Anda: `https://<GH_USER>.github.io/<GH_REPO>/`

Sesudah ini, tugas harian akan menyalin dashboard terbaru ke `docs/index.html` dan otomatis `git push` → situs ikut ter-update tiap hari.

> Catatan keamanan: token tersimpan di dalam remote URL (`.git/config`) di komputer Anda agar push bisa berjalan tanpa login ulang. Jaga folder ini tetap privat. Untuk mencabut, hapus/rotasi token di GitHub.

---

## Alternatif tanpa git — Netlify Drop (cepat, update manual)

1. Buka **https://app.netlify.com/drop**, login/daftar gratis.
2. Seret folder **`docs/`** ke area drop → langsung dapat URL publik.
3. **Update:** seret ulang folder `docs/` ke situs yang sama (menu *Deploys*), atau hubungkan Netlify ke repo GitHub agar otomatis.
4. Untuk akses **internal saja**: Netlify → Site settings → *Access control* → *Password protection*.

---

## Ringkas
- **Auto-update harian →** jalankan `deploy_sigerta.bat` sekali + aktifkan Pages `/docs`.
- **Cepat & manual →** Netlify Drop folder `docs/`.
- Yang dipublikasikan selalu: **`docs/index.html`** (disegarkan otomatis oleh tugas screening harian).
