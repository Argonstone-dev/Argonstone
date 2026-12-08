# Argonstone — Portofolio (GitHub Pages)

Portofolio mobile-first buat GitHub Pages. Pure HTML/CSS/JS, no build, no dependency.

## Cara deploy

1. Extract zip ini.
2. Buat repo baru di GitHub, misalnya `argonstone.github.io` (atau nama bebas).
3. Upload `index.html`, `style.css`, dan `script.js` ke repo.
4. Settings → Pages → Source: `main` branch, folder `/ (root)`.
5. Selesai — tunggu ±1 menit, site live di `https://<username>.github.io/`.

## Kustomisasi

- Edit teks di `index.html` langsung.
- Warna tema di `:root` di `style.css` (variable `--accent` & `--accent-2`).
- Ada dark/light mode toggle, pilihan disimpan di `localStorage`.
- Kalau mau pakai domain sendiri, tambahkan file `CNAME`.
