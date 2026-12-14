---
name: hunt-react-rsc-deserialization
description: Fingerprint dan triase aman kerentanan deserialisasi React Server Components / Flight protocol (kelas React2Shell CVE-2025-55182): kenali permukaan RSC, tentukan versi rentan, dan laporkan tanpa menjalankan payload RCE ke target produksi.
---

# React Server Components Deserialization (React2Shell-class)

> Skill tulisan sendiri dari riset writeup publik. Hanya untuk target resmi in-scope dengan izin program.

## Kapan dipakai
Aplikasi Next.js App Router / React 19 dengan Server Components atau Server Functions; header/route RSC, payload Flight (text/x-component), atau bundle yang menunjukkan react-server-dom-*.

## Prasyarat / scope
Ini kelas RCE unauthenticated — jangan kirim payload eksploitasi ke target nyata, jangan jalankan perintah, jangan ambil data. Bukti berupa fingerprint versi + permukaan yang terjangkau + rujukan advisory vendor. Pengujian aktif hanya di lab milik sendiri atau bila program eksplisit memintanya dengan canary yang disepakati.

## Metodologi deteksi
1. Fingerprint framework: header, aset _next, format respons RSC (Content-Type text/x-component), parameter _rsc, keberadaan Server Action (header Next-Action pada request sah aplikasi sendiri).
2. Tentukan versi dari aset publik/build manifest/sumber terbuka milik target; cocokkan dengan rentang rentan dan versi patch pada advisory vendor (perhatikan patch awal yang tidak lengkap — gunakan versi patch final).
3. Periksa apakah endpoint Server Function terjangkau tanpa autentikasi (request GET biasa ke halaman RSC, bukan payload serangan).
4. Di lab lokal milik sendiri, reproduksi dengan versi sama untuk memahami perilaku; jangan porting payload ke produksi.
5. Susun laporan: versi terdeteksi, bukti permukaan RSC publik, advisory, dan rekomendasi upgrade; tawarkan verifikasi ulang setelah patch.

## Bukti yang cukup (berhenti di bukti)
Versi paket rentan yang terkonfirmasi dari artefak publik + permukaan RSC yang terjangkau dari internet. Itu cukup untuk triase kritis; RCE tidak perlu dan tidak boleh didemonstrasikan di produksi.

## False positive
Versi sudah ter-patch final; RSC tidak aktif (Pages Router murni); fingerprint versi dari CDN cache lama yang tidak mencerminkan origin — verifikasi dengan aset terbaru.

## Dampak
Remote code execution unauthenticated sebagai proses server.

## Perbaikan
Upgrade react-server-dom-* / Next.js ke versi patch final vendor; tidak ada workaround konfigurasi yang setara; rotasi secret bila ada indikasi eksploitasi; WAF hanya lapisan tambahan.

## Format laporan singkat
- Judul: [kelas bug] pada [fitur/endpoint] memungkinkan [dampak] bagi [peran penyerang].
- Ringkasan: satu-dua kalimat akar masalah dan batas yang dilanggar.
- Langkah reproduksi: akun uji yang dipakai, request/langkah minimal, hasil yang diamati vs yang diharapkan.
- Bukti: tangkapan layar/log secukupnya dengan data uji sendiri; sebutkan apa yang sengaja tidak dilakukan (tidak mengambil data/kredensial nyata).
- Dampak & prasyarat: interaksi korban, peran, dan kondisi yang dibutuhkan, dinilai jujur.
- Perbaikan yang disarankan: mengacu bagian Perbaikan di atas.

## Sumber inspirasi
- React2Shell (CVE-2025-55182) Critical Unauthenticated RCE — SonicWall Capture Labs: https://www.sonicwall.com/blog/react2shell-cve-2025-55182-critical-unauthenticated-rce
- React2Shell Root Cause and Detection (Technical Analysis) — NextGarrison: https://nextgarrison.com/blog/react2shell-cve-2025-55182-technical-analysis/
- React2Shell (CVE-2025-55182): RSC remote code execution — Xalgorix: https://www.xalgorix.com/blog/react2shell-cve-2025-55182-rsc-rce
