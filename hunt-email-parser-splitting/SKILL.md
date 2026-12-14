---
name: hunt-email-parser-splitting
description: Hunting perbedaan parser email: aplikasi membaca domain untuk kontrol akses (domain perusahaan/IdP terverifikasi), tapi mailer mengantar ke domain lain via quoted local-part, komentar, UUCP/source-route, encoded-word, unicode overflow, atau punycode cacat.
---

# Email Parser Splitting (Domain Confusion)

> Skill tulisan sendiri dari riset writeup publik. Hanya untuk target resmi in-scope dengan izin program.

## Kapan dipakai
Pendaftaran/undangan/SSO yang memberi akses berdasarkan domain email, verifikasi email untuk IdP, atau allowlist domain organisasi. Sinyal: 'email perusahaan saja', auto-join workspace berdasarkan domain.

## Prasyarat / scope
Hanya mailbox/domain yang kamu kontrol sebagai tujuan akhir, dan domain 'korban' berupa domain uji yang juga kamu kontrol atau domain yang program izinkan untuk pengujian. Jangan memverifikasi email di domain organisasi nyata yang bukan milikmu; bukti cukup email verifikasi tiba di mailbox-mu padahal aplikasi mencatat domain lain.

## Metodologi deteksi
1. Petakan keputusan berbasis domain: auto-join, peran karyawan, bypass undangan, verifikasi IdP.
2. Baseline karakter yang diterima validator: tanda kutip, backslash, kurung komentar, %, !, =, ?, underscore, unicode, punycode xn--.
3. Uji keluarga quoted-string/komentar: bentuk alamat yang validator baca sebagai domain target-uji, amati ke mana email verifikasi benar-benar terkirim (mailbox-mu atau bounce).
4. Uji encoded-word dan unicode overflow secara bertahap dengan penanda unik di local-part agar kamu bisa mengenali pesan yang tiba; satu keluarga per percobaan, catat parser mana yang mengubahnya.
5. Uji punycode cacat dan normalisasi IDNA bila domain internasional diterima.
6. Konfirmasi dampak: akun uji mendapat akses/tercatat terverifikasi sebagai domain yang tidak kamu miliki (domain uji kedua), tanpa menyentuh data organisasi mana pun.

## Bukti yang cukup (berhenti di bukti)
Email verifikasi tiba di mailbox yang kamu kontrol sementara aplikasi memperlakukan alamat sebagai domain lain (uji), dan/atau akun memperoleh status domain-terverifikasi. Berhenti sebelum mengakses sumber daya organisasi nyata.

## False positive
Validator menolak karakter eksotis; mailer dan aplikasi sepakat soal domain; verifikasi tiba di domain yang sama dengan yang dicatat; akses tetap butuh undangan admin.

## Dampak
Bypass kontrol akses berbasis domain: masuk workspace/internal tools, menyamar sebagai karyawan, rantai ke SSO/Zero Trust.

## Perbaikan
Validasi email dengan subset ketat (tolak quoted local-part, komentar, encoded-word, karakter kontrol/unicode aneh), parse sekali dan pakai hasil parse yang sama untuk keputusan dan pengiriman, verifikasi kepemilikan domain via DNS untuk auto-join, jangan percaya domain email saja untuk akses sensitif.

## Format laporan singkat
- Judul: [kelas bug] pada [fitur/endpoint] memungkinkan [dampak] bagi [peran penyerang].
- Ringkasan: satu-dua kalimat akar masalah dan batas yang dilanggar.
- Langkah reproduksi: akun uji yang dipakai, request/langkah minimal, hasil yang diamati vs yang diharapkan.
- Bukti: tangkapan layar/log secukupnya dengan data uji sendiri; sebutkan apa yang sengaja tidak dilakukan (tidak mengambil data/kredensial nyata).
- Dampak & prasyarat: interaksi korban, peran, dan kondisi yang dibutuhkan, dinilai jujur.
- Perbaikan yang disarankan: mengacu bagian Perbaikan di atas.

## Sumber inspirasi
- Splitting the email atom: exploiting parsers to bypass access controls — PortSwigger Research: https://portswigger.net/research/splitting-the-email-atom?ref=aituglo.com
