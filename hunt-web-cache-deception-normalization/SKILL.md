---
name: hunt-web-cache-deception-normalization
description: Hunting web cache deception (WCD) modern: discrepancy normalisasi/delimiter antara CDN/cache dan origin sehingga respons terautentikasi tersimpan di URL statis. Pakai saat target di belakang CDN/cache bersama dan punya halaman akun dinamis.
---

# Web Cache Deception via Normalization & Delimiter Discrepancy

> Skill tulisan sendiri dari riset writeup publik. Hanya untuk target resmi in-scope dengan izin program.

## Kapan dipakai
Target di belakang CDN/reverse-proxy cache (header Age, X-Cache, CF-Cache-Status, Via) dan punya endpoint terautentikasi yang mengembalikan data pribadi/CSRF token. Skill hunt-cache-poison generik fokus poisoning unkeyed input; draf ini fokus deception: cache rule + parser path yang tidak sepakat.

## Prasyarat / scope
Dua akun uji milik sendiri (A=korban simulasi, B=pengambil tanpa cookie), URL unik per percobaan (cache-buster acak di segmen yang tidak mengubah rute), izin program untuk pengujian cache. Jangan pernah memancing pengguna nyata atau membaca cache berisi data orang lain; kalau URL uji ternyata berisi data bukan milikmu, berhenti dan laporkan tanpa menyalin isinya.

## Metodologi deteksi
1. Petakan cache: minta aset statis dua kali, catat header hit/miss, Age, dan apakah query string masuk cache key.
2. Baseline: GET halaman akun A (mis. /account) dan varian sampah acak (/account/<acak>) untuk tahu origin mengabaikan suffix atau 404.
3. Uji keluarga ekstensi statis: tambahkan .css/.js/.png/.avif/.ico/.txt pada path akun A dengan penanda unik; bandingkan status, content-type, dan apakah body = halaman akun.
4. Uji delimiter origin: sisipkan ; %3b ? %3f %00 %0a # dan matrix-param sebelum suffix statis; origin yang memotong path di delimiter tapi cache yang mengunci URL utuh adalah sinyal utama.
5. Uji normalisasi: dot-segment ter-encode (%2e%2e%2f), double-slash, backslash, dan prefix direktori statis (/static/../account) serta exact-match file (robots.txt/favicon.ico) — catat siapa yang menormalisasi: cache, origin, keduanya, atau tidak ada.
6. Konfirmasi penyimpanan: minta URL kandidat sebagai A sekali, lalu minta URL yang sama persis tanpa cookie / sebagai B; ulangi untuk melihat hit. Gunakan penanda unik milik A (mis. nama tampilan uji) sebagai bukti, bukan token.
7. Ukur jendela: catat TTL/Age dan apakah purge/rotasi URL unik memitigasi; jangan memperpanjang dengan trafik berulang ke URL yang sama berisi data uji sensitif.

## Bukti yang cukup (berhenti di bukti)
Satu URL unik: respons A (berisi penanda uji A) kemudian disajikan ke request tanpa autentikasi dengan indikasi cache hit. Itu cukup; jangan ambil CSRF token/session orang lain, jangan kirim link ke korban nyata.

## False positive
Halaman publik yang memang sama untuk semua orang; cache privat per-user (Vary: Cookie/Authorization yang benar); origin 404/redirect untuk suffix; hit hanya karena browser cache lokal (uji dengan klien bersih).

## Dampak
Kebocoran data akun, CSRF token, API key halaman profil ke siapa pun yang tahu/menebak URL; rantai ke account takeover bila token ikut tersimpan.

## Perbaikan
Jangan cache respons terautentikasi (Cache-Control: private, no-store di origin dan hormati di CDN); cache hanya allowlist path statis sejati, bukan ekstensi; samakan normalisasi cache-origin; tolak delimiter aneh di path dinamis; sertakan penanda auth di cache key bila harus cache.

## Format laporan singkat
- Judul: [kelas bug] pada [fitur/endpoint] memungkinkan [dampak] bagi [peran penyerang].
- Ringkasan: satu-dua kalimat akar masalah dan batas yang dilanggar.
- Langkah reproduksi: akun uji yang dipakai, request/langkah minimal, hasil yang diamati vs yang diharapkan.
- Bukti: tangkapan layar/log secukupnya dengan data uji sendiri; sebutkan apa yang sengaja tidak dilakukan (tidak mengambil data/kredensial nyata).
- Dampak & prasyarat: interaksi korban, peran, dan kondisi yang dibutuhkan, dinilai jujur.
- Perbaikan yang disarankan: mengacu bagian Perbaikan di atas.

## Sumber inspirasi
- Gotta Cache 'em all: bending the rules of web cache exploitation — PortSwigger Research (PDF): http://portswigger.net/kb/papers/kapvrid/gotta-cache-em-all.pdf
- Top 10 Web Hacking Techniques of 2017 — PortSwigger Research: https://portswigger.net/research/top-10-web-hacking-techniques-of-2017
- Web Cache Deception Behind Modern CDNs — FutaqSec: https://www.futaqsec.com/blog/web-cache-deception-cdn
