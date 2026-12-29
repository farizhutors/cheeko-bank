# DESIGN v3 — Cheeko Bank

Dokumen ini memperluas `DESIGN.md` v2. **Palet, tipografi, gaya visual Beranda, dan aturan anti-slop tidak berubah.** Yang ditambahkan: komponen untuk operasional (portal pegawai, status, tabel, workbench, token, cetak) dan aturan agar semua halaman setara dengan Beranda.

Kontrak ID/DOM ada di `SKILL.md` §7. Daftar kelas CSS wajib ada di bagian 12 dokumen ini.

---

## 1. Arah Desain (dipertahankan)

Neobank modern untuk Gen Z dan UMKM Indonesia. Hangat, jelas, lincah, tetap kredibel untuk urusan uang. Momen yang diingat tetap **kartu debit 3D yang melayang dan mengikuti kursor** di Beranda. Maskot hamster menandai fungsi (logo, roda, empty state), bukan hiasan acak.

**Prinsip v3:** bank yang dipakai bersama-sama di depan kelas. Setiap peran harus tahu dalam 2 detik: *siapa saya sekarang, apa status nasabah, apa tindakan berikutnya.* Karena itu status, peran, dan tombol aksi utama selalu memakai komponen yang konsisten.

---

## 2. Token Warna 60-30-10 (dipertahankan, kontras WCAG AA)

| Token CSS | Hex | Peran |
|---|---|---|
| `--flamingo` | `#FAC7E1` | 60% dominan: hero, highlight, chip |
| `--flamingo-soft` | `#FFE6F2` | turunan 60%: latar lembut |
| `--blush` | `#FFF9FC` | 60%: latar halaman |
| `--white` | `#FFFFFF` | 60%: kartu, tabel, formulir |
| `--plum` | `#A5467C` | 30%: identitas, ikon |
| `--plum-deep` | `#6E254F` | 30%: ujung gradasi, teks di atas terang |
| `--ink` | `#3A1229` | 30%: teks utama, header gelap (bukan `#000`) |
| `--electric` | `#004AFD` | 10%: CTA pil, indikator aktif, badge, garis oval |
| `--electric-deep` | `#0037C4` | hover CTA, tautan di atas terang |
| `--grad-brand` | `linear-gradient(135deg, #A5467C 0%, #6E254F 100%)` | kartu saldo, kartu debit |
| `--grad-night` | `linear-gradient(150deg, #4B1736 0%, #3A1229 100%)` | Vault, kartu gelap |

### 2.1. Token semantik status (baru, tanpa hue baru di luar palet netral + hijau/merah fungsional yang sudah ada di v2)

| Token | Latar | Teks | Dipakai untuk |
|---|---|---|---|
| `--st-aktif` | `#DDF6EA` | `#0B6B42` | Status `Aktif`, `Disetujui`, `Lunas`, `Kas Tersedia` |
| `--st-menunggu` | `#FFE6F2` | `#6E254F` | Status `Menunggu`, `Diajukan`, `Kas Terbatas` |
| `--st-blokir` | `#FBE4E2` | `#B3261E` | Status `Diblokir`, `Ditolak`, `Kas Kosong`, `Menunggak` |
| `--st-info` | `rgba(0,74,253,.10)` | `#0037C4` | `Menunggu Reviu`, `Dalam Proses`, token aktif |
| `--st-neutral` | `rgba(58,18,41,.08)` | `#3A1229` | `Selesai`, `Kedaluwarsa`, `Dibatalkan` |

Status **tidak boleh hanya warna**: selalu ada teks dan titik/ikon bentuk berbeda (bulat, jam, silang).

### 2.2. Warna peran petugas

Peran dibedakan dengan bentuk ikon huruf + variasi palet yang sudah ada (bukan hue baru):

| Peran | Chip |
|---|---|
| Customer Service | latar `--plum`, teks putih |
| Teller | latar `--electric`, teks putih |
| Digital Banking Officer | latar `--ink`, teks `--flamingo` |
| Analis Kredit 1 | latar `--plum-deep`, teks putih |
| Analis Kredit 2 | latar `--flamingo`, teks `--ink`, garis bawah `--electric` |
| Nasabah | latar putih, teks `--plum-deep` |
| Sistem | latar `--st-neutral` |

---

## 3. Tipografi (dipertahankan)

| Peran | Font | Bobot |
|---|---|---|
| Heading, nominal, angka metrik, kode token | Plus Jakarta Sans | 600, 700, 800 |
| Isi, label, formulir, tabel | Inter | 400, 500, 600 |

- `font-variant-numeric: tabular-nums` pada **semua** nominal Rupiah, tanggal, nomor rekening, kode token, kolom tabel angka.
- Skala ±1,25. Panjang baris isi maks 68ch. Heading rata kiri, sentence case, tanpa label kapital ber-tracking.
- Tombol memakai kata kerja spesifik. Tabel memakai `<th scope>`.
- **Baru:** kode token 6 digit memakai `letter-spacing: .3em`, ukuran 2,4–3rem, `tabular-nums`.

---

## 4. Tata Letak Lintas Halaman

### 4.1. Aturan penyetaraan dengan Beranda

Semua halaman publik (`#profil`, `#simpanan`, `#kredit`, `#legal`) dan `#admin` mengikuti pola Beranda:

1. **Kepala halaman** bermesh: latar `--flamingo` + radial mesh (sama dengan `.page-head` v2), judul besar, `lead` ≤ 62ch.
2. **Bagian** dengan ritme `section` yang sama (padding vertikal `clamp(56px, 8vw, 104px)`), judul bagian + satu kalimat pengantar.
3. **Permukaan berlapis**: kartu putih/kaca dengan bayangan berwarna plum, **bukan** kotak berbingkai garis tipis. Garis hanya di tabel (pemisah baris lembut) dan fokus.
4. **Spotlight** kursor pada kartu produk, bento, dan kartu agen.
5. Radius: 32px (panel besar), 24px (kartu), 16px (sub-kartu), 12px (input).
6. Gerak: reveal bertahap hanya pada bento, stepper, dan kartu produk. Selebihnya respons aksi.

### 4.2. Per halaman

| Halaman | Yang ditambah v3 |
|---|---|
| `#beranda` | Metrik: `24/7`, `Rp0 Admin Daily`, `Rp2.500 BI-FAST flat`, `s.d. Rp2 M Dijamin LPS`. Teaser **Teman Cheeko** (kartu gelap `--grad-night` dengan ilustrasi warung SVG dan tombol ke Lantam). Produk menampilkan bunga baru |
| `#profil` | Bagian "Siapa yang melayani Anda": 6 kartu peran (chip peran + tugas). Bento dan Roda Putar tetap |
| `#simpanan` | 4 kartu produk varian warna + **Matriks Perbandingan** (4.3) + kalkulator Vault dengan kolom "Saldo simpanan lain" dan baris dasar pajak |
| `#kredit` | 2 kartu produk, kalkulator dengan baris provisi dan dana cair, `#creditGate`, formulir 6C bergrup (6 kelompok), pelacak status (timeline) |
| `#daftar` | Wizard tetap. Langkah 1 menampilkan catatan paket (`#bundleNote`). Layar Selamat Datang menampilkan chip status `Menunggu` dan langkah berikutnya |
| `#lantam` | Login nasabah, kartu saldo dinamis, 9 tab, banner status |
| `#admin` | Layout operasional (4.4) |
| `#legal` | Tab vertikal (desktop) / horizontal gulir (mobile), teks nyaman dibaca (4.5) |

### 4.3. Matriks Perbandingan 4 Produk

- Tabel 5 kolom (label + 4 produk) dengan `position: sticky` pada kolom label dan header.
- Header kolom memakai gradasi varian produk (Daily putih, GoalSaver flamingo, BizGiro `--grad-brand`, Vault `--grad-night`) dengan teks kontras.
- Baris bergantian latar sangat lembut, sel angka rata kiri-tengah dengan `tabular-nums`. Sel penting (bunga, limit) bold.
- Di bawah 768px: tabel gulir horizontal di dalam `.table-wrap`, kolom label tetap sticky. Alternatif tidak diperlukan.

### 4.4. Layout `#admin`

```
Layar login:   kartu kaca tengah (maks 440px), maskot, passcode, pilih peran awal,
               petunjuk kecil di bawah input
Setelah login: 
  ┌──────────────────────────────────────────────────────────────┐
  │ Header petugas: chip peran + #roleSelect │ simDate │ timer │ ⏻ │
  ├───────────────┬──────────────────────────────────────────────┤
  │ Tab samping   │ Panel aktif                                  │
  │ (sesuai peran)│                                              │
  └───────────────┴──────────────────────────────────────────────┘
```
- Desktop ≥1100px: tab di kolom kiri (lebar 240px, kaca). Tablet/mobile: tab menjadi baris gulir horizontal di atas panel.
- Header petugas lengket (sticky) di bawah header situs dan menampilkan **tanggal simulasi** sebagai pil besar (`#adminSimDate`) karena paling sering dirujuk.
- Tabel data: baris 56px, pemisah `rgba(58,18,41,.08)`, header gelap `--ink` dengan teks putih, aksi baris berupa pil kecil (min 44px target sentuh).
- Banner izin: bila peran tidak berhak, tab tidak dirender. Jika peran berganti saat tab aktif tidak diizinkan, pindah ke tab pertama yang diizinkan.

### 4.5. Layout `#legal`

- Kolom teks maks 68ch, heading bernomor pasal (nomor di sini sah karena memang berurutan).
- Kartu ringkasan di atas tiap tab: "Intisari" (3 butir) dengan latar `--flamingo-soft`.
- Daftar regulasi sebagai kartu: nama regulasi (heading), cakupan (1 kalimat), kaitan dengan fitur Cheeko (1 kalimat).
- Catatan kaki wajib: "Konten disederhanakan untuk simulasi akademik dan bukan nasihat hukum."

---

## 5. Komponen Baru

### 5.1. Kartu saldo dinamis (`#mainCard`)

Berisi, dari atas ke bawah:
1. Baris label: nama produk, nomor rekening, `status-chip` (di atas gradien: chip terbalik putih).
2. Tombol sembunyikan saldo (`aria-pressed`).
3. Saldo rekening terpilih (besar, `tabular-nums`).
4. **Total Portofolio Gabungan**: pil kaca "Total portofolio Rp X" dengan ikon info dan teks pajak ("di atas Rp7,5 jt, bunga kena PPh Final 20%") bila relevan.
5. **Bar Sisa Limit Transfer Harian** (`.limit-bar`): trek 10px, isi `--flamingo` di atas gradien (kontras diperiksa), label kiri "Terpakai Rp X", kanan "Sisa Rp Y dari Rp Z". Untuk produk tanpa limit: teks "Tidak berlaku untuk rekening ini".
6. Perubahan rekening memicu animasi singkat (saldo menghitung ke nilai baru 400ms, kartu `translateY` 6px dan kembali). Dengan `prefers-reduced-motion`: tukar langsung.

Kartu rekening lain (`.acct`) adalah tombol (fokus terlihat). Rekening terpilih ditandai ring `--electric` 3px dan chip "Dipilih".

### 5.2. Chip status dan peran

- `.status-chip` (pil 28px): titik 8px + teks. Varian `.is-aktif`, `.is-menunggu`, `.is-blokir`, `.is-info`, `.is-neutral`. Titik `Menunggu` berdenyut pelan (dimatikan saat reduced-motion).
- `.role-chip` (pil): huruf awal dalam lingkaran + nama peran, varian warna sesuai 2.2.
- Banner status `#statusBanner`: pita lebar di atas dashboard, ikon + judul + 1 kalimat tindakan. Varian `.is-menunggu` (flamingo-soft), `.is-blokir` (`--st-blokir`).

### 5.3. Varian warna produk (dipertahankan dan dibakukan)

`.p-daily` putih, `.p-goal` gradasi flamingo, `.p-biz` `--grad-brand`, `.p-vault` `--grad-night`, `.p-flexi` putih-ke-blush, `.p-grow` `--grad-brand`. Kartu gelap memakai fokus putih dan tombol utama dengan cincin putih (aturan v2).

### 5.4. Teman Cheeko

- `.agent-card`: kartu pilihan (radio visual) berisi nama gerai, jarak, `status-chip` kas, dua angka kecil (Kas, Float) dengan `tabular-nums`. Terpilih: cincin `--electric`. Kas Kosong: kartu redup + tidak dapat dipilih untuk Tarik Tunai.
- **Kartu token** `.token-card`: latar `--grad-night`, kode `.token-code` 6 digit besar berjarak, `.token-qr` (SVG 21×21 dibangkitkan dari kode, ada teks "QR simulasi, tidak dapat dipindai"), **hitung mundur** 15:00 (`.token-timer`) dengan bar menyusut, tombol `[Simulasi Agen]` bergaris putih, tombol `Batalkan Token`. Status kedaluwarsa: kartu redup, chip `Kedaluwarsa`.
- Ilustrasi warung: SVG inline (atap, meja, papan "Teman Cheeko"), nol `<img>`.

### 5.5. Tabel dan pemilih data

- `.data-table`: header `--ink`, teks putih, `position: sticky; top` di dalam wadah gulir. Baris hover `--flamingo-soft`. Kolom aksi rata kanan. Kolom angka `tabular-nums` rata kanan.
- `.table-tools`: bilah pencarian pil + filter `seg` (Semua, Menunggu, Aktif, Diblokir, Ditolak) di atas tabel.
- Kosong: `.empty-state` dengan maskot kecil dan satu kalimat arahan (bukan "Tidak ada data").

### 5.6. Timeline status pengajuan

`.timeline`: stepper vertikal 5 titik (`Diajukan → Analisis → Reviu → Disetujui → Dicairkan`). Titik selesai `--plum`, aktif `--electric` dengan cincin, berikutnya redup. Status `Ditolak` mengganti sisa titik dengan satu titik `--st-blokir`. Catatan analis tampil sebagai kutipan kecil di bawah titik terkait.

### 5.7. Workbench Analis Kredit

```
┌ Daftar kasus (kiri, 320px) ┬ Detail kasus (kanan) ───────────────────────┐
│ kartu kasus: tiket, nama,  │ 1. Ringkasan 6C: 6 kartu .c-tile (huruf C)  │
│ produk, plafon, status     │ 2. Strip hitung: Penghasilan bersih │ Angsuran│
│                            │    │ DSR gauge │ Provisi │ Dana cair        │
│                            │ 3. Checklist dokumen (.check-line)          │
│                            │ 4. Catatan wawancara & risiko               │
│                            │ 5. 3 kartu rekomendasi (.rec-card)          │
│                            │ 6. Panel Analis 2 (jika peran 2)            │
└────────────────────────────┴─────────────────────────────────────────────┘
```
- `.c-tile`: kartu kecil dengan huruf besar C di lingkaran plum, nama aspek, isian ringkas.
- `.dsr-gauge`: bar horizontal 0–100%, **penanda tegak di 35%** berlabel "Batas sehat 35%". Isi hijau-tint (`≤ 35%`) atau merah-tint (`> 35%`) dengan angka besar dan `status-chip`.
- `.rec-card` (3): radio visual. `Layak Dipertimbangkan` terkunci tampil redup dengan ikon gembok dan daftar syarat yang belum terpenuhi (`.rec-reason`).
- Tombol `Cairkan Dana ke Cheeko Daily` memakai CTA biru. Saat nonaktif, alasan ditulis di bawahnya, tidak hanya disabled.

### 5.8. TimeMachine

- Panel gelap `--grad-night`. Tanggal simulasi sangat besar (`clamp(2.4rem, 6vw, 4.5rem)`) dengan nama hari dan bulan (Intl `id-ID`).
- Tiga tombol besar `+1 Hari`, `+1 Bulan (Tutup Buku)`, `+1 Tahun` (pil putih dengan teks `--ink`, hover flamingo). Peringatan kecil: "Waktu tidak bisa mundur. Ekspor cadangan dulu jika perlu."
- Hasil proses: `.tm-result` kartu kaca berisi daftar angka (bunga bruto, pajak, admin, Vault jatuh tempo, cicilan jatuh tempo, denda). Animasi: nominal menghitung naik 600ms.
- Selama proses (loop hari): tombol disabled, spinner pada tombol aktif, pesan "Memproses N hari...".

### 5.9. Banner kunci perangkat dan modal idle

- `.lock-banner`: pita tetap di atas viewport (z-index tertinggi), latar `--ink`, teks `--flamingo`, ikon gembok, hitung mundur "Perangkat terkunci 47 detik". Input PIN/passcode mendapat `disabled` dan tampilan redup.
- `#idleModal`: modal kecil "Sesi akan berakhir dalam 60 detik" dengan hitung mundur dan tombol utama `Tetap Masuk`.
- `.session-timer` di header dashboard: pil kaca "Sesi 14:32" dengan ikon jam. Di bawah 2 menit berubah ke gaya `.is-warning` (latar `--flamingo`, teks `--ink`).

### 5.10. Modal baru

| Modal | Gaya |
|---|---|
| `#reasonModal` | Kecil, satu textarea berlabel, tombol `Batal` + `Konfirmasi` (konfirmasi memakai CTA biru, atau tombol merah-tint untuk Tolak/Blokir) |
| `#custDetailModal` | Dua kolom di desktop: data CDD dan e-KYC (kiri), rekening + status (kanan), aksi di footer |
| `#summaryModal` | Lebar 880px, grid kartu angka (4 kolom desktop, 2 mobile), tabel kecil per peran, tombol `Cetak Rangkuman` |
| `#idleModal` | Lihat 5.9 |

### 5.11. Formulir 6C

Enam kelompok `fieldset.c-group`, tiap kelompok berkepala huruf C di lingkaran plum + nama (Condition, Capacity, Capital, Collateral, Character, Constraint) dan 1 kalimat "Mengapa kami tanya ini". Kelompok Collateral menampilkan badge "Wajib" (`.req-badge`) dinamis untuk GrowUMKM > Rp25 juta. Estimasi angsuran, provisi, dan dana cair selalu terlihat di footer formulir (`.form-foot`).

---

## 6. Gerak dan Interaksi

Dipertahankan: kurva pegas `cubic-bezier(0.22, 1, 0.36, 1)`, kartu 3D (idle levitation, tilt, flip), spotlight, roda hamster, laser e-KYC dan QRIS, reveal bertahap, slider kustom, hitung naik metrik.

Ditambah:
- Perpindahan tab layanan: panel masuk `translateY(18px)` ke 0, 500ms.
- Pergantian rekening di kartu saldo: lihat 5.1.
- Bar limit: lebar menganimasikan 600ms dengan pegas.
- Kode token: setiap digit muncul bertahap 60ms.
- Timeline: titik aktif berdenyut pelan.
- `prefers-reduced-motion: reduce`: matikan tilt, levitasi, roda otomatis, denyut, reveal, hitung naik; semua konten tetap tampil dan fungsi tetap bekerja.

---

## 7. Cetak

Mekanisme: `body[data-print="statement|receipt|summary"]` + `display: none` pada seluruh anak langsung `body` selain lembar target. **Dilarang** memakai `visibility: hidden` (menyisakan ruang kosong dan menyebabkan halaman kosong).

| Lembar | Wadah | Isi |
|---|---|---|
| e-Statement | `#statementSheet` | Kop (logo SVG + "Cheeko Bank · e-Statement"), blok identitas (**Nama Nasabah, Nomor Rekening, Status Akun, Tanggal Simulasi, Saldo Akhir**), tabel mutasi, catatan kaki (LPS, disclaimer akademik) |
| e-Receipt | `#receiptModal` (dijadikan statis saat cetak) | Isi struk saja |
| Rangkuman | `#summaryModal` (statis saat cetak) | Isi rangkuman |

Aturan cetak: A4, margin 16mm, latar putih, teks `--ink` murni kontras, warna dipertahankan lewat `print-color-adjust: exact` hanya untuk chip status. Baris tabel `break-inside: avoid`. Tidak boleh ada elemen `position: fixed` yang tercetak (toast, FAB AI, banner, header).

---

## 8. Aturan Anti-Slop (wajib, dipertahankan + ditambah)

1. Tidak ada `Lorem Ipsum`. Tidak ada `<img>` dengan URL eksternal. Semua ilustrasi inline SVG (hamster, roda, kartu 3D, QRIS, e-KTP, warung Teman Cheeko, QR token).
2. Satu sumber kebenaran: nama nasabah, nomor rekening, status, tanggal simulasi dibaca dari `cheeko_v3_db`. Dilarang menulis nama nasabah langsung di HTML (kecuali teks demo yang jelas berlabel "Akun Demo").
3. Tidak ada latar krem + serif + terakota, tidak ada hitam pekat + neon, tidak ada deretan kartu identik dengan bayangan abu yang sama.
4. Penomoran 1/2/3 hanya untuk konten berurutan (wizard, stepper, pasal hukum, langkah skenario).
5. Tidak ada emoji sebagai ikon fungsional. Ikon memakai SVG `<symbol>`.
6. Copy spesifik, bukan generik. Contoh: "Saldo mengendap Rp20.000 harus tersisa" bukan "Transaksi gagal". Pesan error menyebut penyebab dan cara memperbaiki.
7. Tombol utama memakai kata kerja ("Setujui & Aktifkan", "Cairkan Dana ke Cheeko Daily"), bukan "OK"/"Submit".
8. Status **selalu** teks + bentuk, bukan hanya warna.
9. Footer wajib: LPS s.d. Rp2 Miliar, POJK dan UU PDP, disclaimer akademik, tautan `#legal` dan `#admin`.
10. Peringatan jujur: PIN tersimpan teks biasa di perangkat hanya untuk simulasi. Passcode petugas tampil sebagai petunjuk.
11. QR token diberi label "QR simulasi, tidak dapat dipindai".

---

## 9. Aksesibilitas

- Kontras teks normal ≥ 4,5:1 (diperiksa untuk semua pasangan 2.1 dan 2.2), teks besar ≥ 3:1.
- Target sentuh ≥ 44×44px, termasuk aksi baris tabel.
- Fokus terlihat 3px (`--electric`, putih pada permukaan gelap).
- Tab layanan: pola WAI-ARIA tablist, panah kiri/kanan, Home/End, `tabindex` bergilir.
- Tabel: `<caption>` (boleh `sr-only`), `<th scope="col|row">`.
- Region dinamis: `aria-live="polite"` untuk error form, hasil kalkulator, hitung mundur token (diperbarui per 30 detik, bukan per detik), status e-KYC.
- Timer sesi: tidak diumumkan per detik. Modal idle diumumkan sekali (`role="alertdialog"`).
- Bar limit dan DSR: `role="progressbar"` dengan `aria-valuenow`, `aria-valuemin`, `aria-valuemax`, `aria-valuetext`.
- Modal: `role="dialog"`, `aria-modal`, fokus terkunci, `Esc` menutup, fokus kembali ke pemicu.

---

## 10. Responsif

| Lebar | Aturan utama |
|---|---|
| 375px | Satu kolom. Tab layanan gulir horizontal. Tabel gulir dengan kolom pertama sticky. Workbench menumpuk (daftar kasus di atas, detail di bawah). Panel AI menjadi bottom sheet |
| 768px | Dua kolom untuk grid produk, form 2 kolom, kartu saldo + kartu rekening lain berdampingan |
| 1100px | Hero asimetris, bento 6 kolom, admin dengan tab samping, workbench 2 kolom |
| 1280px+ | Gutter 40px, kartu debit lebih besar, form wizard 3 kolom |

---

## 11. Rujukan Kelas Gerak dan Status (ringkas)

| Kelas | Fungsi |
|---|---|
| `is-active`, `is-current`, `is-done` | Tab, view, wizard |
| `is-visible` (+ `html.reveal-armed`) | Scroll-reveal |
| `is-tilting`, `is-flipped` | Kartu debit 3D |
| `is-fast` | Roda hamster |
| `is-scanning`, `is-ok`, `is-verified` | e-KYC dan laser |
| `is-warning`, `is-locked` | Timer sesi, input terkunci |
| `is-busy` | Tombol saat proses (spinner, `aria-busy`) |
| `is-selected` | Kartu rekening/agen terpilih |
| `is-disabled-card` | Kartu agen kas kosong |

---

## 12. Kontrak Kelas CSS untuk Tahap 2 (`style.css`)

Kelas lama dari v2 tetap valid dan **tidak diganti nama**. Kelas **baru** yang wajib didefinisikan:

**Global & keamanan:** `.lock-banner`, `.session-timer`, `.role-chip`, `.status-chip` (`.is-aktif .is-menunggu .is-blokir .is-info .is-neutral`), `.status-banner` (`.is-menunggu .is-blokir`), `.nav-utility`, `.empty-state`, `.req-badge`, `.info-pop`.

**Simpanan & Kredit:** `.compare-table`, `.compare-head` (varian `.p-daily .p-goal .p-biz .p-vault`), `.calc-note`, `.c-group`, `.c-badge`, `.credit-gate`, `.timeline`, `.timeline-step` (`.is-done .is-current .is-reject`), `.timeline-note`.

**Lantam:** `.portfolio-pill`, `.limit-bar`, `.limit-fill`, `.limit-meta`, `.acct` (`.is-selected`), `.guard-note`, `.agent-list`, `.agent-card`, `.agent-meter`, `.token-card`, `.token-code`, `.token-qr`, `.token-timer`, `.token-bar`, `.vault-card`, `.goal-card`, `.loan-card`, `.schedule-table`, `.late-fee`, `.profile-grid`, `.pin-meter`.

**Admin:** `.admin-shell`, `.admin-head`, `.admin-tabs`, `.admin-tab`, `.admin-panel`, `.sim-pill`, `.table-tools`, `.data-table`, `.row-actions`, `.action-pill` (`.is-danger`), `.teller-lookup`, `.tm-panel`, `.tm-date`, `.tm-buttons`, `.tm-result`, `.wb-layout`, `.wb-cases`, `.case-card`, `.c-tile`, `.calc-strip`, `.dsr-gauge`, `.dsr-mark`, `.rec-card`, `.rec-reason`, `.review-panel`, `.audit-table`, `.backup-card`.

**Legal:** `.legal-layout`, `.legal-tabs`, `.legal-panel`, `.legal-summary`, `.reg-card`, `.pasal-list`.

**Cetak:** `.print-sheet`, `.print-head`, `.print-identity`, `.print-table`, `.print-foot`, aturan `body[data-print="statement"]`, `body[data-print="receipt"]`, `body[data-print="summary"]`.

Setiap kelas wajib punya aturan reduced-motion bila beranimasi, dan state fokus bila interaktif.
