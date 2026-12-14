---
name: hunt-pdf-html-injection-ssrf
description: Hunting generator PDF (invoice, laporan, ekspor) yang merender HTML pengguna dengan engine browser (wkhtmltopdf, Puppeteer/Chromium, WeasyPrint): HTML injection yang naik jadi SSRF internal, file read, atau script execution di konteks server.
---

# PDF Generator HTML Injection → SSRF

> Skill tulisan sendiri dari riset writeup publik. Hanya untuk target resmi in-scope dengan izin program.

## Kapan dipakai
Fitur ekspor PDF dari data yang bisa diisi pengguna (nama, alamat, catatan, logo URL), header/metadata PDF yang menunjukkan engine renderer.

## Prasyarat / scope
Bukti cukup callback kolaborator dari proses render dan/atau penanda unik yang muncul di PDF. Jangan membaca kredensial cloud/metadata, jangan membaca file sistem nyata; untuk membuktikan jangkauan internal, cukup bedakan respons error/timing terhadap alamat internal uji yang disepakati program, atau berhenti di callback eksternal + penjelasan arsitektur.

## Metodologi deteksi
1. Fingerprint engine dari metadata PDF (Producer/Creator), header, dan perilaku render (JS jalan atau tidak).
2. Uji HTML injection bertingkat di field yang masuk PDF: tag format sederhana, lalu link/gambar eksternal ke kolaborator; callback saat generate = renderer mengambil resource.
3. Uji apakah script dieksekusi renderer dengan penanda yang menulis teks unik ke dokumen (bukan mengambil data).
4. Uji skema file dan alamat internal hanya sejauh membuktikan penolakan/izin dengan target aman: kolaborator dan, bila program mengizinkan, satu alamat internal yang tidak sensitif untuk diferensial error. Jangan sentuh metadata endpoint kredensial.
5. Periksa field URL (logo/avatar dari URL) sebagai jalur SSRF terpisah: redirect ke kolaborator, skema non-http ditolak atau tidak.
6. Catat konteks jaringan renderer: apakah ia satu host dengan aplikasi/internal services (dari perilaku/error), untuk dampak.

## Bukti yang cukup (berhenti di bukti)
Callback kolaborator yang terpicu saat PDF dibuat dari inputmu, atau penanda script-render muncul di PDF. Itu membuktikan HTML injection + fetch server-side; eskalasi ke internal cukup dijelaskan, tidak perlu dibuktikan dengan data nyata.

## False positive
Input di-escape sebelum render; renderer memblokir resource eksternal/file; PDF dibuat dari template tetap tanpa HTML pengguna; callback berasal dari browser-mu sendiri saat membuka PDF (bedakan waktu generate vs waktu buka).

## Dampak
SSRF ke layanan internal/metadata cloud, local file read, XSS di konteks renderer, kebocoran dokumen pengguna lain bila renderer membawa sesi.

## Perbaikan
Escape semua data pengguna di template PDF; renderer di sandbox jaringan tanpa akses internal/metadata, blokir skema file dan resource eksternal kecuali allowlist; matikan JavaScript renderer bila tidak perlu; validasi URL logo dengan allowlist dan anti-redirect ke privat.

## Format laporan singkat
- Judul: [kelas bug] pada [fitur/endpoint] memungkinkan [dampak] bagi [peran penyerang].
- Ringkasan: satu-dua kalimat akar masalah dan batas yang dilanggar.
- Langkah reproduksi: akun uji yang dipakai, request/langkah minimal, hasil yang diamati vs yang diharapkan.
- Bukti: tangkapan layar/log secukupnya dengan data uji sendiri; sebutkan apa yang sengaja tidak dilakukan (tidak mengambil data/kredensial nyata).
- Dampak & prasyarat: interaksi korban, peran, dan kondisi yang dibutuhkan, dinilai jujur.
- Perbaikan yang disarankan: mengacu bagian Perbaikan di atas.

## Sumber inspirasi
- SSRF Through PDF Generation — Joshua Martinelle: https://www.jomar.fr/blog/2021/ssrf-through-pdf-generation/
- The PDF Trojan Horse: Leveraging HTML Injection for SSRF and Internal Resource Access — Medium: https://uchihamrx.medium.com/the-pdf-trojan-horse-leveraging-html-injection-for-ssrf-and-internal-resource-access-fbf69efcb33d
