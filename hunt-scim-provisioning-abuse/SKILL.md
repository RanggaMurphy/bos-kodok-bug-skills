---
name: hunt-scim-provisioning-abuse
description: Hunting bug lapisan provisioning SCIM: endpoint tanpa auth, externalId collision, manipulasi atribut internal/role via grup, bypass verifikasi email, re-provisioning pengguna yang dinonaktifkan, dan token SCIM yang bocor ke URL penyerang.
---

# SCIM Provisioning Abuse (Beyond SSO)

> Skill tulisan sendiri dari riset writeup publik. Hanya untuk target resmi in-scope dengan izin program.

## Kapan dipakai
SaaS multi-tenant dengan SSO enterprise + SCIM (Okta/Azure AD provisioning), endpoint /scim/v2/Users|Groups, ServiceProviderConfig.

## Prasyarat / scope
Butuh tenant/organisasi uji milikmu dengan hak admin untuk mengaktifkan SCIM dan token provisioning milikmu. Semua pengguna target adalah akun uji di tenant-mu. Jangan mengubah email/role pengguna nyata; bukti berhenti pada akun uji yang berubah statusnya.

## Metodologi deteksi
1. Recon endpoint: ServiceProviderConfig, Users, Groups, Bulk; catat auth yang diminta untuk tiap operasi (termasuk tanpa token).
2. Uji mapping atribut: buat pengguna uji via SCIM dengan atribut ekstra (role, userType, organization, active) dan lihat mana yang masuk ke objek internal.
3. Uji externalId/id collision dengan nilai milik akun uji lain di tenant-mu (termasuk nilai numerik kecil) — apakah menimpa/memeta ke pengguna yang ada.
4. Uji grup: buat grup SCIM dengan id/displayName menyerupai peran internal dan anggota akun uji; periksa peran yang diperoleh.
5. Uji verifikasi: ganti email akun uji via SCIM PATCH ke mailbox uji lain; apakah status terverifikasi ikut berpindah tanpa konfirmasi, dan apakah reset password kemudian sampai ke mailbox baru.
6. Uji deprovisioning: nonaktifkan akun uji, lalu kirim update SCIM tak terkait; apakah akun hidup lagi.
7. Uji token management di sisi IdP uji: mengubah baseURL integrasi — apakah token lama dikirim ke URL baru (gunakan server kolaborator milikmu).
8. Uji isolasi tenant: token SCIM tenant A terhadap id pengguna tenant B (keduanya milikmu).

## Bukti yang cukup (berhenti di bukti)
Salah satu: operasi SCIM tanpa auth mengubah akun uji; email akun uji berpindah terverifikasi tanpa konfirmasi; grup SCIM memberi peran internal ke akun uji; akun nonaktif hidup lagi; token terkirim ke kolaborator. Berhenti di akun uji.

## False positive
SCIM mewajibkan token ber-scope tenant; atribut internal diabaikan; ganti email memicu verifikasi ulang; id asing ditolak; deprovisioning bertahan terhadap update biasa.

## Dampak
Account takeover, privilege escalation ke admin, bypass verifikasi domain, akses lintas tenant, kebocoran kredensial provisioning.

## Perbaikan
Auth + otorisasi per-tenant di semua operasi SCIM; allowlist atribut yang dipetakan; jangan pakai id/externalId dari klien sebagai kunci internal/role; ganti email/username via SCIM memicu verifikasi dan notifikasi; token hanya dikirim ke baseURL yang terdaftar dan dirotasi saat URL berubah.

## Format laporan singkat
- Judul: [kelas bug] pada [fitur/endpoint] memungkinkan [dampak] bagi [peran penyerang].
- Ringkasan: satu-dua kalimat akar masalah dan batas yang dilanggar.
- Langkah reproduksi: akun uji yang dipakai, request/langkah minimal, hasil yang diamati vs yang diharapkan.
- Bukti: tangkapan layar/log secukupnya dengan data uji sendiri; sebutkan apa yang sengaja tidak dilakukan (tidak mengambil data/kredensial nyata).
- Dampak & prasyarat: interaksi korban, peran, dan kondisi yang dibutuhkan, dinilai jujur.
- Perbaikan yang disarankan: mengacu bagian Perbaikan di atas.

## Sumber inspirasi
- SCIM Hunting - Beyond SSO — Doyensec blog: https://blog.doyensec.com/2025/05/08/scim-hunting.html
- SCIM Exploitation: Hacking the Provisioning Layer — Kayssel: https://www.kayssel.com/newsletter/issue-51/
- Bypass Email Verification via SCIM provisioning (HackerOne report #565883, mirror): https://instrecon.site/report/565883
