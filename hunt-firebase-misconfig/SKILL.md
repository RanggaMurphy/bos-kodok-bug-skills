---
name: hunt-firebase-misconfig
description: Hunting misconfigurasi Firebase (Auth, Realtime Database, Firestore, Storage, Cloud Functions) dari konfigurasi client yang publik: signup/anonymous auth terbuka, rules baca/tulis longgar, bucket listing/upload, function tanpa auth. Playbook read-only berhenti-di-bukti; pelengkap hunt-baas-rls-rules. Pakai saat target web/mobile memakai Firebase.
---

# Firebase Misconfiguration Hunting

> Skill tulisan sendiri (inspirasi: trailofbits/skills firebase-apk-scanner references, ditulis ulang sebagai playbook manual read-only karena versi aslinya inti skrip probing aktif). Hanya target resmi in-scope.

## Kapan dipakai
- Aplikasi web/mobile dengan `firebaseConfig`/`google-services.json` publik (apiKey, projectId, databaseURL, storageBucket).
- Backend-as-a-service tanpa server sendiri; rules adalah satu-satunya otorisasi.

## Prasyarat / scope
- apiKey Firebase bukan secret; yang dinilai adalah rules dan konfigurasi Auth.
- Semua akun/dokumen uji milikmu. **Jangan** membaca/mengunduh database atau bucket produksi; bukti cukup penolakan/izin pada path uji dan metadata struktur seperlunya.
- Tulis hanya ke path/dokumen uji yang jelas milikmu dan hapus setelahnya bila diizinkan program.

## Metodologi deteksi
1. **Ekstrak konfigurasi.** Dari JS bundle/APK: apiKey, authDomain, databaseURL, projectId, storageBucket, messagingSenderId. Petakan layanan yang dipakai.
2. **Auth terbuka.** Email/password signup publik padahal aplikasi seharusnya invite-only; anonymous auth aktif memberi token "authenticated" ke siapa pun. Buat satu akun uji; jangan enumerasi email pengguna (itu kelas terpisah, uji secukupnya dengan email uji).
3. **Realtime Database rules.** Uji baca tanpa auth pada path akar dengan query dangkal (`shallow=true`) untuk melihat struktur tanpa mengambil isi; lalu path uji. Rules `.read: true` atau `auth != null` tanpa ikatan uid = data semua pengguna terbuka bagi siapa pun yang signup. Uji tulis hanya ke node uji milikmu.
4. **Firestore rules.** List koleksi root tanpa auth / dengan akun uji; dokumen akun uji B dibaca akun A; query koleksi penuh tanpa filter uid. Rules `allow read, write: if request.auth != null` adalah pola klasik bocor lintas pengguna.
5. **Storage rules.** List bucket tanpa auth; baca file uji; upload file uji kecil ke path uji lalu hapus. Listing nama file saja sudah kebocoran metadata.
6. **Cloud Functions.** Callable/HTTP function tanpa cek auth di handler: panggil dengan payload uji minimal dan amati penolakan/izin; jangan picu aksi nyata (email, pembayaran, hapus).
7. **Custom claims & role.** Bila role disimpan di dokumen pengguna yang bisa ditulis sendiri (Firestore user doc), uji akun uji menaikkan field role-nya dan apakah rules/function memercayainya.
8. **App Check & API restriction.** App Check tidak ditegakkan dan apiKey tanpa restriction memudahkan abuse kuota; nilai sebagai pendukung, bukan temuan utama sendirian.
9. **Data sensitif di client.** Remote Config / dokumen config publik berisi secret pihak ketiga (bukan apiKey Firebase). Buktikan keberadaan tanpa memakai secret-nya.

## Bukti yang cukup (berhenti di bukti)
Akun uji membaca dokumen uji milik akun lain; baca tanpa auth berhasil pada path non-publik; upload uji diterima bucket; function menjalankan aksi uji tanpa auth. Tangkapan request/response secukupnya, tanpa data pengguna nyata.

## False positive
- Koleksi/path yang memang publik by design (konten umum, leaderboard).
- Signup terbuka pada aplikasi konsumen publik (normal).
- Rules ketat per-uid dan function memverifikasi token+role server-side.

## Dampak
Kebocoran massal data pengguna, modifikasi/hapus data, privilege escalation via role doc, abuse kuota/biaya, takeover lewat function tanpa auth.

## Perbaikan
Rules least-privilege terikat `request.auth.uid` dan validasi field; matikan anonymous/signup bila tidak perlu; Storage rules per-pengguna; verifikasi auth+role di setiap function; role hanya via custom claims server-side; aktifkan App Check; batasi apiKey per platform/referrer.

## Format laporan singkat
Layanan+rules yang salah; akun uji yang dipakai; request bukti minimal; data apa yang terjangkau (tanpa mengambilnya); dampak; perbaikan rules contoh arahnya. Nyatakan tidak mengunduh data produksi.
