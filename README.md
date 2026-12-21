# Keuanganku

Aplikasi web sederhana untuk membagi pemasukan ke empat pos: Biaya Hidup, Tabungan Menikah, Investasi, dan Dana Darurat.

## Fitur
- Catat pemasukan dengan pembagian otomatis (pilihan persen atau atur sendiri)
- Catat pengeluaran dari pos Biaya Hidup
- Saldo awal dan target tiap pos
- Laporan bulanan dengan grafik
- Cadangan data (unduh dan pulihkan)
- Bisa dipasang di layar utama HP (PWA) dan jalan tanpa internet

## Data
Semua data tersimpan di browser perangkat yang dipakai, tidak dikirim ke server mana pun. Unduh cadangan secara berkala lewat menu Atur.

## Cara menayangkan di GitHub Pages
1. Buat repository baru di GitHub (Public), misalnya `keuanganku`.
2. Klik **Add file**, lalu **Upload files**. Unggah semua file di folder ini: `index.html`, `manifest.json`, `sw.js`, `icon.svg`, `README.md`.
3. Klik **Commit changes**.
4. Buka **Settings**, lalu **Pages**. Pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
5. Tunggu 1 sampai 2 menit. Alamatnya: `https://USERNAME.github.io/keuanganku/`
6. Di HP, buka alamat itu lalu pilih **Tambahkan ke layar utama** dari menu browser.

Untuk memperbarui, unggah ulang file dengan nama yang sama.
