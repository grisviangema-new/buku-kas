# Buku Kas & Jurnal Trading (PWA offline)

Aplikasi pencatatan keuangan double-entry + jurnal trading/investasi.
Semua data tersimpan di perangkat (IndexedDB browser), tidak dikirim ke server mana pun.

## Pasang di GitHub Pages
1. Buat repo baru, misalnya `buku-kas`, lalu unggah semua file di folder ini.
2. Settings → Pages → Source: *Deploy from a branch* → branch `main`, folder `/ (root)`.
3. Buka `https://<username>.github.io/buku-kas/`, lalu "Install app" / "Tambahkan ke layar utama".

## Mulai
- Pertama kali dibuka: pilih **Pulihkan dari file cadangan** lalu pilih `buku-kas-awal.json`
  (bagan akun, saldo per 1 Des 2026, dan budget dari Excel lama), atau mulai dengan bagan akun standar.
- **Jangan unggah file cadangan .json ke repo**: repo GitHub Pages bersifat publik.

## Sektor: pribadi, usaha, investasi
Setiap akun pendapatan/beban masuk satu sektor. Bawaannya ditebak dari kelompok teratas
(`usaha` → Usaha, `investasi` → Investasi, selain itu Pribadi) dan bisa diubah di Pengaturan → klik akun.
Laba-rugi, Budget, Riwayat, dan Analisis biaya bisa dilihat per sektor.

## Barang (HP, motor, laptop, dll.)
- **+ Catat → Beli barang**: harga menjadi aset, penyusutan garis lurus dihitung otomatis tiap akhir bulan.
- Kredit: isi harga tunai dan DP; cicilan dibayar lewat tombol *Bayar cicilan* (pokok di Jumlah, bunga di isian biaya).
- Servis, bensin, aksesori: catat sebagai pengeluaran dan pilih barangnya di *Untuk barang*.
- Pengeluaran lama bisa diubah: buka transaksinya di Riwayat → *Catat sebagai barang*.
- Entri penyusutan tidak disimpan, selalu dihitung ulang dari data barang.

## Cadangan
Pengaturan → Cadangan lengkap (JSON). Buat rutin (aplikasi mengingatkan setiap 7 hari)
dan pakai file yang sama untuk memindahkan data ke HP/laptop lain.

## Update aplikasi
Ganti `index.html` di repo, lalu naikkan `VERSI` di `sw.js` (mis. `bukukas-v3`) supaya cache lama diganti.
