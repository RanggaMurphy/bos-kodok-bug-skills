---
name: hunt-prototype-pollution-gadgets
description: Hunting CSPP secara lengkap: temukan source (query/hash/JSON yang di-merge ke objek), konfirmasi polusi prototype, lalu cari gadget di kode aplikasi/library/browser API yang mengubah polusi jadi DOM XSS atau kontrol request. Polusi tanpa gadget bukan temuan utuh.
---

# Client-Side Prototype Pollution: Source → Gadget

> Skill tulisan sendiri dari riset writeup publik. Hanya untuk target resmi in-scope dengan izin program.

## Kapan dipakai
Aplikasi JS yang mem-parse query string ke objek config, merge/deep-extend opsi, atau library deparam; banyak script pihak ketiga (analytics/tag manager) memperbesar peluang gadget.

## Prasyarat / scope
Bukti akhir cukup alert(1)/alert(document.domain) di browser uji atau request ke kolaborator dengan penanda; jangan sentuh sesi/data pengguna lain. Uji di halaman publik atau akun uji.

## Metodologi deteksi
1. Cari source: parameter __proto__/constructor.prototype dalam bentuk dot dan bracket, JSON body yang di-merge, hash routing; konfirmasi di console bahwa objek baru mewarisi penanda unikmu.
2. Uji bypass sanitizer: nesting kunci terblokir di dalam dirinya, encoding, varian constructor/prototype; baca kode sanitizer di Sources untuk memahami filter satu-pass.
3. Inventaris gadget: cari properti config yang dibaca tapi tidak pernah di-set aplikasi lalu mengalir ke sink (script.src, innerHTML, eval/setTimeout string, fetch options, transport_url dan sejenisnya).
4. Periksa gadget library pihak ketiga yang dimuat halaman (analytics/tag manager) dan browser API (fetch body/headers, defineProperty value/configurable, localStorage getter).
5. Rangkai source+gadget dengan nilai penanda tak berbahaya dulu (URL kolaborator), baru alert(1) sebagai bukti eksekusi.
6. Catat prasyarat interaksi: link yang dibuka korban saja, atau perlu langkah lain.

## Bukti yang cukup (berhenti di bukti)
URL yang membuka halaman target dan memicu alert(1) (atau callback kolaborator) lewat gadget yang teridentifikasi, dengan penjelasan source dan gadget. Polusi saja (penanda di console) laporkan sebagai temuan rendah/informasi, bukan XSS.

## False positive
Polusi hanya di objek lokal bukan Object.prototype; gadget tidak terjangkau di halaman itu; CSP memblokir sink script dan tidak ada sink lain; sanitizer menolak semua varian termasuk nesting.

## Dampak
DOM XSS di origin target, kontrol body/header request fetch, bypass sandbox properti read-only.

## Perbaikan
Tolak kunci __proto__/constructor/prototype secara rekursif saat parse/merge; pakai Object.create(null)/Map untuk config; freeze prototype di titik masuk bila memungkinkan; audit gadget library; CSP ketat sebagai lapisan kedua.

## Format laporan singkat
- Judul: [kelas bug] pada [fitur/endpoint] memungkinkan [dampak] bagi [peran penyerang].
- Ringkasan: satu-dua kalimat akar masalah dan batas yang dilanggar.
- Langkah reproduksi: akun uji yang dipakai, request/langkah minimal, hasil yang diamati vs yang diharapkan.
- Bukti: tangkapan layar/log secukupnya dengan data uji sendiri; sebutkan apa yang sengaja tidak dilakukan (tidak mengambil data/kredensial nyata).
- Dampak & prasyarat: interaksi korban, peran, dan kondisi yang dibutuhkan, dinilai jujur.
- Perbaikan yang disarankan: mengacu bagian Perbaikan di atas.

## Sumber inspirasi
- Widespread prototype pollution gadgets — PortSwigger Research: https://portswigger.net/research/widespread-prototype-pollution-gadgets
- Prototype Pollution in Practice — Medium: https://medium.com/@marduk.i.am/prototype-pollution-in-practice-437958d27751
