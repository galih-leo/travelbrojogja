# TravelBro Jogja

Situs statis untuk TravelBro Jogja — antar jemput bandara YIA & travel companion wisata di Gunungkidul, Wonogiri, dan Pacitan. Tersedia dalam 4 bahasa: Indonesia (ID), English (EN), Русский (RU), 日本語 (JP).

## Struktur

```
/                     -> versi Bahasa Indonesia (default)
  index.html          -> Profil
  antar-jemput.html    -> Rute & harga antar jemput bandara
  travel-companion.html -> Aktivitas sport/outdoor & retreat
/en/                  -> versi English
/ru/                  -> versi Русский
/jp/                  -> versi 日本語
CNAME                 -> domain kustom untuk GitHub Pages (travelbrojogja.my.id)
```

Semua halaman berdiri sendiri (self-contained) — CSS dan foto sudah di-embed langsung di tiap file HTML, jadi tidak butuh file eksternal apa pun untuk tampil dengan benar.

## Cara deploy ke GitHub Pages

1. Buat repository baru di GitHub, misalnya `travelbrojogja`.
2. Upload seluruh isi folder ini ke root repository (jangan taruh di dalam sub-folder lagi).
3. Buka **Settings → Pages** di repository, pilih source branch `main`, folder `/ (root)`, lalu simpan.
4. Di pengaturan DNS domain (`travelbrojogja.my.id`), arahkan:
   - **A record** (root domain) ke 4 IP GitHub Pages:
     ```
     185.199.108.153
     185.199.109.153
     185.199.110.153
     185.199.111.153
     ```
   - **CNAME record** untuk `www` ke `<username-github>.github.io`
5. Tunggu propagasi DNS, GitHub Pages akan otomatis mengaktifkan HTTPS untuk domain ini.

## Kontak WhatsApp

Nomor WhatsApp bisnis yang terpasang di semua tombol booking: **+62 858-6353-5472**
