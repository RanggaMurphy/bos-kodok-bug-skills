---
name: hunt-account-pre-hijacking
description: Hunting account pre-hijacking: akun dibuat penyerang dengan email korban sebelum korban mendaftar, lalu akses penyerang bertahan setelah korban memulihkan/menggabungkan akun. Lima varian: classic-federated merge, unexpired session, trojan identifier, unexpired email change, non-verifying IdP.
---

# Account Pre-Hijacking (Pre-Account Takeover)

> Skill tulisan sendiri dari riset writeup publik. Hanya untuk target resmi in-scope dengan izin program.

## Kapan dipakai
Layanan dengan pendaftaran klasik (email+password) DAN federated SSO, atau verifikasi email asinkron (akun bisa dipakai sebelum email terverifikasi), atau linking identifier tambahan.

## Prasyarat / scope
Seluruh pengujian dengan dua mailbox dan dua identitas IdP milikmu sendiri: mailbox 'korban simulasi' yang kamu kontrol penuh dan identitas 'penyerang'. Jangan membuat akun memakai email orang nyata. Catat urutan waktu tiap langkah.

## Metodologi deteksi
1. Baseline: buat akun normal, catat kapan verifikasi email diwajibkan dan fitur apa yang terbuka sebelum verifikasi.
2. Classic-federated merge: buat akun klasik dengan email korban-simulasi tanpa verifikasi, lalu masuk via IdP dengan email sama; periksa apakah akun tergabung diam-diam dan password klasik penyerang masih berlaku.
3. Unexpired session: sesi penyerang tetap login; korban-simulasi reset password; uji sesi lama masih bisa mengakses/mengubah pengaturan.
4. Trojan identifier: sebelum verifikasi, kaitkan email/telepon/IdP kedua milik penyerang; setelah reset oleh korban-simulasi, uji identifier itu masih bisa login/reset.
5. Unexpired email change: mulai ganti email ke mailbox penyerang tapi jangan konfirmasi; korban-simulasi reset password; lalu selesaikan konfirmasi lama dan lihat apakah email berpindah.
6. Non-verifying IdP: bila ada IdP/custom SSO yang tidak memverifikasi email, buat akun federated dengan email korban-simulasi, lalu korban-simulasi daftar klasik; periksa penggabungan.
7. Periksa notifikasi: apakah korban-simulasi diberi tahu soal sesi/identifier/ganti email yang tertunda saat reset/merge.

## Bukti yang cukup (berhenti di bukti)
Dengan identitas uji sendiri: setelah korban-simulasi memulihkan akun (reset/merge), jalur penyerang (password lama, sesi lama, identifier trojan, atau konfirmasi email lama) masih memberi akses. Screenshot/urutan request secukupnya; berhenti di akses akun uji.

## False positive
Penggabungan yang meminta password/reset dan menginvalidasi kredensial lama; sesi lama mati saat reset; identifier belum terverifikasi dibuang; email change tertunda dibatalkan saat reset — semua itu perilaku aman, bukan temuan.

## Dampak
Account takeover penuh yang tampak seperti akun sah korban, termasuk data pembayaran/pribadi yang ditambahkan korban setelahnya.

## Perbaikan
Verifikasi kepemilikan identifier sebelum akun bisa dipakai; reset password menginvalidasi semua sesi/token, membatalkan email-change tertunda, dan meninjau identifier terkait; merge hanya bila pengguna membuktikan kontrol kedua akun; pruning akun tak terverifikasi.

## Format laporan singkat
- Judul: [kelas bug] pada [fitur/endpoint] memungkinkan [dampak] bagi [peran penyerang].
- Ringkasan: satu-dua kalimat akar masalah dan batas yang dilanggar.
- Langkah reproduksi: akun uji yang dipakai, request/langkah minimal, hasil yang diamati vs yang diharapkan.
- Bukti: tangkapan layar/log secukupnya dengan data uji sendiri; sebutkan apa yang sengaja tidak dilakukan (tidak mengambil data/kredensial nyata).
- Dampak & prasyarat: interaksi korban, peran, dan kondisi yang dibutuhkan, dinilai jujur.
- Perbaikan yang disarankan: mengacu bagian Perbaikan di atas.

## Sumber inspirasi
- Pre-hijacking Attacks on Web User Accounts — Microsoft MSRC blog: https://www.microsoft.com/en-us/msrc/blog/2022/05/pre-hijacking-attacks
- Pre-hijacked accounts (USENIX Security 2022 slides) — Sudhodanan & Paverd: https://www.usenix.org/system/files/sec22_slides-sudhodanan.pdf
- Hackers can hack your online accounts before you even register them — BleepingComputer: https://www.bleepingcomputer.com/news/security/hackers-can-hack-your-online-accounts-before-you-even-register-them/
