---
name: hunt-http2-desync-downgrade
description: Deteksi aman desync akibat downgrade HTTP/2 ke HTTP/1.1 di front-end/CDN: H2.CL, H2.TE, dan CL.0. Pakai saat target menerima HTTP/2 di edge tapi backend kemungkinan HTTP/1.1. Berbeda dari hunt-http-smuggling klasik CL.TE/TE.CL.
---

# HTTP/2 Downgrade Desync (H2.CL / H2.TE / CL.0)

> Skill tulisan sendiri dari riset writeup publik. Hanya untuk target resmi in-scope dengan izin program.

## Kapan dipakai
Edge HTTP/2 (ALPN h2) di depan backend HTTP/1.1, koneksi backend dipakai ulang (keep-alive/pooling). Sinyal: CDN/proxy populer, header Via, perilaku beda h1 vs h2 untuk request sama.

## Prasyarat / scope
Hanya target in-scope yang eksplisit mengizinkan pengujian smuggling/desync; banyak program melarangnya — cek policy dulu. Gunakan akun dan path milik sendiri, request seminimal mungkin, dan berhenti pada bukti diferensial. Jangan meracuni antrean respons pengguna lain (response queue poisoning) dan jangan membaca respons orang lain; bila respons tak terduga milik pihak lain muncul, berhenti, jangan simpan isinya, laporkan.

## Metodologi deteksi
1. Fingerprint: bandingkan respons request identik via HTTP/1.1 dan HTTP/2 (status, header yang diteruskan, error parsing).
2. Uji penolakan header terlarang di h2: kirim pseudo-header/header dengan karakter kontrol ter-encode secara aman ke endpoint uji milik sendiri; front-end yang meneruskan mentah ke h1 adalah prasyarat H2.TE — catat ditolak/diteruskan, jangan lanjut ke smuggling penuh tanpa izin eksplisit.
3. Uji H2.CL secara diferensial: request h2 dengan Content-Length yang tidak cocok dengan panjang frame ke endpoint echo/uji sendiri; amati apakah backend menunggu body tambahan (timeout terukur) atau memproses segera. Timeout yang dapat direproduksi = sinyal, bukan bukti final.
4. Uji CL.0: metode/path yang backend abaikan body-nya (mis. GET dengan body, atau path statis) — bandingkan perilaku koneksi berikutnya hanya dengan request kedua milikmu sendiri pada koneksi yang sama.
5. Kontrol negatif: ulangi tiap probe dalam bentuk valid; pastikan perbedaan bukan rate-limit, WAF, atau jitter jaringan (minimal 3x, catat timing).
6. Bila sinyal kuat dan policy mengizinkan, eskalasi ke triager/program sebelum eksploitasi; tawarkan bukti diferensial + arsitektur dugaan.

## Bukti yang cukup (berhenti di bukti)
Bukti diferensial yang dapat direproduksi pada request milik sendiri: front-end dan backend menafsirkan panjang/isi pesan berbeda (timeout, error, atau request kedua milikmu diproses sebagai sisa). Itu cukup untuk laporan; eksploitasi antrean korban tidak diperlukan dan dilarang di sini.

## False positive
WAF menolak header aneh di edge (justru aman); timeout karena backend lambat; HTTP/2 end-to-end tanpa downgrade; koneksi backend tidak dipakai ulang sehingga dampak praktis kecil — tetap laporkan sebagai temuan arsitektur bila terbukti.

## Dampak
Request smuggling: bypass kontrol akses, cache poisoning, pengambilalihan sesi pengguna berikutnya pada koneksi bersama.

## Perbaikan
HTTP/2 end-to-end bila bisa; front-end wajib menolak CL yang tidak cocok dengan frame, header berisi CRLF/kontrol, dan TE di h2; normalisasi ulang header saat downgrade; jangan pakai ulang koneksi backend antar-tenant/pengguna; patch CDN/proxy.

## Format laporan singkat
- Judul: [kelas bug] pada [fitur/endpoint] memungkinkan [dampak] bagi [peran penyerang].
- Ringkasan: satu-dua kalimat akar masalah dan batas yang dilanggar.
- Langkah reproduksi: akun uji yang dipakai, request/langkah minimal, hasil yang diamati vs yang diharapkan.
- Bukti: tangkapan layar/log secukupnya dengan data uji sendiri; sebutkan apa yang sengaja tidak dilakukan (tidak mengambil data/kredensial nyata).
- Dampak & prasyarat: interaksi korban, peran, dan kondisi yang dibutuhkan, dinilai jujur.
- Perbaikan yang disarankan: mengacu bagian Perbaikan di atas.

## Sumber inspirasi
- HTTP/2: The Sequel is Always Worse — PortSwigger Research (PDF): https://portswigger.net/kb/papers/rfekn2Uv/HTTP2whitepaper.pdf
- Browser-Powered Desync Attacks — James Kettle, Black Hat USA 2022 (PDF): https://i.blackhat.com/USA-22/Wednesday/us-22-Kettle-Browser-Powered-Desync-Attacks-wp.pdf
- HTTP/2 Request Smuggling: Why H2.CL, H2.TE, and Browser Desync Still Pay — JSMon blog: https://blogs.jsmon.sh/http-2-request-smuggling-why-h2-cl-h2-te-and-browser-desync-still-pay/
