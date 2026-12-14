---
name: hunt-sse-security
description: Hunting bug Server-Sent Events (SSE/EventSource): stream tanpa auth atau lintas tenant, kebocoran event pengguna lain, CORS/credential misconfig pada endpoint stream, injeksi lewat field event, dan resource exhaustion koneksi panjang. Pakai saat target punya endpoint text/event-stream (notifikasi realtime, dashboard live, streaming LLM).
---

# SSE (Server-Sent Events) Security Hunting

> Skill tulisan sendiri (inspirasi: vigilantshield/Claude-HunterKit api-20-sse-security, ditulis ulang karena versi aslinya tipis dan ada klaim CORS yang salah). Hanya target resmi in-scope.

## Kapan dipakai
- Endpoint `Content-Type: text/event-stream`: notifikasi, feed aktivitas, progres job, streaming jawaban LLM, harga live.
- EventSource di frontend dengan `withCredentials`, atau token di query string.

## Prasyarat / scope
- Dua akun uji (A dan B) untuk uji lintas tenant. Jangan berlangganan stream pengguna nyata.
- Catat: auth yang diminta, identifier channel/room di URL, header CORS, apakah token lewat cookie/header/query.

## Metodologi deteksi
1. **Auth dasar.** Buka stream tanpa kredensial; dengan kredensial akun A minta channel milik B (ganti id di path/query). Event B yang sampai ke A = temuan.
2. **Token di URL.** Token sesi di query string bocor ke log proxy/Referer/history. Periksa masa berlaku dan apakah token itu token sesi penuh atau token stream terbatas sekali pakai.
3. **CORS.** `Access-Control-Allow-Origin: *` bersama credentials tidak bisa dibaca browser cross-origin — jangan laporkan itu sebagai temuan. Yang berbahaya: origin direfleksikan sembarang + `Allow-Credentials: true`, sehingga situs penyerang bisa membaca stream korban. Uji dengan Origin asing dan baca responsnya dari konteks cross-origin uji.
4. **Injeksi field event.** Bila data pengguna masuk ke stream pengguna lain (nama, pesan, judul), uji newline/CR untuk memalsukan field `event:`/`data:`/`id:` — event spoofing ke client lain. Bukti: event palsu muncul di client uji B.
5. **Last-Event-ID / replay.** Manipulasi `Last-Event-ID` untuk memutar ulang event lama milik tenant lain atau melewati filter; uji id negatif, id milik B, id sangat besar.
6. **Filter server-side.** Stream "semua event" yang difilter di client (JS membuang event orang lain) = kebocoran penuh di jaringan. Baca raw stream akun A dan cari data B di dalamnya.
7. **Resource exhaustion.** Banyak koneksi panjang tanpa batas per pengguna/IP menghabiskan worker. Buktikan secukupnya (mis. puluhan koneksi uji + latensi naik), jangan DoS beneran; banyak program mengecualikan DoS — cek scope dulu.
8. **Cache.** Stream ter-cache CDN/proxy (`Cache-Control` publik) bisa menyajikan event privat ke pengguna lain; uji header dan perilaku cache dengan dua akun.
9. **Reconnect storm / retry.** Field `retry:` sangat kecil dari server atau error loop membuat client membanjiri server; catat sebagai temuan rendah bila terbukti.

## Bukti yang cukup (berhenti di bukti)
Event milik akun uji B diterima akun A (atau tanpa auth); event spoofing tampil di client uji; raw stream berisi data tenant lain. Simpan potongan stream secukupnya dengan data uji sendiri.

## False positive
- Stream publik yang memang berisi data publik (harga, status umum).
- CORS `*` tanpa credentials pada data publik.
- Token query yang memang token stream singkat, sekali pakai, terikat channel.

## Dampak
Kebocoran data realtime lintas pengguna (pesan, notifikasi, hasil LLM), event spoofing (phishing in-app), session token leakage, DoS koneksi.

## Perbaikan
Auth + otorisasi channel server-side per koneksi; filter event di server, bukan client; token stream singkat terikat pengguna+channel, hindari token sesi di URL; CORS allowlist origin eksplisit bila credentials dipakai; sanitasi newline pada field event; batas koneksi per pengguna; `Cache-Control: no-store` untuk stream privat.

## Format laporan singkat
Judul kelas+endpoint+dampak; dua akun uji yang dipakai; request stream dan potongan event bukti; dampak; perbaikan. Nyatakan tidak berlangganan data pengguna nyata.
