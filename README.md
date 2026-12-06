# RFES Website — RC2.6.8 / FIX17
Website statis berbahasa Indonesia, self-contained: index.html sudah berisi CSS, JavaScript, dan gambar JPEG publik yang disamarkan. Tidak memerlukan server aplikasi, framework, CDN, atau database. Tidak menyertakan APK, cellfile, source Android, log mentah atau buku internal.

## Preview
Buka index.html di browser. Pastikan gambar, kalkulator dan tautan berfungsi.

## Publikasi melalui GitHub Pages (repo website terpisah)
1. Review isi index.html, terutama data yang boleh dipublikasikan dan klaim pengujian. Jangan upload data internal tanpa izin.
2. Buat repository publik BARU `RFES-Website` pada akun GitHub Anda. Jangan ubah visibility repository Android atau menaruh source/cellfile di repository website.
3. Upload hanya `index.html`, `.nojekyll` dan bila diinginkan `README.md` ke branch `main`.
4. Settings → Pages → Build and deployment → Source: Deploy from a branch → main → /(root) → Save.
5. Setelah deployment sukses, buka URL yang tampil pada Settings → Pages. Jika akun dan repo sesuai, URL yang diharapkan: https://jokoenom1984-a11y.github.io/RFES-Website/ (belum terverifikasi aktif).

Alternatif Termux (hanya jalankan setelah review dan menyetujui publikasi; memerlukan gh auth login, git, unzip, akses penyimpanan):
```
(
set -e
ZIP=/sdcard/Download/RFES_Website_GitHubPages.zip
test -f "$ZIP"
DIR=$(mktemp -d "$HOME/rfes-web.XXXXXX")
unzip -q "$ZIP" -d "$DIR"
cd "$DIR"
git init -b main
git add index.html .nojekyll README.md
git commit -m "Initial RFES documentation website"
gh repo create jokoenom1984-a11y/RFES-Website --public --source=. --remote=origin --push
)
```
Jika repo sudah ada, jangan jalankan ulang perintah create; gunakan repository yang sesuai atau buat dengan nama lain. Aktifkan Pages via Settings seperti langkah 4. Tidak ada perubahan pada repo Android. URL belum aktif sampai dipublikasikan.

Dokumentasi GitHub: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Pemeliharaan
Perbarui versi, screenshot yang aman, hasil pengujian dan status approval setelah memperoleh bukti. Jangan menyatakan RFES tersertifikasi atau akurat absolut sebelum pengujian yang sesuai.
