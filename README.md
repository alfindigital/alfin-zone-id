# alfin.zone.id — pengalih ke alfin.ai.id

Sejak 14 Des 2026 (ACC owner) semua alamat `alfin.zone.id` dialihkan permanen (301) ke `https://alfin.ai.id/` lewat `public/_redirects`. Rumah CV dan portofolio utama ada di `https://alfin.ai.id/` (kode sumber di repo `porto/alfindigital-cv`).

`index.html` di root hanya sisa versi hub lama dan tidak ikut dipublikasikan ke Cloudflare Pages.

## Infrastruktur
* **Folder lokal:** `C:\Users\GEEKOM A8\Documents\porto\alfin-zone-id`
* **Folder publikasi:** `public/` (hanya `_redirects`, `_headers`, `robots.txt` agar file repo internal tidak ikut terunggah)
* **Hosting:** Cloudflare Pages (project `alfin-zone`), default `https://alfin-zone.pages.dev`
* **DNS:** [Zone.ID](https://my.zone.id), CNAME `@` -> `alfin-zone.pages.dev`

## Ubah tujuan pengalihan
1. Edit `public/_redirects` (dan samakan `_redirects` di root).
2. `npx wrangler pages deploy public --project-name alfin-zone`
3. Cek: `curl -sI https://alfin.zone.id/` harus `301` dengan `location` yang baru.
