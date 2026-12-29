> **Perubahan terbaru (v3.1).** (1) Rekening baru tidak lagi Rp0: CS memverifikasi dan menyerahkan kartu fisik (status *Menunggu Setoran*), Teller menerima setoran awal minimal Rp50.000 ke Cheeko Daily lalu akun *Aktif*. (2) Transfer SKN (kliring, maks. Rp1 miliar) dan RTGS (min. Rp100 juta) khusus BizGiro. (3) Lencana status sinkronisasi dihapus (hanya muncul saat offline). Bagian di bawah yang menyebut saldo awal Rp0 atau hanya BI-FAST sudah tidak berlaku.

> **Perubahan peran kredit (v3.1).** Hanya ada **satu Analis Kredit** (menggantikan Analis Kredit 1 dan 2) dan ada **dua petugas Customer Service**. Alur kredit: Diajukan → Analis Kredit memberi rekomendasi → **Menunggu Keputusan** (nama baru, dulu "Menunggu Reviu Analis 2") → Disetujui/Ditolak/Dikembalikan oleh Analis Kredit yang sama → **pencairan oleh Teller**, bukan analis. Prinsip empat mata antar-analis tidak lagi berlaku; pemisahan tugas kini antara Analis Kredit (memutuskan) dan Teller (mencairkan). Bagian PRD/SKILL di bawah yang menyebut Analis 1/2 dan pencairan oleh Analis 2 sudah tidak berlaku.

> **Catatan v3.1 (Desember 2026).** Dokumen ini ditulis untuk v3 (localStorage, satu perangkat). v3.1 mengubah empat hal, yang berlaku di atas isi di bawah ini:
> 1. **Dua halaman**: `index.html` (nasabah, 7 rute) dan `admin.html` (Portal Pegawai, login sendiri). Rute `#admin` sudah tidak ada di `index.html`.
> 2. **Lintas perangkat**: `server.py` + SQLite menyimpan satu salinan data. Bagian "Di Luar Lingkup" (§20) tidak lagi memuat multi-perangkat dan backend sinkronisasi. Mesin perbankan tetap di browser.
> 3. **Login petugas diperiksa server** (`ADMIN_PASSCODE` di `.env`), bukan di klien. Passcode `CHEEKO2026` hanya nilai bawaan server.
> 4. K1 diterapkan penuh: BI-FAST selalu Rp2.500, tanpa kuota gratis (sebelumnya kode masih memakai aturan v2).
> Rincian teknis: `HANDOFF.md`.

# PRD v3 — Cheeko Bank: Media Role Play Simulasi Pelayanan Bank Digital

PT Bank Cheeko Digital Indonesia (merek: **Cheeko Bank**). Prototipe akademik untuk Tugas UAS Mata Kuliah Perbankan, D-IV Manajemen Informatika, Politeknik Negeri Sriwijaya.

Dokumen ini adalah **kontrak produk** untuk Tahap 2 (`index.html`, `style.css`, `script.js`). Kontrak teknis (ID DOM, skema `cheeko_v3_db`, algoritma) ada di `SKILL.md`. Kontrak visual ada di `DESIGN.md`. Jika ada selisih antar-dokumen, urutan prioritas: **PRD → SKILL → DESIGN**.

Semua proses berjalan 100% native di browser (tanpa Google Form, tanpa API eksternal, tanpa backend). Data hanya di `localStorage` perangkat.

---

## 0. Ringkasan Perubahan v2 → v3 dan Keputusan yang Perlu Disetujui

### 0.1. Yang berubah

| Area | v2 | v3 |
|---|---|---|
| Tujuan | Demo produk digital | Media role play 25–30 menit, 6 peran |
| Saldo registrasi | Setoran awal dari formulir | **Rp0**, status `Menunggu`, diaktifkan CS, saldo masuk lewat Teller |
| Portal | Tidak ada | `#admin` (5 peran petugas) |
| Waktu | Waktu nyata | **`TimeMachine`** (`simDate`) |
| Kredit | Setujui instan | Pengajuan 6C → Analis 1 → Analis 2 → pencairan (provisi) → cicilan + denda |
| Produk | Parameter ilustratif | Parameter bank nyata + PPh Final 20% bersyarat |
| Agen | Tidak ada | **Teman Cheeko** (adaptasi BRILink / Laku Pandai) |
| Keamanan | PIN | Sesi idle 15 menit, kunci perangkat 60 detik, Ganti PIN, idempotensi |
| Halaman | 6 rute | **8 rute** (`#admin`, `#legal` baru) |
| Penyimpanan | `cheeko_v2_*` | **`cheeko_v3_*`** (tidak dimigrasi, kunci v2 dibersihkan) |

### 0.2. Keputusan desain dan asumsi (mohon dikoreksi sebelum Tahap 2)

Spesifikasi Anda tidak menjawab beberapa titik. Saya memilih jawaban di bawah agar kontrak tidak ambigu.

| # | Titik ambigu | Keputusan di dokumen ini |
|---|---|---|
| K1 | Kuota gratis BI-FAST 15x (v2) bertabrakan dengan "BI-FAST Rp2.500" | **Kuota gratis dihapus.** BI-FAST selalu Rp2.500. Metrik Beranda "15x Gratis BI-FAST" diganti "Rp2.500 BI-FAST flat" |
| K2 | Mau membuka Vault/GoalSaver/BizGiro tanpa Daily, dana Vault Non-ARO, pencairan kredit, dan Pindah Buku butuh tujuan | **Cheeko Daily wajib menjadi Rekening Utama.** Registrasi nasabah baru untuk produk apa pun otomatis membuat Daily + produk pilihan (paket) |
| K3 | Status akun di level nasabah atau rekening | **Level nasabah** (`customer.status`) dan berlaku untuk semua rekening. Tiga status operasional: `Menunggu`, `Aktif`, `Diblokir`. Tombol **Tolak** menghasilkan status terminal `Ditolak` (bukan status operasional, tidak bisa login) |
| K4 | Teller "satu-satunya jalur saldo tunai" vs Setor Tunai Agen | Teller = satu-satunya jalur **di loket bank**. Setor Tunai Agen memakai **float agen** (dana agen dikurangi, saldo nasabah bertambah), bukan uang baru dari luar sistem |
| K5 | Siapa mencairkan kredit | **Analis Kredit 1** menganalisis dan memberi rekomendasi. **Analis Kredit 2** mereviu (prinsip empat mata) dan satu-satunya yang bisa menyetujui + mencairkan |
| K6 | Dasar "total portofolio" untuk pajak | Jumlah saldo seluruh rekening simpanan nasabah `Aktif` (Daily + GoalSaver + BizGiro + pokok Vault) **pada saat bunga dikreditkan**, sebelum bunga periode itu |
| K7 | Arti "+1 Bulan (Tutup Buku)" | Maju hari demi hari sampai **tanggal 1 bulan berikutnya**; tutup buku bulan berjalan dieksekusi tepat sekali. `+1 Tahun` = maju ke tanggal yang sama tahun depan (12 tutup buku) |
| K8 | Siapa boleh mengajukan kredit | Hanya nasabah **login** dan berstatus **`Aktif`** yang memiliki Daily `Aktif` |
| K9 | Formulir registrasi tanpa setoran awal | Kolom setoran dihapus. Ditambah data CDD (alamat, tujuan pembukaan rekening, sumber dana) sesuai prinsip APU-PPT. Vault mencatat **rencana penempatan** |
| K10 | Pajak "bunga/jasa giro/deposito" | Berlaku seragam: PPh Final 20% atas bunga/jasa giro/bunga deposito bila portofolio **> Rp7.500.000**; 0% bila **≤ Rp7.500.000** |

---

## 1. Identitas dan Tujuan

| Atribut | Nilai |
|---|---|
| Nama resmi | PT Bank Cheeko Digital Indonesia |
| Merek | Cheeko Bank |
| Jenis | Bank Umum Konvensional, layanan digital terintegrasi 24/7 |
| Tagline | "Simpan Sigap, Transaksi Lantam 24/7." |
| Penjaminan | LPS sampai Rp2 Miliar per nasabah per bank (UU No. 24 Tahun 2004) |
| Kepatuhan | UU P2SK No. 4/2023, POJK No. 8/2023, POJK No. 22/2023, UU PDP No. 27/2022 |

**Tujuan produk v3:** menjadi media operasional role play pelayanan bank digital selama **25–30 menit** dengan perpindahan peran **Nasabah, Customer Service, Teller, Digital Banking Officer, Analis Kredit 1, Analis Kredit 2**, memakai parameter perbankan nyata yang disederhanakan.

**Keberhasilan diukur dari:** satu alur lengkap (registrasi → aktivasi → setoran → transaksi digital → kredit 6C → tutup buku bulanan → rangkuman) dapat diselesaikan di satu perangkat dalam 30 menit tanpa error, dan seluruh angka bisa diverifikasi dengan hitungan manual (vektor uji di `SKILL.md` §13).

### 1.1. Enam Pilar Filosofi Hamster (dipertahankan)

1. **Kantung Pipi** (likuiditas harian): Cheeko Daily, Cheeko GoalSaver.
2. **Menimbun di Sarang** (aset jangka panjang): Cheeko Vault.
3. **Roda Putar** (perputaran dana): Cheeko BizGiro, FlexiCash, GrowUMKM.
4. **Teritorial & Waspada** (keamanan): e-KYC, PIN 6 digit, kunci perangkat, anti-phishing.
5. **Aktif Nokturnal** (24/7): Cheeko Lantam, Teman Cheeko.
6. **Terowongan Bawah Tanah** (infrastruktur): BI-FAST, QRIS, GPN, e-wallet.

---

## 2. Peran, Hak Akses, dan Pembagian Tugas

### 2.1. Enam peran role play

| Peran | Bekerja di | Tugas utama |
|---|---|---|
| **Nasabah** | `#daftar`, `#lantam`, `#kredit` | Registrasi, e-KYC, transaksi, pengajuan kredit, bayar cicilan |
| **Customer Service (CS)** | `#admin` | Verifikasi dan aktivasi nasabah, Tolak, Blokir/Buka Blokir, pengaduan |
| **Teller** | `#admin` | Setor tunai (satu-satunya jalur tunai di loket), pencatatan sumber dana |
| **Digital Banking Officer (DBO)** | `#admin` | `TimeMachine`, monitor agen Teman Cheeko, cadangan/restore/reset pabrik |
| **Analis Kredit 1** | `#admin` | Analisis 6C, DSR, checklist dokumen, rekomendasi awal |
| **Analis Kredit 2** | `#admin` | Reviu kedua, persetujuan, pencairan |

### 2.2. Matriks hak akses petugas (RBAC)

| Fitur `#admin` | CS | Teller | DBO | Analis 1 | Analis 2 |
|---|:-:|:-:|:-:|:-:|:-:|
| Manajemen Nasabah (Setujui, Tolak, Blokir) | ✔ | – | – | – | – |
| Pengaduan nasabah | ✔ | – | – | – | – |
| Loket Setor Tunai | – | ✔ | – | – | – |
| Monitor Agen Teman Cheeko | – | – | ✔ | – | – |
| Kontrol Waktu (`TimeMachine`) | – | – | ✔ | – | – |
| Cadangan, Restore, Reset Pabrik | – | – | ✔ | – | – |
| Workbench: analisis + rekomendasi | – | – | – | ✔ | baca |
| Workbench: reviu, setujui, tolak, cairkan | – | – | – | baca | ✔ |
| Audit Log (baca) | ✔ | ✔ | ✔ | ✔ | ✔ |
| Tanggal simulasi (baca) | ✔ | ✔ | ✔ | ✔ | ✔ |

Fitur tanpa hak akses tidak dirender (bukan hanya disabled). Pergantian peran lewat **Pemilih Peran Aktif** (`#roleSelect`) tanpa login ulang dan tercatat di audit (`Aksi = Ganti Peran`).

### 2.3. Alur besar

```
Nasabah daftar (#daftar) ──► status Menunggu, saldo Rp0
        │
        ▼
CS verifikasi (#admin) ──► Aktif  (atau Tolak / Blokir)
        │
        ▼
Teller setor tunai ──► saldo masuk
        │
        ▼
Nasabah transaksi (#lantam): transfer, tagihan, QRIS, top-up, Teman Cheeko
        │
        ├─► Nasabah ajukan kredit 6C (#kredit)
        │        ▼
        │   Analis 1: 6C, DSR, rekomendasi
        │        ▼
        │   Analis 2: reviu, setujui, cairkan (plafon − provisi → Daily)
        │
        ▼
DBO TimeMachine: +1 Bulan ──► bunga, pajak, admin, jatuh tempo, denda
        │
        ▼
Rangkuman Layanan Sesi (penutupan)
```

---

## 3. Arsitektur Halaman (SPA, Hash Routing)

| Hash | Halaman | Isi inti |
|---|---|---|
| `#beranda` | Beranda | Hero + kartu debit 3D, metrik, jaringan, 4 produk, stepper, teaser Teman Cheeko |
| `#profil` | Profil & Filosofi | Visi-misi, bento 6 pilar + roda, segmentasi, kantor, **"Siapa yang melayani Anda"** (6 peran) |
| `#simpanan` | Simpanan | 4 produk + **Matriks Perbandingan** + kalkulator Vault |
| `#kredit` | Kredit | 2 produk, kalkulator (dengan provisi), **formulir 6C** (gerbang login), pelacak status |
| `#daftar` | Buka Rekening | Wizard 4 tahap adaptif, selalu bisa direset ke Langkah 1 |
| `#lantam` | Cheeko Lantam | Login nasabah, portofolio, 9 tab layanan |
| `#admin` | Portal Pegawai | Login passcode, pemilih peran, panel per peran |
| `#legal` | Hukum & Legalitas | 4 tab: S&K, Privasi, Kepatuhan, Hubungi Kami & Pengaduan |

Komponen global: Modal RIPLAY, Modal e-Receipt, Drawer Lantam Care, Panel Notifikasi, Modal Alasan, Modal Detail Nasabah, Modal Rangkuman Sesi, Modal Peringatan Idle, Banner Kunci Perangkat, Lembar Cetak e-Statement, Cheeko AI Advisor, Toast.

---

## 4. Produk Simpanan (Parameter Nyata)

### 4.1. Aturan produk

| Parameter | **Cheeko Daily** | **Cheeko GoalSaver** | **Cheeko BizGiro** | **Cheeko Vault** |
|---|---|---|---|---|
| Jenis | Tabungan harian | Tabungan rencana | Giro UMKM | Deposito berjangka |
| Saldo awal registrasi | **Rp0** | **Rp0** | **Rp0** | **Rp0** (penempatan dilakukan terpisah) |
| Saldo mengendap minimum | **Rp20.000** | **Rp0** | **Rp100.000** | – (pokok terkunci) |
| Biaya admin | **Rp0** | **Rp0** | **Rp15.000/bulan**, **Rp0** jika saldo rata-rata bulanan **≥ Rp10.000.000** | Rp0 |
| Bunga / jasa giro | `< Rp1 jt` **0,5%**; `Rp1 jt – < Rp50 jt` **2,5%**; `≥ Rp50 jt` **3,5%** p.a. (tier berlaku untuk seluruh saldo harian) | **4,0% p.a.** | **1,5% p.a.** untuk saldo `≥ Rp5.000.000` (di bawahnya 0%) | 1 bln **4,25%**; 3 bln **4,50%**; 6 bln **4,75%**; 12 bln **5,00%** p.a. |
| Limit transfer harian | **Rp25.000.000/hari** | Tidak ada transfer keluar | **Rp100.000.000/hari** | Tidak ada |
| Transaksi konsumsi (QRIS, Tagihan, Top-Up, Tarik Tunai) | Boleh | **Terkunci** | Boleh | Terkunci |
| Pencairan dana | Bebas sesuai saldo mengendap | Hanya **Pindah Buku ke Cheeko Daily** | Sesuai saldo mengendap | Saat jatuh tempo ke Daily (Non-ARO), atau cair dini |
| Pajak bunga | Lihat §5.2 | Lihat §5.2 | Lihat §5.2 | Lihat §5.2 |

### 4.2. Aturan khusus Cheeko Vault

| Aturan | Nilai |
|---|---|
| Penempatan minimum | **Rp1.000.000** |
| Sumber dana (wajib salah satu) | Debit **Cheeko Daily** (Lantam, PIN) atau **setoran tunai Teller** |
| Tenor | **1, 3, 6, 12 bulan** |
| Jatuh tempo | **Non-ARO**: pokok + bunga neto cair ke Daily. **ARO**: pokok diperpanjang dengan tenor sama dan bunga yang berlaku saat itu, bunga neto cair ke Daily |
| Satu rekening Vault | Satu penempatan. Dana tambahan = rekening Vault baru |
| Cair dini (*early break*) | Bunga berjalan **hangus** + biaya **Rp25.000**. Sisa pokok ke Daily |
| Bunga | Sederhana: `nominal × bunga_pa × tenor/12`, dibayar saat jatuh tempo |

### 4.3. Matriks Perbandingan 4 Produk (wajib tampil di `#simpanan`)

Baris matriks (kolom: Daily | GoalSaver | BizGiro | Vault):

1. Jenis produk
2. Cocok untuk
3. Saldo awal registrasi
4. Saldo mengendap minimum
5. Biaya admin
6. Bunga / jasa giro
7. Limit transfer harian
8. QRIS, Tagihan, Top-Up, Tarik Tunai
9. Cara pencairan
10. Pajak bunga
11. Penjaminan LPS

Isi sel mengikuti §4.1 dan §4.2 persis. Kolom produk memakai warna varian produk (lihat `DESIGN.md` §5.3).

---

## 5. Bunga dan Pajak

### 5.1. Perhitungan bunga

| Produk | Akrual harian | Pembayaran |
|---|---|---|
| Daily | `saldo_akhir_kemarin × rate(tier saldo itu) / 365` | Tutup buku bulanan |
| GoalSaver | `saldo × 4,0% / 365` | Tutup buku bulanan |
| BizGiro | `saldo × 1,5% / 365` bila saldo ≥ Rp5.000.000, selain itu 0 | Tutup buku bulanan |
| Vault | Tidak ada akrual | Saat jatuh tempo |

Hanya nasabah berstatus `Aktif` yang menerima akrual. Akrual disimpan desimal, dibulatkan (`Math.round`) saat dikreditkan.

### 5.2. PPh Final 20%

Dasar hukum yang dirujuk di UI (disederhanakan untuk simulasi): UU HPP, Pasal 4 ayat (2) UU PPh, PP No. 131 Tahun 2000.

| Kondisi pada saat bunga dikreditkan | Pajak |
|---|---|
| Total portofolio simpanan nasabah **> Rp7.500.000** | **20% × bunga bruto** (dibulatkan), dipotong otomatis |
| Total portofolio **≤ Rp7.500.000** | **0%** |

Bunga neto = bunga bruto − pajak. Mutasi bunga menampilkan **bruto, pajak, neto**. Pajak dihitung per entri bunga (per rekening per periode). Kalkulator Vault di `#simpanan` menerima kolom opsional "Saldo simpanan lain" agar dasar pajak sama dengan sistem.

### 5.3. Biaya admin BizGiro

Saat tutup buku: `rata_rata_saldo = Σ saldo_akhir_hari / jumlah_hari_aktif_bulan_itu`. Jika `≥ Rp10.000.000` → Rp0, selain itu Rp15.000. Biaya dipotong `min(biaya, saldo)` agar saldo **tidak pernah negatif**.

---

## 6. Biaya, Limit, dan Proteksi Transaksi

### 6.1. Tabel biaya dan batas

| Layanan | Biaya | Batas |
|---|---|---|
| Transfer sesama Cheeko | **Rp0** | Min Rp10.000. Masuk hitungan limit harian |
| Transfer antarbank (BI-FAST) | **Rp2.500** | Min Rp10.000, maks Rp250.000.000, masuk limit harian |
| Pindah Buku antar rekening sendiri | Rp0 | Min Rp10.000. Tidak masuk limit harian |
| QRIS | **Rp0** | Min Rp1.000, **maks Rp10.000.000/transaksi** |
| Pembayaran tagihan (PLN, Internet, BPJS, UKT) | Rp2.500 | Rp10.000 – Rp50.000.000 |
| Top-Up e-wallet (GoPay, OVO, DANA, ShopeePay) | Rp1.000 | Rp10.000 – Rp2.000.000 |
| Tarik Tunai Teman Cheeko | Rp2.000 | Rp50.000 – Rp2.500.000 |
| Setor Tunai Agen Teman Cheeko | Rp1.500 | Rp50.000 – Rp5.000.000 |
| Setor Tunai Teller | Rp0 | Rp10.000 – Rp100.000.000 per transaksi |
| Cair dini Vault | Rp25.000 | Lihat §4.2 |

### 6.2. Proteksi wajib

| Proteksi | Aturan |
|---|---|
| Saldo tidak negatif | Semua pergerakan saldo lewat satu fungsi `Ledger.post()` yang **menolak** hasil `< 0` |
| Saldo mengendap | Debit ditolak bila sisa saldo `<` saldo mengendap produk |
| Limit harian | Dihitung per rekening per `simDate`. Bar sisa limit di kartu saldo |
| Status akun | `Menunggu` dan `Diblokir` tidak bisa transaksi keluar dan tidak bisa menerima dana |
| Penerima internal | Hanya rekening Daily atau BizGiro milik nasabah `Aktif` yang bisa menerima transfer. GoalSaver dan Vault tidak menerima transfer pihak lain |
| Klik ganda | **Execution lock** global + **token idempotensi** per formulir (`SKILL.md` §5.8) |
| PIN | 6 digit. Salah 3x berturut-turut → kunci perangkat 60 detik |

---

## 7. Status Akun dan Registrasi

### 7.1. Status

| Status | Login | Lihat saldo | Transaksi keluar | Terima dana | Ajukan kredit |
|---|:-:|:-:|:-:|:-:|:-:|
| `Menunggu` | ✔ | ✔ (Rp0) | ✘ | ✘ | ✘ |
| `Aktif` | ✔ | ✔ | ✔ | ✔ | ✔ |
| `Diblokir` | ✔ (baca saja) | ✔ | ✘ | ✘ | ✘ |
| `Ditolak` (terminal) | ✘ | – | – | – | – |

Banner status `#statusBanner` di dashboard menjelaskan keadaan dan langkah berikutnya.

### 7.2. Registrasi nasabah baru (`#daftar`, 4 tahap)

1. **Pilih produk.** Daily, GoalSaver, BizGiro, Vault. Pilihan selain Daily otomatis membuat **paket Daily + produk** (catatan `#bundleNote`).
2. **Data diri dan parameter.**
   - Dasar: Nama (sesuai e-KTP), NIK 16 digit, No. HP, Email, Pekerjaan, Alamat, Tujuan pembukaan rekening, Sumber dana.
   - GoalSaver: Nama target dan Nominal target.
   - BizGiro: Nama usaha, NPWP (15/16 digit), NIB/SKU.
   - Vault: Rencana penempatan (≥ Rp1.000.000), Tenor, ARO/Non-ARO, Sumber dana penempatan (Debit Daily / Setor Tunai Teller).
   - Tombol "Isi Data Contoh Otomatis".
3. **e-KYC simulasi.** Pratinjau e-KTP, pindai wajah + OCR 1,5 detik.
4. **PIN dan persetujuan.** PIN 6 digit (dua kali), persetujuan RIPLAY, UU PDP, dan pernyataan kebenaran data/sumber dana (APU-PPT). Hasil: nasabah dan rekening dibuat dengan **saldo Rp0**, status `Menunggu`, sesi nasabah otomatis aktif, layar Selamat Datang menampilkan nomor rekening (`8801` + 7 digit) dan langkah berikutnya ("Datang ke Customer Service untuk aktivasi").

**Nasabah yang sudah login** (Tambah Rekening Lain): data identitas terkunci, PIN harus sama dengan PIN yang ada, rekening baru langsung `Aktif` bila nasabah sudah `Aktif` (saldo tetap Rp0).

### 7.3. Reset wizard

Semua pemicu "Buka Rekening" (`[data-open-account]`, tombol nav, CTA beranda) **selalu memanggil `OnboardingWizard.start({force:true})`** yang mengembalikan form ke Langkah 1, **meski hash sudah `#daftar`** atau layar Selamat Datang sedang tampil.

### 7.4. Akun demo

`Masuk dengan Akun Demo (Raka Pratama)` tetap tersedia dan terpisah dari registrasi. Raka berstatus `Aktif`, siap pakai (data seed §18). "Reset Demo" mengembalikan **hanya data Raka** ke seed (data nasabah lain tidak terhapus).

---

## 8. Portal Pegawai / Admin (`#admin`)

### 8.1. Login petugas

Passcode simulasi **`CHEEKO2026`**. Petunjuk kecil tampil di layar login: "Passcode petugas simulasi: CHEEKO2026". Setelah login, pilih peran aktif. Salah passcode 3x → kunci perangkat 60 detik. Sesi idle 15 menit.

### 8.2. Panel per peran

| Tab (`#atab-*`) | Peran | Fungsi |
|---|---|---|
| `customers` | CS | Daftar nasabah + status, cari, filter. Tombol **Setujui/Aktifkan**, **Tolak** (wajib alasan), **Blokir/Buka Blokir** (wajib alasan). Detail nasabah (data CDD, e-KYC, rekening) |
| `complaints` | CS | Antrian pengaduan dari `#legal`. Status `Baru → Diproses → Selesai` dengan jawaban CS |
| `teller` | Teller | **Loket Setor Tunai**: cari rekening, tampil pemilik + status, nominal, sumber dana, penyetor. Hanya nasabah `Aktif`. Cetak bukti setoran (e-Receipt). Setoran ke Vault = penempatan awal |
| `agents` | DBO | Monitor kas dan float 4 agen Teman Cheeko, status kas, transaksi token berjalan |
| `timemachine` | DBO | Tanggal simulasi, `+1 Hari`, `+1 Bulan (Tutup Buku)`, `+1 Tahun`, ringkasan hasil proses |
| `credit` | Analis 1, Analis 2 | Workbench kredit (§11.4) |
| `audit` | Semua | Tabel `Waktu Simulasi │ Peran Petugas │ Aksi │ Target │ Rincian`, filter peran dan cari |
| `backup` | DBO | **Export JSON**, **Import/Restore JSON** (pratinjau dan validasi), **Reset Pabrik** (ketik `RESET`) |

### 8.3. Audit log

Setiap aksi mengubah data tercatat: ganti peran, aktivasi/tolak/blokir, setor tunai, rekomendasi, reviu, pencairan, `TimeMachine`, backup/restore/reset, serta aksi nasabah penting (registrasi, transaksi, pengajuan kredit, ganti PIN, login). Peran `Nasabah` dan `Sistem` ikut dicatat pada kolom Peran. Log bersifat **append-only** (tidak ada tombol hapus).

---

## 9. Kontrol Waktu Simulasi (`TimeMachine`)

`db.sim.date` (format `YYYY-MM-DD`) dimulai dari tanggal nyata saat database dibuat. Seluruh mutasi, jatuh tempo, limit harian, dan statement memakai tanggal ini. Waktu jam (HH:MM:SS) memakai jam nyata agar urutan mutasi tetap jelas.

| Tombol | Perilaku |
|---|---|
| `+1 Hari` | Maju 1 hari |
| `+1 Bulan (Tutup Buku)` | Maju hari demi hari sampai tanggal 1 bulan berikutnya (jika hari ini tanggal 1, sampai tanggal 1 bulan depan) |
| `+1 Tahun` | Maju ke tanggal yang sama tahun depan |

**Proses harian** (setiap hari yang dilewati): akrual bunga, akumulasi saldo rata-rata BizGiro, jatuh tempo Vault (bayar bunga neto, ARO/Non-ARO), cicilan jatuh tempo dan akrual denda, kedaluwarsa token agen (refund tarik tunai), reset limit transfer harian, reset kas/float agen.
**Proses akhir bulan** (saat melewati pergantian bulan): kredit bunga bertingkat + jasa giro dengan PPh 20% bersyarat, biaya admin BizGiro, notifikasi ringkasan.

Setelah proses, panel menampilkan ringkasan: jumlah bunga dikreditkan, pajak dipotong, biaya admin, Vault jatuh tempo, cicilan jatuh tempo, denda terakumulasi. Semua tercatat di audit (`Peran = Sistem` atau DBO).

---

## 10. Layanan Agen "Teman Cheeko" (adaptasi BRILink / Laku Pandai)

Tab `agent` di `#lantam`, hanya untuk Daily/BizGiro `Aktif` (GoalSaver terkunci).

### 10.1. Layanan

| Layanan | Biaya | Batas | Alur |
|---|---|---|---|
| **Tarik Tunai Tanpa Kartu** | Rp2.000 | Rp50.000 – Rp2.500.000 | PIN → saldo + biaya **ditahan (didebit)** → Kode Token 6 Digit + QR (berlaku 15 menit) → `[Simulasi Agen] Tunaikan Token` → e-Receipt |
| **Setor Tunai Agen** | Rp1.500 | Rp50.000 – Rp5.000.000 | PIN → Kode Token 6 Digit + QR (15 menit) → `[Simulasi Agen] Terima Tunai` → saldo bertambah nominal, biaya didebit → e-Receipt |

Token kedaluwarsa (15 menit waktu nyata, atau `simDate` bergeser) → Tarik Tunai otomatis **direfund penuh** (nominal + biaya). Struk e-Receipt menampilkan **saldo sebelum dan sesudah**. QR berupa **QR simulasi** (tidak dapat dipindai) dengan keterangan itu.

### 10.2. Direktori agen

| ID | Gerai | Jarak | Kas awal | Float awal |
|---|---|---|---|---|
| `AG-01` | Warung Mbak Sri – Bukit Besar | 350 m | Rp5.000.000 | Rp8.000.000 |
| `AG-02` | Kantin Kampus Polsri | 900 m | Rp3.000.000 | Rp4.000.000 |
| `AG-03` | Kedai Kopi Abusamah | 1,4 km | Rp1.500.000 | Rp3.000.000 |
| `AG-04` | Toko Kelontong Sejahtera | 2,1 km | Rp800.000 | Rp2.000.000 |

**Status kas:** `Kas Tersedia` (≥ Rp2.000.000), `Kas Terbatas` (Rp500.000 – < Rp2.000.000), `Kas Kosong` (< Rp500.000). Tarik tunai butuh `kas ≥ nominal`. Setor tunai butuh `float ≥ nominal`. Tarik: `kas −= nominal`, `float += nominal`. Setor: `kas += nominal`, `float −= nominal`. Kas dan float kembali ke nilai awal setiap pergantian hari simulasi (replenishment bank).

Ajakan bermitra: kartu "Punya warung? Jadilah Teman Cheeko" dengan tombol `Buka Cheeko BizGiro →` (`data-open-account="bizgiro"`).

---

## 11. Kredit

### 11.1. Produk

| Parameter | **Cheeko FlexiCash** (konsumtif) | **Cheeko GrowUMKM** (produktif) |
|---|---|---|
| Plafon | Rp1.000.000 – Rp50.000.000 | Rp5.000.000 – Rp100.000.000 |
| Tenor | 3, 6, 12, 24 bulan | 6, 12, 24, 36 bulan |
| Bunga | **1,25% flat/bulan** | **0,75% flat/bulan** |
| Provisi | **1%** dari plafon | **0,5%** dari plafon |
| Agunan | Tidak wajib | **Wajib bila plafon > Rp25.000.000** |
| Dana cair | Plafon − provisi → Daily | Plafon − provisi → Daily |

Angsuran flat: `round(plafon/tenor + plafon × bunga_bulanan)`. Contoh FlexiCash Rp10.000.000, 12 bulan: Rp958.333/bulan, provisi Rp100.000, dana cair Rp9.900.000.

### 11.2. Formulir Pengajuan 6C (`#kredit`)

Gerbang: hanya nasabah login `Aktif`. Pengunjung melihat `#creditGate` dengan tombol Masuk/Buka Rekening.

| 6C | Isian formulir |
|---|---|
| **Condition** | Tujuan kredit (pilihan + uraian), plafon, tenor, pekerjaan/usaha, nama tempat kerja/usaha, lama bekerja/berusaha (bulan) |
| **Capacity** | Penghasilan bulanan, pengeluaran rutin bulanan, kewajiban cicilan lain per bulan |
| **Capital** | Modal / aset lancar (nilai) |
| **Collateral** | Jenis agunan (BPKB Kendaraan, Sertifikat Tanah/Bangunan, Sertifikat Apartemen/SHMSRS, Deposito Cheeko Vault atau bank lain, Emas/Logam Mulia, Persediaan Usaha, Mesin/Peralatan Usaha, Alat Berat/Kendaraan Operasional, Piutang Usaha, Tidak Ada), taksiran nilai. **Wajib untuk GrowUMKM > Rp25 juta** |
| **Character** | Riwayat kredit (Belum pernah, Lancar, Pernah menunggak < 30 hari, Pernah macet) |
| **Constraint** | Kendala usaha/pekerjaan (teks bebas) |

Khusus GrowUMKM: Nama Usaha/Brand. Tombol `Isi Data Contoh (Demo)`. Satu pengajuan terbuka per nasabah. Hasil submit: tiket `CK-XXXX`.

### 11.3. Alur status pengajuan

| Status | Pemicu | Siapa |
|---|---|---|
| `Diajukan` | Nasabah submit (atau kirim ulang) | Nasabah |
| `Perlu Informasi Tambahan` | Rekomendasi Analis 1 | Analis 1 |
| `Menunggu Reviu Analis 2` | Rekomendasi `Layak Dipertimbangkan` atau `Belum Layak` | Analis 1 |
| `Disetujui` | Reviu setuju (hanya jika rekomendasi `Layak Dipertimbangkan`) | Analis 2 |
| `Ditolak` | Reviu menolak | Analis 2 |
| `Dicairkan` | Pencairan | Analis 2 |

Analis 2 juga bisa **Kembalikan ke Analis 1** (status kembali `Diajukan`, dengan catatan). Pada `Perlu Informasi Tambahan`, nasabah melihat catatan di tab `loan` dan menekan `Lengkapi Data` (membuka `#kredit` terisi dari pengajuan, kirim ulang).

### 11.4. Workbench Analis Kredit (`#admin` → `credit`)

Dilarang persetujuan instan. Panel detail memuat:

1. **Ringkasan 6C** (enam kartu).
2. **Kalkulator otomatis:**
   - `Penghasilan Bersih = Penghasilan − Pengeluaran rutin`
   - `Angsuran Baru/Bulan` (rumus §11.1)
   - **DSR** = `(Angsuran Baru + Cicilan Lain) ÷ (Penghasilan − Pengeluaran) × 100%`, batas sehat **≤ 35%**. Jika penyebut ≤ 0 → DSR tidak terhingga, otomatis tidak sehat.
   - Provisi dan dana cair bersih.
   - Rasio agunan = taksiran ÷ plafon (informasi, tanda peringatan bila < 100%).
3. **Checklist dokumen** (centang manual): e-KTP, Bukti Penghasilan/Mutasi Rekening, NIB/SKU (GrowUMKM), Dokumen Agunan (jika wajib atau diisi).
4. **Catatan Wawancara & Risiko** (teks).
5. **Tiga Rekomendasi Awal** (pilih satu): `Layak Dipertimbangkan`, `Perlu Informasi Tambahan`, `Belum Layak`. Pilihan `Layak Dipertimbangkan` **dikunci** sampai: semua dokumen wajib tercentang, DSR ≤ 35%, catatan ≥ 20 karakter, agunan terisi bila wajib. Alasan penguncian ditampilkan.
6. **Panel Analis 2:** catatan reviu, tombol `Setujui`, `Tolak`, `Kembalikan ke Analis 1`, lalu `Cairkan Dana ke Cheeko Daily`. Tombol Cairkan **hanya aktif** bila rekomendasi `Layak Dipertimbangkan` dan status `Disetujui`, serta Daily nasabah `Aktif`.

### 11.5. Pencairan, jadwal cicilan, dan denda

Pencairan: Daily dikredit `plafon − provisi` (satu mutasi `kredit-cair`, rincian menampilkan provisi). Jadwal dibuat: jatuh tempo ke-1 = tanggal cair + 1 bulan (tanggal sama, dijepit ke akhir bulan), seterusnya tiap bulan.

Di `#lantam` tab `loan` nasabah melihat: jadwal angsuran, sisa pokok dan total tagihan, **denda keterlambatan 0,2% per hari × angsuran tertunggak** (dihitung dari `simDate − jatuh tempo`, tidak dibatasi pada simulasi), dan tombol **Bayar Cicilan** (bayar angsuran tertunggak tertua + denda, verifikasi PIN, sumber Daily/BizGiro). Angsuran terakhir lunas → status pinjaman `Lunas`.

---

## 12. Keamanan Sesi dan Perangkat

| Fitur | Aturan |
|---|---|
| Sesi idle | **15 menit** tanpa interaksi (waktu nyata) → logout otomatis. Timer sesi di header dashboard (`#sessionTimer`, `#adminSessionTimer`). Peringatan 60 detik sebelum habis (`#idleModal`, tombol "Tetap Masuk") |
| Logout | Mengakhiri sesi **tanpa menghapus data** |
| Kunci perangkat | 3x gagal berturut-turut (PIN login, PIN transaksi, PIN lama saat Ganti PIN, passcode admin) → semua input PIN/passcode terkunci **60 detik**, banner hitung mundur. Berhasil sekali → penghitung reset |
| Ganti PIN | Tab `security` di `#lantam`: PIN lama, PIN baru 2x, PIN baru ≠ PIN lama, bukan angka kembar/berurutan |
| Anti klik ganda | Lihat §6.2 |

---

## 13. Halaman Hukum & Legalitas (`#legal`)

Empat tab. Konten disederhanakan untuk simulasi akademik dan memuat catatan bahwa bukan nasihat hukum.

| Tab | Isi minimal |
|---|---|
| **Syarat & Ketentuan** | Definisi, pembukaan rekening dan e-KYC, status akun, biaya dan limit, keamanan PIN, transaksi dan idempotensi, pajak bunga, kredit, penutupan rekening, perubahan ketentuan, hukum yang berlaku |
| **Kebijakan Privasi (UU PDP No. 27/2022)** | Data yang diproses, dasar dan tujuan, hak subjek data (akses, koreksi, penghapusan, penarikan persetujuan), penyimpanan lokal pada perangkat, retensi, keamanan |
| **Kepatuhan Regulasi** | **UU P2SK No. 4/2023**; **POJK No. 8/2023** (penerapan program APU, PPT, dan PPPSPM di sektor jasa keuangan: CDD, sumber dana); **POJK No. 22/2023** (pelindungan konsumen dan masyarakat di sektor jasa keuangan); **UU No. 24/2004 tentang LPS**; UU HPP dan PP No. 131/2000 (pajak bunga); ketentuan BI tentang BI-FAST dan QRIS; ketentuan OJK tentang layanan keuangan tanpa kantor (Laku Pandai) |
| **Hubungi Kami & Pengaduan (Lantam Care)** | Kontak (telepon 1500-824, email), jam layanan 24/7, alur pengaduan, **formulir pengaduan** yang membuat tiket `PGD-XXXX` untuk CS |

---

## 14. Cetak e-Statement

| Elemen wajib di lembar cetak | Sumber |
|---|---|
| **Nama Nasabah** | `customer.name` |
| **Nomor Rekening** | rekening yang dipilih |
| **Status Akun** | `customer.status` |
| **Tanggal Simulasi** | `db.sim.date` |
| **Saldo Akhir** | `account.balance` pada tanggal simulasi |
| Tabel mutasi | Sesuai filter aktif (Semua / Uang Masuk / Uang Keluar), kolom: Tanggal, Keterangan, Masuk, Keluar, Saldo |

**Tidak boleh ada halaman kosong.** Tombol `Cetak / Unduh e-Statement` dan **`Ctrl+P`** (event `beforeprint`) menghasilkan lembar yang sama. Mekanisme teknis di `SKILL.md` §12.

---

## 15. Cheeko AI Advisor (basis pengetahuan v3)

Tetap offline (intent + kata kunci), floating widget, Kartu Pintasan Aksi, 4 pill cepat. Topik **baru atau diperbarui**:

| Intent | Isi jawaban |
|---|---|
| `umkm` | BizGiro (saldo mengendap Rp100.000, admin Rp15.000 gratis jika rata-rata ≥ Rp10 juta, jasa giro 1,5% untuk ≥ Rp5 juta, limit Rp100 juta/hari), GrowUMKM (0,75% flat, provisi 0,5%) |
| `mahasiswa` | Daily (Rp0 saldo awal, mengendap Rp20.000, bunga tier) dan GoalSaver (4,0%, terkunci) |
| `deposito` | Vault tenor 1/3/6/12 bulan, 4,25–5,00%, ARO/Non-ARO, penalti, pajak |
| `pajak` | PPh Final 20% jika portofolio > Rp7,5 juta |
| `kta` | FlexiCash 1,25% flat, provisi 1%, contoh angsuran |
| `kredit6c` | Penjelasan 6C, DSR ≤ 35%, alur Analis 1 dan 2 |
| `cicilan` | Jadwal, denda 0,2%/hari, cara bayar |
| `limit` | Limit transfer harian Daily/BizGiro, QRIS maks Rp10 juta |
| `agen` | Teman Cheeko: tarik/setor tunai, token 15 menit, biaya |
| `status` | Arti `Menunggu`, `Aktif`, `Diblokir`, langkah aktivasi |
| `pin` | Ganti PIN, kunci perangkat 60 detik, sesi idle 15 menit |
| `legal` | UU P2SK, POJK 8/2023, POJK 22/2023, UU PDP, LPS, pengaduan |
| `lokasi`, `keamanan`, `daftar`, `transfer`, `kartu`, `care`, `bunga` | Diperbarui sesuai parameter v3 (BI-FAST Rp2.500, bunga baru) |

Daftar kata kunci dan aksi pintasan: `SKILL.md` §11.

---

## 16. Rangkuman Layanan Sesi

Tombol **`Rangkuman Layanan Sesi`** (`[data-open-summary]`) tersedia di header (utilitas), dashboard Lantam, `#admin`, dan footer. Modal `#summaryModal` memuat, dihitung dari audit log dan ledger sejak **Mulai Sesi** (`db.roleplay.startedAt`):

| Bagian | Isi |
|---|---|
| Durasi | Waktu nyata sejak sesi dimulai, tanggal simulasi awal → sekarang |
| Per peran | Jumlah aksi per peran (6 peran + Sistem) dan daftar aksi utama |
| Nasabah | Jumlah registrasi, aktivasi, tolak, blokir |
| Transaksi | Jumlah dan nominal per jenis (setor teller, transfer, BI-FAST, QRIS, tagihan, top-up, agen) |
| Kredit | Pengajuan per status, total pencairan, total provisi, total cicilan, total denda |
| Bunga dan pajak | Total bunga bruto, pajak 20%, neto, biaya admin BizGiro |
| Pengaduan | Jumlah per status |
| Catatan | Kolom teks bebas fasilitator (tidak disimpan) |

Tombol `Cetak Rangkuman` memakai mekanisme cetak (`data-print="summary"`).

---

## 17. Skenario Role Play 25–30 Menit (acuan fasilitator)

| Menit | Segmen | Peran aktif | Halaman | Hasil yang diharapkan |
|---|---|---|---|---|
| 0–2 | Pembukaan, `Reset Pabrik`, pembagian peran | DBO, fasilitator | `#admin` | Data bersih, `simDate` awal tercatat |
| 2–7 | Registrasi + e-KYC, lalu verifikasi dan aktivasi | Nasabah → CS | `#daftar` → `#admin` | Status `Menunggu` → `Aktif` |
| 7–10 | Setor tunai Rp5.000.000 | Teller | `#admin` | Saldo Daily Rp5.000.000, bukti setoran |
| 10–14 | Transfer, QRIS, Teman Cheeko, Vault dari Daily | Nasabah, DBO (pendamping) | `#lantam` | Limit bar berkurang, e-Receipt, token agen |
| 14–18 | Pengajuan kredit 6C (FlexiCash atau GrowUMKM) | Nasabah | `#kredit` | Tiket `CK-XXXX` |
| 18–22 | Analisis 6C, DSR, rekomendasi | Analis Kredit 1 | `#admin` | Rekomendasi tersimpan |
| 22–25 | Reviu, setujui, cairkan | Analis Kredit 2 | `#admin` | Dana cair (plafon − provisi), jadwal cicilan |
| 25–28 | `+1 Bulan (Tutup Buku)`, bayar cicilan | DBO, Nasabah | `#admin`, `#lantam` | Bunga, pajak, admin, jatuh tempo; cicilan dibayar |
| 28–30 | Rangkuman Layanan Sesi dan refleksi | Semua | modal | Rangkuman dicetak |

Cadangan waktu: segmen mana pun bisa dipersingkat dengan tombol "Isi Data Contoh".

---

## 18. Data Seed

### 18.1. Nasabah demo `Raka Pratama` (`cst-demo`)

| Atribut | Nilai |
|---|---|
| Status | `Aktif` |
| NIK / HP / Email | `1671032008020004` / `081234567890` / `raka.pratama@example.com` |
| PIN | `123456` |
| Daily | No. `88012026001`, saldo **Rp2.500.000** |
| GoalSaver | No. `88012026002`, saldo **Rp750.000**, target "Dana Darurat" **Rp3.000.000** |
| Mutasi awal (3) | Kiriman Ibu Ratna +Rp1.500.000 (3 hari lalu), QRIS Kantin Politeknik Negeri Sriwijaya −Rp28.000 (2 hari lalu), Setoran rutin GoalSaver +Rp250.000 (1 hari lalu) |
| Notifikasi (3) | Sambutan Lantam, tips keamanan, info limit harian |

### 18.2. Nasabah rekan `Dinda Maharani` (`cst-dinda`)

Status `Aktif`, Daily `88012026045`, saldo Rp1.200.000, PIN `654321`. Dipakai sebagai penerima transfer sesama Cheeko dan kontak favorit nyata.

### 18.3. Lainnya

4 agen Teman Cheeko (§10.2). Kontak favorit transfer: Dinda Maharani (Cheeko Bank, `88012026045`), Bayu Saputra (BCA `7301928465`), Ibu Ratna (Mandiri `1130024681357`). Merchant QRIS: Kantin Politeknik Negeri Sriwijaya, Kopi Kenangan Palembang, Gramedia.

---

## 19. Kriteria Penerimaan

1. 8 rute berpindah tanpa reload, tombol Back berfungsi, `aria-current` benar.
2. Registrasi menghasilkan saldo Rp0 dan status `Menunggu`. Transaksi keluar ditolak dengan pesan jelas.
3. CS mengaktifkan, Teller menyetor, saldo bertambah tepat sekali (klik ganda tidak menggandakan).
4. Semua angka di `SKILL.md` §13 (vektor uji) cocok persis.
5. Kartu saldo mengikuti `#sourceSelect` dan klik kartu rekening. Total portofolio dan bar sisa limit benar.
6. GoalSaver menolak QRIS/Tagihan/Top-Up/Tarik Tunai/Transfer, hanya menerima Pindah Buku ke Daily.
7. Tidak ada saldo negatif dalam skenario apa pun (uji `+1 Tahun` dengan saldo kecil dan BizGiro).
8. `TimeMachine` menghasilkan bunga, PPh 20% bersyarat, biaya admin, jatuh tempo Vault (ARO/Non-ARO), cicilan jatuh tempo, dan denda.
9. Workbench menolak `Layak Dipertimbangkan` bila syarat belum terpenuhi. Pencairan hanya oleh Analis 2.
10. Token Teman Cheeko 15 menit, refund otomatis, e-Receipt dengan saldo sebelum/sesudah.
11. Idle 15 menit, kunci 60 detik, Ganti PIN berfungsi.
12. `Ctrl+P` dan tombol cetak menghasilkan e-Statement lengkap tanpa halaman kosong.
13. "Buka Rekening" mereset wizard ke Langkah 1 dari kondisi apa pun.
14. Export → Reset Pabrik → Import mengembalikan data yang sama.
15. Rangkuman Layanan Sesi menampilkan angka yang konsisten dengan audit log.
16. Tidak ada `Lorem Ipsum`, tidak ada `<img>` eksternal, tidak ada tautan Google Form, nama nasabah konsisten di semua tampilan.
17. Responsif 375px, 768px, 1280px+. `prefers-reduced-motion` dihormati. Kontras WCAG AA.

---

## 20. Di Luar Lingkup

Backend, autentikasi sungguhan, kriptografi PIN (disimpan teks biasa di `localStorage` hanya untuk simulasi dan ditandai di UI), integrasi BI-FAST/QRIS sungguhan, pelunasan dipercepat kredit, restrukturisasi kredit, multi-mata uang, notifikasi push/SMS, multi-perangkat.
