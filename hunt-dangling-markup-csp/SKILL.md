---
name: hunt-dangling-markup-csp
description: Eksploitasi HTML injection ketika XSS diblokir CSP ketat: dangling markup (atribut tak tertutup yang menelan markup berikutnya), base target/window.name, dangling iframe, dan form hijacking via button formaction bila form-action tidak diatur.
---

# Dangling Markup & Form Hijacking saat CSP Ketat

> Skill tulisan sendiri dari riset writeup publik. Hanya untuk target resmi in-scope dengan izin program.

## Kapan dipakai
Refleksi HTML injection (bukan script) pada halaman terautentikasi yang memuat token rahasia (CSRF token) di markup setelah titik injeksi, dengan CSP yang memblokir script/subresource eksternal.

## Prasyarat / scope
Gunakan akun uji sendiri dan halaman/token milikmu; tujuan bukti adalah token uji milikmu tiba di kolaborator atau window.name berisi penanda uji — jangan panen token pengguna nyata. Payload cukup penanda unik, bukan data sesi.

## Metodologi deteksi
1. Konfirmasi konteks injeksi: refleksi di body/atribut, karakter yang lolos (< > " '), dan posisi relatif terhadap form/token di DOM.
2. Baca CSP: default-src, img-src, base-uri, form-action, frame-src; tentukan kanal yang masih terbuka (gambar, form, navigasi, window.name).
3. Bila img-src longgar: uji dangling img src tak tertutup yang menelan markup berikutnya sampai tanda kutip berikutnya, arahkan ke kolaborator; verifikasi penanda uji yang ikut terkirim.
4. Bila CSP ketat tapi base-uri/form-action longgar: uji base target tak tertutup dan button formaction yang membelokkan form yang ada ke kolaborator (method GET) dengan akun uji.
5. Periksa pertahanan browser modern (proteksi dangling markup Chrome) dan varian iframe name bila relevan; catat browser yang diuji.
6. Ukur interaksi yang dibutuhkan (tanpa klik / satu klik) untuk penilaian severity yang jujur.

## Bukti yang cukup (berhenti di bukti)
Token/penanda uji milikmu sendiri terkirim ke kolaborator atau terbaca via window.name dari halaman uji, padahal script diblokir CSP. Berhenti; jangan gunakan token untuk mengubah akun siapa pun selain akun uji bila perlu membuktikan rantai.

## False positive
Refleksi ter-encode; tidak ada rahasia setelah titik injeksi sebelum tanda kutip berikutnya; CSP form-action/base-uri 'self'/'none' dan base tag sah sudah ada; browser memblokir dangling markup.

## Dampak
Pencurian CSRF token lalu aksi atas nama korban, kebocoran isi halaman terautentikasi tanpa XSS.

## Perbaikan
Perbaiki injeksi HTML di akarnya (encoding kontekstual); CSP tambahkan form-action dan base-uri ketat; taruh base target sah di awal dokumen; token CSRF jangan di markup yang bisa ditelan injeksi sebelum titik refleksi umum.

## Format laporan singkat
- Judul: [kelas bug] pada [fitur/endpoint] memungkinkan [dampak] bagi [peran penyerang].
- Ringkasan: satu-dua kalimat akar masalah dan batas yang dilanggar.
- Langkah reproduksi: akun uji yang dipakai, request/langkah minimal, hasil yang diamati vs yang diharapkan.
- Bukti: tangkapan layar/log secukupnya dengan data uji sendiri; sebutkan apa yang sengaja tidak dilakukan (tidak mengambil data/kredensial nyata).
- Dampak & prasyarat: interaksi korban, peran, dan kondisi yang dibutuhkan, dinilai jujur.
- Perbaikan yang disarankan: mengacu bagian Perbaikan di atas.

## Sumber inspirasi
- Evading CSP with DOM-based dangling markup — PortSwigger Research: https://portswigger.net/research/evading-csp-with-dom-based-dangling-markup
- Bypassing CSP with dangling iframes — PortSwigger Research: https://portswigger.net/research/bypassing-csp-with-dangling-iframes
