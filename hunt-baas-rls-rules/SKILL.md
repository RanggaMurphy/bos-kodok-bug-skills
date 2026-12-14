---
name: hunt-baas-rls-rules
description: Hunting misconfig backend-as-a-service: Supabase Row Level Security mati/terlalu longgar dan Firebase Security Rules yang hanya memeriksa login. Browser bicara langsung ke database dengan kunci publik; policy adalah satu-satunya kunci.
---

# BaaS Misconfig: Supabase RLS & Firebase Rules

> Skill tulisan sendiri dari riset writeup publik. Hanya untuk target resmi in-scope dengan izin program.

## Kapan dipakai
Frontend memuat kunci publik Supabase (anon/publishable) atau config Firebase, dan aplikasi query database langsung dari browser (supabase.from, Firestore SDK). Sering pada aplikasi hasil AI builder.

## Prasyarat / scope
Kunci publik memang publik — menemukannya bukan temuan. Gunakan akun uji sendiri; bukti cukup hitungan baris (count) dan/atau satu baris milikmu sendiri yang seharusnya tidak terbaca peranmu. Jangan mengunduh/menyalin data pengguna nyata; bila respons berisi data orang lain, berhenti, jangan simpan, laporkan jumlahnya saja.

## Metodologi deteksi
1. Identifikasi backend dari bundle JS/network: URL proyek, kunci publik, nama tabel/koleksi yang dipakai UI.
2. Sebagai anonim (tanpa login), minta count baris tabel yang dipakai UI; count >0 untuk tabel berisi data pengguna = sinyal RLS mati/longgar.
3. Buat akun uji A dan B. Sebagai A, coba baca baris milik B berdasarkan id yang kamu ketahui dari akun B sendiri; terbaca = policy tidak membatasi pemilik.
4. Uji tulis terbatas pada baris milikmu: update kolom sensitif di barismu sendiri (mis. role/plan) — berhasil berubah = privilege escalation; kembalikan nilainya.
5. Firebase: periksa apakah pendaftaran akun terbuka padahal UI tidak menawarkan sign-up, lalu apakah akun baru bisa membaca koleksi yang seharusnya internal (count/dokumen uji sendiri).
6. Periksa storage bucket/rules dengan file uji milikmu; jangan enumerasi file orang lain.
7. Bedakan kunci service_role/secret yang bocor di frontend: itu temuan kritis tersendiri — laporkan keberadaannya tanpa memakai/mencetak nilainya.

## Bukti yang cukup (berhenti di bukti)
Count baris tabel pengguna sebagai anonim, atau baris akun uji B terbaca/berubah oleh A, atau role baris sendiri naik. Berhenti di situ; tidak perlu dump.

## False positive
Tabel publik yang memang dimaksudkan publik (katalog, konten); count hanya baris seed/demo; policy membatasi ke pemilik dan uji lintas akun gagal; kunci publik tanpa akses data.

## Dampak
Kebocoran massal data pengguna, modifikasi data, privilege escalation ke admin, pengambilalihan akun bila tabel token ikut terbuka.

## Perbaikan
Aktifkan RLS di semua tabel + policy per-pemilik (auth.uid() = owner_id), hindari using(true); Firebase rules per-uid dan validasi field; jangan pernah taruh service_role di frontend; audit tabel baru hasil migrasi/AI builder; batasi kolom yang bisa di-update pengguna (role/plan hanya server).

## Format laporan singkat
- Judul: [kelas bug] pada [fitur/endpoint] memungkinkan [dampak] bagi [peran penyerang].
- Ringkasan: satu-dua kalimat akar masalah dan batas yang dilanggar.
- Langkah reproduksi: akun uji yang dipakai, request/langkah minimal, hasil yang diamati vs yang diharapkan.
- Bukti: tangkapan layar/log secukupnya dengan data uji sendiri; sebutkan apa yang sengaja tidak dilakukan (tidak mengambil data/kredensial nyata).
- Dampak & prasyarat: interaksi korban, peran, dan kondisi yang dibutuhkan, dinilai jujur.
- Perbaikan yang disarankan: mengacu bagian Perbaikan di atas.

## Sumber inspirasi
- Breaking Vibe-Coded Backends: Supabase And Firebase Rules — Medium (mirror): https://freedium-mirror.cfd/https://medium.com/p/bc79bae2b286
- Anatomy of a leak: the app that served its whole user table to a logged-out request — ArgosX: https://getargosx.com/blog/anatomy-of-a-leak-row-level-security
