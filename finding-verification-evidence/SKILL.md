---
name: finding-verification-evidence
description: Verifikasi temuan sebelum dilaporkan: evidence manifest, rubrik confidence, disiplin refutasi (coba bantah temuan sendiri), marker discipline, dan gerbang bukti minimum per kelas. Pakai setelah kandidat bug ditemukan, sebelum menulis laporan; pelengkap triage-validation dan ywh-gotchas.
---

# Finding Verification & Evidence

> Skill tulisan sendiri (inspirasi: murrtada bb-verify + operator notes security-arsenal, ditulis ulang ringkas). Hanya target resmi in-scope.

## Kapan dipakai
- Kandidat bug sudah terlihat; sebelum investasi menulis laporan.
- Temuan blind/oracle (timing, boolean, OOB) yang rawan false positive.
- Menyerahkan temuan ke manusia/agen lain agar bisa direproduksi dari nol.

## Evidence manifest
Untuk tiap temuan, kumpulkan sebelum menulis:
- Akun/peran uji yang dipakai dan prasyarat persisnya.
- Request/langkah minimal yang mereproduksi, bisa diulang dari sesi bersih.
- Respons/bukti mentah secukupnya (status, potongan body, screenshot) dengan data uji sendiri.
- Hasil yang diharapkan vs diamati, dan batas yang dilanggar.
- Apa yang sengaja TIDAK dilakukan (tidak mengambil data/kredensial nyata, tidak menyerang pengguna lain).
- Versi/build target dan waktu pengujian.

## Rubrik confidence
- **0.9** — Reproduksi deterministik dari sesi bersih, dampak langsung terbukti pada akun uji.
- **0.7** — Reproduksi konsisten tapi dampak sebagian inferensi (mis. jangkauan terbukti, isi tidak diambil).
- **0.5** — Sinyal oracle/statistik berulang tapi belum ada bukti langsung; perlu penguat.
- **0.3** — Anomali sekali lihat; jangan laporkan, uji ulang atau buang.
Di bawah 0.7 jangan submit kecuali program menerima temuan teoretis secara eksplisit.

## Disiplin refutasi
Sebelum percaya, coba bantah:
1. Apakah perilaku ini memang fitur/dokumentasi (publik by design, peran memang berhak)?
2. Apakah bukti berasal dari cache, sesi lama, atau akun yang salah?
3. Untuk oracle: ulangi dengan kontrol negatif (input jinak) dan acak urutan; hitung signifikansi, jangan percaya satu selisih timing.
4. Untuk OOB: pastikan callback berasal dari target, bukan dari alat kita sendiri; pakai marker unik per percobaan.
5. Apakah dampaknya berhenti di akun sendiri (self-XSS, self-IDOR) tanpa jalur ke korban?

## Marker discipline
- Marker unik per temuan/per percobaan (string acak) agar bukti tidak tertukar antar uji.
- Payload proof minimal: canary/alert/collaborator ping; bukan payload pengambil data.
- Segarkan payload dari writeup lama: filter dan framework berubah; payload basi yang gagal bukan bukti aman.

## Gerbang bukti minimum (contoh)
- SQLi: ekstraksi satu nilai uji yang kita kenal, atau oracle boolean/time yang signifikan statistik — bukan error message saja.
- SSRF: callback kolaborator dari server target atau respons internal yang teridentifikasi — bukan sekadar URL diterima.
- IDOR/BOLA: data akun uji B terbaca/berubah oleh akun uji A — bukan ID bisa ditebak saja.
- XSS: eksekusi script di origin target pada akun uji — bukan refleksi tanpa eksekusi.
- Race: keadaan akhir yang melanggar invariant pada sumber daya uji (saldo/stok/kupon), diulang lebih dari sekali.
- Auth bypass: sesi/akses yang seharusnya tidak ada, pada akun uji.

## Keluaran
Verdict: LAPORKAN (confidence + manifest lengkap) / UJI LAGI (kekurangan bukti spesifik) / BUANG (alasan refutasi). Serahkan manifest bersama laporan agar triager bisa mereproduksi tanpa bertanya.
