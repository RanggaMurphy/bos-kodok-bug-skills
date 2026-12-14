---
name: hunt-message-queue-security
description: Hunting bug message queue dan event streaming: Kafka ACL longgar, RabbitMQ management API/default creds, Redis/SQS/PubSub tanpa auth, schema registry, DLQ berisi data sensitif, dan consumer yang memercayai pesan tanpa validasi (deserialisasi, tenant spoofing). Pakai saat arsitektur target memakai broker pesan dan permukaannya terjangkau dari scope.
---

# Message Queue Security Hunting

> Skill tulisan sendiri (inspirasi: vigilantshield/Claude-HunterKit api-19-message-queue, ditulis ulang dengan framing otorisasi dan berhenti-di-bukti). Hanya target resmi in-scope; broker internal yang tidak in-scope jangan disentuh.

## Kapan dipakai
- Target mengekspos Kafka, RabbitMQ, Redis, NATS, Pulsar, SQS/SNS, Pub/Sub, atau management UI-nya dalam scope.
- Fitur webhook/event yang diteruskan ke queue lalu diproses consumer (jalur injeksi pesan).
- Dead-letter queue, schema registry, Kafka Connect yang terjangkau.

## Prasyarat / scope
- Pastikan broker/management endpoint benar-benar in-scope program; banyak program hanya mencakup aplikasi web-nya.
- Semua pesan uji memakai tenant/akun uji; jangan membaca isi antrean produksi. Bukti cukup metadata/topik uji, bukan isi pesan pengguna nyata.

## Metodologi deteksi
1. **Inventaris permukaan.** Port/protocol broker, management API/UI (RabbitMQ 15672, Kafka UI, Schema Registry 8081, Redis 6379), auth yang diminta tiap permukaan.
2. **Auth & ACL Kafka.** Tanpa kredensial / kredensial akun uji: list topic, describe ACL, produce/consume ke topic uji. ACL `*` untuk principal anonim atau semua user terautentikasi = temuan. Uji lintas tenant dengan dua akun uji bila multi-tenant.
3. **RabbitMQ.** Management API tanpa auth atau default creds yang masih aktif (hanya uji bila program mengizinkan credential testing; satu percobaan, jangan brute force). Virtual host lain yang bisa diakses akun uji, permission configure/write/read yang terlalu luas.
4. **Redis.** Tanpa AUTH, perintah berbahaya terbuka (CONFIG, EVAL, KEYS di produksi — jangan jalankan yang destruktif; bukti cukup `PING`/`INFO` seperlunya dan penolakan/izin yang teramati). Keyspace tenant lain terlihat dari akun uji.
5. **Cloud queue (SQS/SNS/Pub/Sub).** Policy resource yang mengizinkan principal asing; uji dengan akun cloud uji milikmu: ReceiveMessage/SendMessage ke antrean target hanya bila scope mengizinkan dan berhenti di bukti izin, jangan ambil pesan nyata.
6. **Schema registry.** Tanpa auth: list subject, baca skema (kebocoran struktur data), dan terutama tulis/ubah skema yang bisa meracuni consumer. Uji tulis hanya pada subject uji.
7. **DLQ & retensi.** Dead-letter queue berisi payload gagal (sering berisi data sensitif/token) yang bisa dibaca peran rendah. Buktikan dengan pesan uji yang sengaja gagal, bukan membaca DLQ produksi.
8. **Consumer trust.** Pesan dari sumber yang bisa dipengaruhi pengguna (webhook, form, API publik) diproses consumer tanpa validasi tenant/skema: tenant spoofing (field tenantId di payload dipercaya), deserialisasi objek berbahaya, SSRF dari URL di payload. Bukti: pesan uji mengubah data akun uji sendiri lintas batas yang seharusnya.
9. **Kafka Connect / connector.** REST API Connect tanpa auth = buat connector yang membaca database/file (uji hanya list connector dan penolakan/izin; jangan buat connector yang benar-benar mengekstrak data).
10. **Poison message / DoS consumer.** Satu pesan malformed membuat consumer crash-loop untuk semua tenant. Buktikan di antrean uji; jangan racuni antrean bersama.

## Bukti yang cukup (berhenti di bukti)
Izin terbukti pada sumber daya uji: produce/consume topic uji tanpa hak, management API terbuka, skema bisa ditulis, pesan uji lintas tenant diproses. Jangan membaca/mengunduh isi antrean produksi.

## False positive
- Broker hanya terjangkau dari jaringan internal dan tidak in-scope (laporkan sebagai catatan, bukan temuan, bila program tidak mencakupnya).
- Topic publik yang memang dirancang terbuka tanpa data sensitif.
- Default creds yang sudah diganti dan lockout aktif.

## Dampak
Kebocoran/penyuntikan event bisnis, account takeover lewat event palsu, privilege escalation, kebocoran data via DLQ/skema, DoS pemrosesan.

## Perbaikan
Auth kuat + ACL least-privilege per topic/vhost/antrean; management API tidak diekspos publik; matikan default creds; validasi skema dan tenant di consumer (jangan percaya field payload); DLQ terenkripsi dan akses terbatas; Connect REST di belakang auth; isolasi tenant di broker.

## Format laporan singkat
Judul kelas+broker+dampak; bukti izin pada sumber daya uji; prasyarat jaringan/scope; dampak; perbaikan. Nyatakan tidak membaca pesan produksi.
