# HANDOFF — Cheeko Bank v3.1

Tempel isi ini ke AI/pengembang berikutnya bersama zip proyek. Kontrak produk: `PRD.md` → `SKILL.md` → `DESIGN.md` (urutan prioritas). Catatan v3.1 ada di bagian atas PRD/SKILL.

## Arsitektur
```
index.html     situs nasabah, <body data-app="public">, 7 rute hash: beranda profil simpanan kredit daftar lantam legal
admin.html     Portal Pegawai, <body data-app="admin">, satu rute: admin. Login petugas sendiri.
sync.js        lapisan sinkronisasi klien (window.CheekoSync): prime(), attach(), changed(), login admin
script.js      mesin perbankan + UI nasabah. Membaca data-app untuk memilih ROUTES / SESSION_KEY.
script-admin.js UI petugas (hanya dimuat admin.html)
server.py      server stdlib + SQLite (cheeko.db)
```
Urutan skrip: `sync.js` → `script.js` (→ `script-admin.js`), semuanya `defer`.

## Aliran data
1. `boot` menunggu `CheekoSync.prime()`: tarik `GET /api/state`, tulis ke cache `localStorage["cheeko_bank_v3"]`. Server kosong → cache dibuang, state awal dibuat lalu dikirim.
2. `saveState()` → `CheekoSync.changed()` → kirim `PUT /api/state {baseVersion, state}` (debounce 150 ms). Versi server berbeda → **409**: klien memakai data server dan menampilkan toast bahwa aksi perlu diulang.
3. Perangkat lain diberi tahu lewat SSE (`GET /api/events`) lalu menarik `GET /api/state?since=N`. Polling 3 detik tetap jalan sebagai cadangan.
4. Kolom khusus perangkat tidak dikirim: `LOCAL_KEYS = activeCustomerId, pinLock, ui, activeToken` (script.js dan sync.js harus sama).
5. Saat pengguna sedang mengetik di kolom yang terlihat, state dari server diterapkan tanpa render ulang; render menyusul saat fokus lepas.

## Login petugas
`POST /api/admin/login {role, passcode}` → token + role (akun per peran via `PASS_*` di `.env`; `ADMIN_PASSCODE` = kunci induk, boleh semua peran). Selain kunci induk, pilihan peran di UI dikunci. Peran **tidak** ditegakkan di server untuk penulisan data (hanya di UI). Token (idle 15 menit, header `X-Admin-Token`, disimpan di `sessionStorage`). 5 salah per IP → kunci 60 detik. Token dijaga hidup oleh ping `/api/admin/check` tiap 60 detik selama sesi petugas aktif. `PUT /api/state` dengan `replace:true` (Reset Pabrik, Restore) wajib token, selain itu 403. Passcode tidak ada di kode klien. `Security.verifyPasscode` sengaja melempar error.

## Keputusan dan perbaikan v3.1
- Admin dipisah ke `admin.html`; tautan Portal Pegawai dihapus dari situs nasabah. Kunci sesi dipisah (`cheeko_bank_v3_session` vs `_admin`).
- **Bug diperbaiki:** kuota gratis BI-FAST 15x masih ada di kode dan teks padahal PRD K1 menghapusnya. Sekarang BI-FAST selalu Rp2.500 (`BiFast.info` flat; konfigurasi kuota dihapus; teks di script.js dan index.html disamakan).
- Yang **tidak** dibawa dari `cheeko.zip` lama: kode server dan skema SQLite lamanya, serta fitur yang tidak ada di V3. `server.py` v3.1 ditulis ulang dan hanya menyimpan satu snapshot state.

## Peran kredit (perubahan terbaru)
Satu peran **Analis Kredit** (rekomendasi + keputusan), dua akun **Customer Service** (peran sama), **pencairan oleh Teller** (`Credit.disburse` menolak aktor selain Teller). Status `Menunggu Reviu Analis 2` diganti `Menunggu Keputusan`; `normalizeState` memigrasikan data lama. Akun di `server.py` (`ACCOUNTS`: peran, label, passcode); label dikirim ke klien untuk lencana. UI pencairan: Loket Teller, `#tlLoans`. Uji vektor kredit lama T-kredit yang menyebut Analis 2 tidak lagi relevan.

## Setoran awal, RTGS/SKN
Status baru `Menunggu Setoran` (`Customers.activate` → kartu `c.card`, `opts.immediate` untuk simulasi/uji memicu setoran awal atas nama Sistem). `Teller.deposit` mengaktifkan akun saat setoran ke Daily ≥ `config.OPENING_DEPOSIT`. `Ops.transfer` menerima `skn`/`rtgs` (`config.BIG_TRANSFER`, hanya BizGiro, di luar limit harian); SKN diberi `meta.clearing` dan diselesaikan di `processDay`. Lencana sinkron hanya tampil saat offline. Fitur tunai-di-loket (pencairan offline) dari CHEEKO_FINAL.zip belum digabung.

## Antrean CS
`state.queueSeq` (counter), `queueNo`/`queueBy` pada customers (saat Menunggu) dan complaints. `App.nextQueueNo()` dipanggil `Registration.create` (kecuali `p.noQueue`, dipakai skenario simulasi nasabah aktif) dan pembuatan pengaduan. Logika di `script-admin.js` bagian 00c: `queueItems/queueCallNext/queueGate/renderQueue`. Gerbang hanya di UI (`custAction`, aksi pengaduan); mesin tidak memaksa. Kunci induk melewati gerbang. Antrean Teller belum ada.

## Panel Simulasi dan perbaikan tab
- `script-admin.js` bagian "00b": `Admin.initSim/renderSim/simRun/simRegister/simLoan/autofillAnalysis`. Data dibuat lewat mesin yang sama dengan formulir nasabah (`Registration.create`, `Customers.activate`, `Credit.create/recommend`). Aktivasi skenario memakai aktor `Sistem`.
- Bug lama diperbaiki: tab tersembunyi (mis. Manajemen Nasabah untuk peran lain) tetap membawa kelas `is-active`, sehingga tiap commit memaksa tampilan kembali ke tab pertama dan `activeTab()` bernilai null.
- Server: `TRUST_PROXY`, `PLAYER_ROLES`, `DEMO_HINTS`. Hosting: `PANDUAN-HOSTING.md` (belum diuji ujung ke ujung).

## Hasil uji (headless Chromium, 2 konteks = 2 perangkat)
Lulus: T1–T18 dan T20–T22 dari `SKILL.md` §13 (T19 klik ganda tidak diuji otomatis), login admin benar/salah/rate limit, registrasi di HP → muncul di admin tanpa reload, aktivasi CS → HP melihat status, setor Teller → saldo HP, 409 untuk tulis basi, 403 untuk replace tanpa token, reset pabrik menyebar ke HP.
**Belum diuji:** perangkat fisik nyata, layar ≤ 375 px untuk admin.html, cetak e-Statement, tiga perangkat atau lebih bersamaan, serta konflik nyata (dua aksi dalam beberapa puluh milidetik).

## Aturan kerja (diwarisi)
Tanpa framework/library di klien; server hanya library bawaan Python. Satu `index.html` tanpa reload antar-halaman nasabah. Kartu/grid tidak boleh terangkat saat hover. Perbarui file yang ada, jangan buat file baru tanpa alasan. Hasil akhir berupa zip lengkap tanpa `cheeko.db` dan `.env`.

## Tugas berikutnya (urut)
1. Uji di HP sungguhan lewat WiFi; cek `admin.html` di 375 px.
2. Bila konflik 409 terasa mengganggu di kelas: ganti ke merge per-entitas (id) atau pindahkan operasi tulis ke server.
3. Klaim di hero "50rb+ Nasabah Muda Aktif" adalah angka rekaan; ganti dengan label simulasi bila prototipe ditampilkan ke publik.
