# GOWA Blast — Rancangan Sistem Lisensi

Status: rancangan awal (belum implementasi)
Tanggal: 2026-12-22

## 1. Tujuan

Menyediakan sistem lisensi untuk aplikasi desktop GOWA Blast yang dapat berjalan dengan penjualan/pembayaran manual terlebih dahulu, lalu berkembang ke website member area dan pembayaran otomatis tanpa mengganti protokol lisensi aplikasi.

License Server harus terpisah dari backend WhatsApp GOWA. Backend WhatsApp tidak menjadi sumber kebenaran status lisensi.

## 2. Arsitektur

Komponen yang direncanakan:

1. **License API** — layanan server untuk aktivasi, validasi, deactivation, renewal, dan status lisensi.
2. **License database** — pelanggan, pesanan, pembayaran, lisensi, aktivasi perangkat, serta audit log.
3. **Admin panel** — staf membuat pesanan manual, mencatat pembayaran yang sudah diverifikasi, menerbitkan lisensi, memperpanjang, menangguhkan, mencabut, dan mereset aktivasi.
4. **Member area** — tahap berikutnya; pelanggan dapat melihat/menyalin kode, status, masa berlaku, perangkat aktif, dan riwayat.
5. **Windows client** — layar aktivasi pertama, penyimpanan token aktivasi secara aman, validasi berkala, dan tampilan status/masa berlaku.

Alur pembayaran otomatis nantinya masuk melalui adapter/webhook ke License API. Webhook harus memverifikasi tanda tangan provider, idempotency key, dan status transaksi final sebelum lisensi diterbitkan.

## 3. Alur operasional versi pertama (manual)

1. Admin membuat pelanggan/pesanan di Admin Panel.
2. Admin menerima dan memeriksa pembayaran di luar sistem.
3. Admin menandai pembayaran sebagai terverifikasi.
4. Sistem menerbitkan kode lisensi secara acak dan mengikatnya ke paket/masa berlaku/batas perangkat.
5. Admin mengirim kode kepada pelanggan melalui kanal komunikasi yang disepakati.
6. Pelanggan memasukkan kode di aplikasi Windows.
7. Client meminta aktivasi ke License API.
8. Server memeriksa status lisensi dan kuota perangkat, lalu mengembalikan token aktivasi bertanda tangan.
9. Client menyimpan token dan memeriksa status secara berkala.

Jangan menerbitkan lisensi hanya berdasarkan unggahan bukti transfer. Persetujuan admin diperlukan untuk versi manual.

## 4. Status dan aturan lisensi

Status minimum:
- pending — dibuat tetapi belum siap digunakan/aktivasi.
- active — dapat diaktivasi dan digunakan.
- suspended — sementara tidak dapat digunakan.
- expired — masa berlaku berakhir.
- revoked — dicabut permanen.

Paket harus berupa data yang dapat diubah admin, bukan hard-coded di aplikasi. Setiap lisensi memiliki:
- kode lisensi (ditampilkan hanya saat penerbitan atau melalui mekanisme pemulihan aman),
- customer/order reference,
- plan dan entitlement,
- tanggal mulai dan akhir (akhir kosong untuk lifetime),
- batas aktivasi perangkat,
- status,
- catatan dan audit trail.

## 5. Aktivasi perangkat

- Saat instalasi pertama, client membuat installation ID acak dan menyimpannya secara lokal.
- Hindari fingerprint perangkat yang invasif atau terlalu rapuh; perubahan komponen komputer tidak semestinya otomatis mengunci pelanggan.
- Aktivasi baru diterima bila lisensi aktif dan jumlah perangkat belum mencapai batas.
- Sediakan deactivation dari aplikasi bila memungkinkan, serta reset perangkat melalui admin.
- Catat waktu, versi aplikasi, installation ID, dan status aktivasi. Batasi data perangkat pada yang diperlukan.

## 6. Validasi, keamanan, dan mode offline

- TLS untuk seluruh komunikasi.
- Kode lisensi harus memiliki entropi tinggi, dibuat dengan cryptographically secure random generator, dan tidak disimpan sebagai plaintext di database (simpan hash).
- Rate limit endpoint aktivasi/validasi dan catat percobaan gagal.
- Private signing key hanya berada di server; jangan pernah memasukkannya ke binary Windows.
- Server menerbitkan activation token bertanda tangan dengan masa berlaku terbatas. Client menyimpan token dengan fasilitas penyimpanan kredensial Windows bila tersedia.
- Client memverifikasi tanda tangan token secara lokal dan melakukan online revalidation berkala.
- Tetapkan offline grace period sebelum rilis komersial. Rekomendasi awal untuk diuji: 7 hari, tetapi angka final harus disetujui pemilik produk.
- Setelah grace period habis, tampilkan layar pemulihan/koneksi; jangan menghapus data atau sesi WhatsApp pelanggan.
- Jangan menjanjikan proteksi anti-crack absolut. Tujuannya mengurangi penyalahgunaan dan menyediakan kontrol entitlement yang dapat diaudit.

## 7. API awal (kontrak konseptual)

- POST /v1/activations — aktivasi dengan license key, installation ID, dan app version.
- POST /v1/activations/refresh — refresh token untuk aktivasi yang sudah dikenal.
- DELETE /v1/activations/{activation_id} — deactivation terautentikasi.
- GET /v1/licenses/status — status lisensi berdasarkan token aktivasi.
- Admin-only: endpoint pelanggan, pesanan, pembayaran, penerbitan, perpanjangan, suspend/revoke, dan reset perangkat.

Semua endpoint admin wajib autentikasi dan otorisasi berbasis peran. API tidak boleh mengembalikan hash kode lisensi atau private signing material.

## 8. Model data konseptual

- customers
- orders
- payments (manual terlebih dahulu; provider reference nullable untuk integrasi berikutnya)
- plans dan entitlements
- licenses
- activations
- audit_logs
- webhook_events (digunakan ketika payment gateway otomatis ditambahkan)

Perubahan status, penerbitan, perpanjangan, reset perangkat, suspend, dan revoke harus menghasilkan audit log.

## 9. Tahapan implementasi

### Tahap 0 — keputusan produk
Konfirmasi paket, masa berlaku, batas perangkat, kebijakan offline, dan cara pelanggan menerima kode.

### Tahap 1 — License Server MVP
Bangun service terpisah, migrasi database, admin authentication, manual customer/order/payment verification, license issuance, activation, validation, revoke, dan audit log. Member area dan payment gateway belum diperlukan.

### Tahap 2 — integrasi desktop
Tambahkan activation screen, token storage, online validation, offline grace, status lisensi, dan penanganan expired/suspended.

### Tahap 3 — admin/member web
Bangun admin panel yang lebih lengkap dan member area. Pilihan framework/hosting ditentukan setelah kebutuhan domain dan deployment diputuskan.

### Tahap 4 — pembayaran otomatis
Tambahkan adapter payment gateway, verifikasi webhook, idempotency, rekonsiliasi pembayaran, dan penerbitan lisensi otomatis.

### Tahap 5 — hardening dan rilis
Uji replay, brute force, duplikasi webhook, pencabutan, expiry, reset perangkat, kehilangan koneksi, perubahan jam sistem, backup/restore, serta migrasi versi API.

## 10. Hal yang belum diputuskan

1. Paket penjualan dan harga.
2. Masa berlaku yang ditawarkan: bulanan, tahunan, lifetime, atau kombinasi.
3. Jumlah perangkat per paket.
4. Offline grace period final.
5. Apakah lisensi bisa dipindahkan sendiri oleh pelanggan atau hanya melalui admin.
6. Kanal pengiriman kode untuk tahap manual.
7. Teknologi/hosting License Server dan Admin Panel.
8. Payment gateway yang akan digunakan setelah website siap.

## 11. Prinsip kompatibilitas

- License API versioned (/v1) dan independen dari API WhatsApp.
- Gangguan License Server tidak boleh merusak database, sesi, atau data WhatsApp.
- Perubahan paket/entitlement harus dikelola server-side.
- Windows client tidak boleh menyimpan kredensial admin atau signing key.
- Jangan mulai mengunci fitur produksi sebelum alur aktivasi, pemulihan, dan dukungan pelanggan diuji end-to-end.
