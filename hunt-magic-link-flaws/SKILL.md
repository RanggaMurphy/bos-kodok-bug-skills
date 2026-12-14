---
name: hunt-magic-link-flaws
description: Hunting cacat magic link: token bocor di respons API, parameter redirect/URI yang membelokkan token ke penyerang, token dipakai ulang/tidak kedaluwarsa, token = session id (fixation), deep link mobile tak terverifikasi, dan token terikat lemah ke akun/perangkat.
---

# Magic Link & Passwordless Login Flaws

> Skill tulisan sendiri dari riset writeup publik. Hanya untuk target resmi in-scope dengan izin program.

## Kapan dipakai
Login passwordless via email/SMS, 'sign in with link', undangan bergabung yang sekaligus login, deep link aplikasi mobile untuk autentikasi.

## Prasyarat / scope
Semua pengujian dengan mailbox/akun uji milikmu; membuktikan pembelokan cukup token milikmu tiba di kolaborator. Jangan meminta magic link untuk email orang nyata dan jangan memakai token siapa pun selain milikmu.

## Metodologi deteksi
1. Petakan alur: request link, parameter yang dikirim (email, redirect, uri, return_to, platform), isi email, endpoint verifikasi, sesi yang diterbitkan.
2. Periksa respons API request-link: apakah token/URL login ikut dikembalikan ke peminta (bocor tanpa akses inbox).
3. Uji parameter URI/redirect: ganti host tujuan dengan kolaborator dan varian subdomain-lookalike; apakah email yang tiba (di mailbox ujimu) menunjuk ke kolaborator sambil membawa token.
4. Uji siklus token: pakai ulang setelah login, pakai setelah minta link baru, pakai setelah logout/ganti email, umur token, dan apakah token sama dengan session cookie yang diterbitkan.
5. Uji ikatan: token diminta untuk akun A dipakai di browser/perangkat lain, dan token untuk email yang belum terdaftar menciptakan akun/merge.
6. Mobile: periksa verifikasi App Links/Universal Links (assetlinks/apple-app-site-association) untuk domain deep link autentikasi; domain tak terverifikasi = aplikasi lain bisa menangkap token.
7. Periksa kebocoran via referrer/log: token di URL yang dimuat resource pihak ketiga di halaman verifikasi.

## Bukti yang cukup (berhenti di bukti)
Salah satu dengan akun uji: token tiba di kolaborator karena parameter yang dimanipulasi; token dikembalikan API tanpa inbox; token bisa dipakai ulang setelah login; token = session id. Berhenti di akun uji.

## False positive
Token sekali pakai, umur pendek, terikat akun, redirect allowlist ketat, sesi baru diterbitkan terpisah dari token, deep link terverifikasi.

## Dampak
Account takeover satu klik, session fixation, pengambilalihan akun yang belum terdaftar (pre-hijacking).

## Perbaikan
Token acak sekali pakai umur pendek, hash saat disimpan, invalidasi setelah pakai/link baru; allowlist redirect/URI persis; terbitkan session id baru yang berbeda; verifikasi App Links/Universal Links; jangan kembalikan token di respons API; halaman verifikasi tanpa resource pihak ketiga dan Referrer-Policy ketat.

## Format laporan singkat
- Judul: [kelas bug] pada [fitur/endpoint] memungkinkan [dampak] bagi [peran penyerang].
- Ringkasan: satu-dua kalimat akar masalah dan batas yang dilanggar.
- Langkah reproduksi: akun uji yang dipakai, request/langkah minimal, hasil yang diamati vs yang diharapkan.
- Bukti: tangkapan layar/log secukupnya dengan data uji sendiri; sebutkan apa yang sengaja tidak dilakukan (tidak mengambil data/kredensial nyata).
- Dampak & prasyarat: interaksi korban, peran, dan kondisi yang dibutuhkan, dinilai jujur.
- Perbaikan yang disarankan: mengacu bagian Perbaikan di atas.

## Sumber inspirasi
- Magic Links as Gateways to Account Takeovers — Medium (sl4x0): https://sl4x0.medium.com/magic-links-as-gateways-account-takeovers-e9c911ceb6f9
- The Login Link That Let Anyone In — Raijuna: https://www.raijuna.com/blog/session-fixation-via-url
- Magic Link Security Explained: Risks and Fixes — VibeZero blog: https://vibezero.io/blog/magic-link-security-explained/
