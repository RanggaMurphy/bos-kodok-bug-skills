---
name: hunt-csp-bypass-analysis
description: Analisis Content Security Policy untuk bug bounty: menilai apakah CSP benar-benar memblokir XSS yang ditemukan, kelas bypass (unsafe-inline, wildcard, JSONP/host tepercaya, base-uri, object-src, nonce bocor/dapat ditebak, strict-dynamic tanpa nonce, report-only), dan kapan CSP lemah layak dilaporkan vs sekadar hardening. Pakai bersama hunt-xss dan hunt-dangling-markup-csp.
---

# CSP Bypass Analysis

> Skill tulisan sendiri (inspirasi: vigilantshield/Claude-HunterKit web-17-csp-analysis, ditulis ulang karena versi aslinya mengandung beberapa kesalahan teknis). Hanya target resmi in-scope.

## Kapan dipakai
- XSS/injeksi markup ditemukan tapi CSP menghalangi eksekusi; perlu menilai jalan keluar yang sah.
- Menilai temuan "CSP lemah" agar tidak jadi laporan hardening yang ditolak.
- Review header keamanan pada permukaan terautentikasi.

## Prinsip penilaian
CSP adalah mitigasi berlapis, bukan perbaikan XSS. Laporan kuat = XSS terbukti eksekusi **meski** CSP, atau CSP yang bisa dibypass dengan teknik konkret pada origin itu. "Tidak ada CSP" sendirian biasanya informasional kecuali program menyatakan sebaliknya.

## Metodologi deteksi
1. **Ambil policy efektif.** Header `Content-Security-Policy` dan meta tag; catat `script-src`, `default-src`, `object-src`, `base-uri`, `frame-ancestors`, `form-action`, mode report-only vs enforce. Meta tag tidak bisa mengatur frame-ancestors/report-uri — catat celahnya.
2. **unsafe-inline / unsafe-eval.** `script-src 'unsafe-inline'` tanpa nonce/hash = inline XSS jalan. Perhatian: bila ada nonce/hash yang valid, browser modern **mengabaikan** `unsafe-inline` untuk script — jangan salah lapor.
3. **Wildcard & skema luas.** `script-src *`, `https:`, `data:`, `blob:` membuka sumber script penyerang. Uji dengan script uji dari origin milikmu.
4. **Host tepercaya yang bisa disalahgunakan.** Domain CDN/hosting bersama, JSONP endpoint di allowlist (callback membungkus payload jadi script), AngularJS lama di allowlist (template injection), upload pengguna di domain yang diizinkan. Buktikan script uji tereksekusi, bukan sekadar teori.
5. **Nonce lemah.** Nonce statis antar-respons, dapat ditebak, bocor di DOM/cache, atau sama untuk semua pengguna. Bandingkan nonce dari beberapa respons dan dua akun uji.
6. **strict-dynamic tanpa fondasi.** `strict-dynamic` tanpa nonce/hash yang benar, atau script tepercaya yang memuat script dari input pengguna (gadget loader).
7. **base-uri hilang.** Tanpa `base-uri 'self'/'none'`, injeksi `<base href>` membajak URL relatif script berikutnya. Perlu injeksi markup + script relatif yang dimuat setelahnya; buktikan di halaman uji.
8. **object-src hilang.** Plugin/object/embed sebagai vektor lama; nilai relevansinya jujur (browser modern membatasi).
9. **form-action / frame-ancestors hilang.** Form hijacking dan clickjacking — laporkan lewat kelasnya masing-masing (lihat hunt-dangling-markup-csp, hunt-clickjacking), CSP sebagai pendukung.
10. **Report-only & bypass pelaporan.** Policy hanya report-only = tidak memblokir apa pun; XSS tetap temuan penuh. `report-uri` ke endpoint yang bisa dibanjiri = catatan rendah.
11. **Policy tidak konsisten.** CSP kuat di halaman utama tapi hilang di subdomain/path lama/API HTML error page tempat XSS berada. Uji permukaan tempat injeksi benar-benar hidup.
12. **Trusted Types.** Bila `require-trusted-types-for 'script'` aktif, DOM XSS sink umum terblokir; cari sink yang dikecualikan/policy default yang longgar.

## Bukti yang cukup (berhenti di bukti)
Script uji tereksekusi di origin target meski CSP (alert canary di akun uji), atau rantai konkret: injeksi markup + base-uri hilang + script relatif terbajak. Screenshot policy + eksekusi.

## False positive
- `unsafe-inline` yang terabaikan karena nonce valid.
- Wildcard pada `img-src`/`style-src` saja (dampak jauh lebih rendah; nilai jujur).
- Report-only yang disengaja untuk pemantauan dan XSS-nya sendiri tidak ada.
- Host allowlist yang tidak punya JSONP/upload/gadget yang bisa dibuktikan.

## Dampak
Mengubah XSS yang "terblokir CSP" menjadi XSS penuh (session hijack, aksi atas nama korban), atau clickjacking/form hijacking bila direktif terkait hilang.

## Perbaikan
`default-src 'self'`; `script-src` nonce/hash + `strict-dynamic`; `object-src 'none'`; `base-uri 'self'`; `frame-ancestors` eksplisit; hapus wildcard/skema luas dan host bersama dari script-src; perbaiki XSS akarnya, CSP hanya lapisan kedua.

## Format laporan singkat
Policy persisnya; teknik bypass yang dibuktikan; bukti eksekusi canary; kenapa ini bukan sekadar hardening; perbaikan. Pisahkan temuan XSS akar dari kelemahan CSP-nya.
