---
name: hunt-zip-slip-archive
description: Hunting path traversal saat ekstraksi arsip (ZIP/TAR impor, plugin, tema, backup restore, komponen): entry ../, path absolut, symlink/hardlink yang menunjuk keluar, dan varian Windows drive/backslash.
---

# Zip Slip & Archive Extraction Traversal

> Skill tulisan sendiri dari riset writeup publik. Hanya untuk target resmi in-scope dengan izin program.

## Kapan dipakai
Fitur unggah/impor arsip yang diekstrak server atau aplikasi desktop: impor proyek, restore backup, install plugin/tema/komponen, upload bundle.

## Prasyarat / scope
Bukti cukup file penanda unik tertulis di lokasi uji yang disepakati/di luar folder ekstraksi tapi tidak menimpa apa pun yang penting (mis. folder temp milikmu atau lokasi yang program tentukan). Jangan menimpa file aplikasi/konfigurasi/kredensial; jangan tanam webshell. Hapus file penanda setelah bukti bila bisa.

## Metodologi deteksi
1. Petakan alur: format arsip diterima, di mana diekstrak, apakah isi kemudian disajikan/diimpor/dieksekusi, batas ukuran/jumlah entry.
2. Baseline arsip sah dengan file penanda; temukan URL/path hasil ekstraksi.
3. Uji entry traversal bertingkat (../ satu level ke folder saudara uji) dengan nama file unik; periksa keberadaannya lewat jalur yang sah (listing/unduh) — bukan dengan menebak file orang lain.
4. Uji varian: path absolut, backslash Windows, drive letter, entry duplikat (file lalu symlink dengan nama sama), symlink/hardlink menunjuk keluar lalu file di bawahnya.
5. Uji batas: entry sangat banyak/besar hanya bila program mengizinkan uji DoS — umumnya lewati.
6. Nilai dampak dari konteks: file tertulis bisa diakses web? menimpa template/konfig? dieksekusi sebagai plugin? Jelaskan rantai tanpa melakukannya.

## Bukti yang cukup (berhenti di bukti)
File penanda unik terbukti berada di luar direktori ekstraksi yang dimaksud (atau symlink keluar diikuti). Berhenti; tidak perlu overwrite file penting atau RCE.

## False positive
Extractor menormalisasi dan menolak entry keluar; symlink dibuang; file tertulis di sandbox tanpa akses web/eksekusi dan tidak bisa menimpa apa pun — dampak rendah, laporkan jujur.

## Dampak
Arbitrary file write yang dapat naik ke RCE (overwrite template/konfig/plugin), kerusakan data, persistensi.

## Perbaikan
Validasi setiap entry: path hasil resolve harus di dalam direktori tujuan (canonical path), tolak absolut/traversal/symlink/hardlink keluar, ekstrak sebagai pengguna minim hak di direktori terisolasi, batasi jumlah/ukuran, jangan ekstrak langsung ke webroot.

## Format laporan singkat
- Judul: [kelas bug] pada [fitur/endpoint] memungkinkan [dampak] bagi [peran penyerang].
- Ringkasan: satu-dua kalimat akar masalah dan batas yang dilanggar.
- Langkah reproduksi: akun uji yang dipakai, request/langkah minimal, hasil yang diamati vs yang diharapkan.
- Bukti: tangkapan layar/log secukupnya dengan data uji sendiri; sebutkan apa yang sengaja tidak dilakukan (tidak mengambil data/kredensial nyata).
- Dampak & prasyarat: interaksi korban, peran, dan kondisi yang dibutuhkan, dinilai jujur.
- Perbaikan yang disarankan: mengacu bagian Perbaikan di atas.

## Sumber inspirasi
- Zip Slip meets Artifactory: A Bug Bounty Story — Karma(In)Security: https://karmainsecurity.com/zip-slip-meets-artifactory-a-bug-bounty-story
- The Silent Threat: How a Simple Zip File Triggered Google Web Designer's Weakness — Medium: https://shabertseng.medium.com/the-silent-threat-how-a-simple-zip-file-triggered-google-web-designers-weakness-%EF%B8%8F-e1b18db76533
