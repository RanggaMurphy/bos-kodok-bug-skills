---
name: audit-context-dossier
description: Membangun dossier konteks sebelum audit kode/bug bounty self-hosted: peta arsitektur, trust boundary, entry point, aliran data sensitif, asumsi keamanan, dan daftar pertanyaan terbuka, supaya hunting terarah bukan acak. Pakai di awal audit repo atau target white-box.
---

# Audit Context Dossier

> Skill tulisan sendiri (inspirasi: trailofbits/skills audit-context-building, ditulis ulang untuk workflow subagent Muse karena versi aslinya terikat Claude Workflow). Hanya target resmi in-scope.

## Kapan dipakai
- Mulai audit white-box repo self-hosted / program yang memberi akses kode.
- Target besar dan waktu terbatas; perlu prioritas permukaan sebelum hunting kelas vuln.
- Serah-terima konteks antar sesi/agen agar tidak mengulang pemetaan.

## Prinsip
Dossier adalah peta, bukan temuan. Pisahkan fakta teramati, inferensi, dan pertanyaan terbuka. Asumsi "tidak ditemukan" harus ditulis eksplisit agar tidak dianggap sudah diperiksa.

## Isi dossier
1. **Identitas target.** Repo/versi/commit, bahasa+framework, cara deploy, model multi-tenant atau single-tenant, peran pengguna.
2. **Arsitektur.** Komponen (web, API, worker, queue, DB, cache, storage), aliran request utama, dependensi eksternal, fitur AI/tool bila ada.
3. **Trust boundary.** Batas internet→app, app→DB, tenant A→tenant B, pengguna→admin, client→server (apa yang dipercaya dari client: role, tenantId, harga, flag).
4. **Entry point.** Route/API publik, endpoint terautentikasi, webhook, upload, import/export, admin panel, background job yang memproses input pengguna, MCP/tool endpoint.
5. **Data sensitif & aset.** Kredensial, token, PII, pembayaran, file pengguna; di mana disimpan, siapa bisa membaca, enkripsi/logging.
6. **AuthN/AuthZ model.** Mekanisme sesi/token, SSO/SCIM, verifikasi email, reset password, magic link, API key, service account; di mana otorisasi ditegakkan (middleware, per-handler, query filter).
7. **Permukaan berisiko tinggi.** Parser (XML, arsip, gambar, PDF), template, deserialisasi, SSRF fetcher (URL preview, webhook, import dari URL), query builder, file path, command execution, integrasi pembayaran.
8. **Riwayat & sinyal.** CVE/advisory proyek, changelog keamanan, area yang baru berubah (diff terakhir), TODO/FIXME keamanan, test yang hilang di area kritis.
9. **Asumsi & pertanyaan terbuka.** Hal yang belum terverifikasi: "diasumsikan tenant filter ada di semua query — belum dicek", "rules BaaS belum dibaca". Tiap asumsi diberi cara verifikasi.
10. **Rencana hunting terprioritas.** Urutan kelas vuln berdasarkan permukaan nyata (bukan checklist generik), skill hunt-* yang relevan, akun uji yang dibutuhkan (dua tenant, admin, dsb).

## Workflow
1. Baca README, struktur direktori, manifest dependensi, konfigurasi deploy, skema DB, definisi route.
2. Telusuri satu aliran vertikal penuh (request → auth → handler → DB → respons) untuk memahami pola otorisasi proyek.
3. Grep pola berisiko secukupnya untuk memetakan, bukan untuk langsung mengklaim temuan.
4. Tulis dossier sebagai file kerja (mis. `~/workspace/<target>/dossier.md`), perbarui saat fakta baru muncul; tandai tanggal/commit.
5. Turunkan rencana hunting dan akun uji dari dossier; hunting memakai skill kelas yang relevan.

## Bukti/kualitas
Dossier bagus bila agen/sesi lain bisa langsung hunting tanpa memetakan ulang, dan setiap klaim bisa ditunjuk sumbernya (file:baris atau observasi). Jangan masukkan secret nyata ke dossier; sebut lokasi dan jenisnya saja.

## False positive proses
- Menganggap pola di satu handler berlaku di semua handler.
- Menganggap dokumentasi = implementasi.
- Melewatkan worker/queue/webhook karena fokus ke HTTP saja.

## Format keluaran
File markdown dengan 10 bagian di atas; ringkasan eksekutif 5 baris di atas: target, boundary terpenting, 3 permukaan terberisiko, akun uji yang dibutuhkan, langkah pertama.
