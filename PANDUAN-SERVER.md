# Panduan Server (Cheeko Bank v3.1)

## Menjalankan
1. Pasang Python 3.8+ (tanpa `pip install`).
2. Salin `.env.example` menjadi `.env`, lalu ganti `ADMIN_PASSCODE` (kunci induk pengajar) dan, bila perlu, passcode tiap peran.
3. Di folder ini: `python server.py` (Windows: `py server.py`).
4. Terminal mencetak tiga alamat:
   - Nasabah di laptop: `http://localhost:8000/`
   - Nasabah di HP (WiFi yang sama): `http://<IP-laptop>:8000/`
   - Petugas: `http://<IP-laptop>:8000/admin.html`
5. Bila HP tidak bisa membuka alamat itu, izinkan Python di firewall laptop.

Bila server tidak terjangkau, muncul lencana merah kecil "Offline" di kiri bawah (data hanya tersimpan di perangkat itu). Saat normal tidak ada lencana.

## Akun simulasi
**Petugas** (halaman `admin.html`). Tiap peran punya akun sendiri; peran dikunci sesuai akun, jadi pemain Teller tidak bisa pindah ke Analis Kredit.

| Akun | Passcode bawaan | Tab yang terbuka |
|---|---|---|
| Customer Service 1 | `CS1-2026` | Panel Simulasi, Manajemen Nasabah, Pengaduan, Audit Log |
| Customer Service 2 | `CS2-2026` | sama dengan Customer Service 1 |
| Teller | `TELLER-2026` | Panel Simulasi, Loket Teller (termasuk **Pencairan kredit**), Audit Log |
| Analis Kredit | `AK-2026` | Panel Simulasi, Workbench Kredit, Audit Log |

Pada login, pilih peran **Customer Service** lalu masukkan passcode CS1 atau CS2; lencana di pojok menampilkan "Customer Service 1" atau "2". Catatan: kedua CS memakai peran yang sama, jadi Audit Log mencatatnya sebagai "Customer Service" tanpa membedakan nomor.

**Antrean Customer Service.** Setiap nasabah yang mendaftar atau mengirim pengaduan mendapat **nomor antrean** (1, 2, 3, ...), tampil juga di layar nasabah. CS 1 dan CS 2 membuka tab **Antrean Layanan** dan menekan **Panggil nomor berikutnya**: nomor terkecil yang belum dipanggil jatuh ke CS yang menekan lebih dulu, jadi yang datang duluan dilayani duluan. Nomor yang sedang dilayani CS lain tidak bisa diproses CS yang berbeda, dan nomor yang belum dipanggil tidak bisa diproses sama sekali. Kunci induk pengajar tidak terkena batasan ini. **Mulai nomor dari 1** dipakai untuk ronde simulasi berikutnya (hanya bila semua antrean sudah selesai). Di Panel Simulasi, **Buat 4 nomor antrean sekaligus** membuat nomor 1 sampai 4 (tiga pendaftaran dan satu pengaduan).

**Alur kredit sekarang:** Nasabah mengajukan → **Analis Kredit** menganalisis, menyimpan rekomendasi (status *Menunggu Keputusan*), lalu menyetujui, menolak, atau mengembalikan → bila *Disetujui*, **Teller** mencairkan di Loket Teller > Pencairan kredit. Analis Kredit tidak bisa mencairkan; mesin menolaknya.

Peran **Digital Banking Officer tidak dimainkan siswa**. Fungsinya (Kontrol Waktu untuk memproses bunga dan jatuh tempo, Monitor Agen, Cadangan Data/Reset) dijalankan pengajar dengan kunci induk, memilih peran itu di halaman login. Bila suatu saat ada pemainnya, tambahkan ke `PLAYER_ROLES` di `.env`.

Kunci induk `ADMIN_PASSCODE` (bawaan `CHEEKO2026`) bisa masuk sebagai peran apa pun dan bebas berpindah peran; pegang sendiri sebagai pengajar. Daftar akun tampil di halaman login selama `DEMO_HINTS=1`.

**Nasabah** (halaman `index.html`, menu Lantam): akun demo Raka Pratama (HP `081234567890`, PIN `123456`) dan rekan Dinda Maharani (PIN `654321`). Nasabah baru mendaftar lewat Buka Rekening, lalu diaktifkan CS.

## Panel Simulasi (tab pertama di Portal Pegawai)
Tab **Panel Simulasi** muncul untuk semua peran dan hanya menampilkan kartu sesuai peran Anda, jadi tidak perlu mengisi data manual:
- **Customer Service:** buat nasabah baru berstatus Menunggu (untuk diverifikasi dan diaktifkan), dan buat pengaduan acak.
- **Teller:** buat nasabah aktif beserta antrean setoran, lalu klik **Isi form Teller** untuk mengisi nomor rekening, nominal, dan sumber dana otomatis.
- **Analis Kredit:** buat pengajuan FlexiCash atau GrowUMKM dengan profil Layak, Data kurang, atau Belum layak. Di Workbench ada tombol **Isi otomatis contoh** (dokumen, catatan, rekomendasi sesuai hasil DSR) dan **Isi catatan contoh** untuk keputusan.
- **Teller (tambahan):** "Buat pengajuan disetujui" membuat pengajuan yang sudah disetujui Analis Kredit, siap dicairkan di bagian Pencairan kredit.
Nama, NIK, dan nomor HP dibuat acak dan tidak bentrok. Nasabah simulasi memakai PIN `135790`. Semua data langsung tampil di perangkat lain.

## Pembukaan rekening dan setoran awal
1. Nasabah mendaftar (status **Menunggu**, dapat nomor antrean).
2. **CS** memverifikasi dan **menyerahkan kartu fisik** (tombol "Verifikasi & Serahkan Kartu") → status **Menunggu Setoran**.
3. **Teller** menerima **setoran awal minimal Rp50.000 ke Cheeko Daily** → kartu dan rekening aktif, status **Aktif**. Sebelum itu nasabah belum bisa bertransaksi dan Teller menolak setoran di bawah minimal. Nominal diatur di `OPENING_DEPOSIT` pada konfigurasi (bawaan 50.000).

**Tarik tunai di Teller.** Di Loket Teller, petugas mengisi nomor rekening dan nominal, lalu mencentang konfirmasi bahwa identitas nasabah sudah dicocokkan dengan dokumen resmi. Form Teller tidak meminta PIN nasabah. Hanya untuk nasabah Aktif; saldo mengendap tetap ditahan; GoalSaver dan Vault tidak bisa ditarik tunai.

## Transfer nilai besar (khusus Cheeko BizGiro)
Di Cheeko Lantam > Transfer ada dua pilihan baru selain BI-FAST: **SKN (Kliring)** maksimal Rp1.000.000.000, biaya Rp2.900, statusnya "dalam proses kliring" dan selesai saat Kontrol Waktu maju sehari; **RTGS** minimal Rp100.000.000, biaya Rp25.000, langsung diterima. Keduanya hanya dari BizGiro, dan tidak memakai batas transfer harian rekening. **Angka batas dan biaya adalah simulasi; cek ke sumber resmi bila perlu** (diatur di `BIG_TRANSFER`).

## Cara kerja singkat
Mesin perbankan (bunga, limit, PIN, ledger) tetap berjalan di browser. Server hanya menyimpan satu salinan data bersama (`cheeko.db`) dan memberi tahu perangkat lain begitu data berubah. Yang tidak dibagikan antar-perangkat: nasabah yang sedang login, kunci PIN, dan pengaturan tampilan.

## Keterbatasan (baca sebelum dipakai di kelas)
- **Dua aksi hampir bersamaan di dua perangkat bisa bentrok.** Perangkat yang terlambat menerima peringatan "Data diperbarui dari perangkat lain" dan aksinya perlu diulang. Pada kelas role play hal ini jarang, tetapi bisa terjadi.
- **Ini bukan keamanan sungguhan.** Passcode petugas diperiksa server dan Reset/Restore data hanya diterima dari petugas yang login, tetapi transaksi nasabah dihitung di browser, jadi orang yang paham DevTools bisa mengubah datanya. Cocok untuk simulasi kelas, bukan produksi.
- PIN nasabah tersimpan teks biasa di database (simulasi, sudah ditandai di UI).
- Hanya untuk WiFi/LAN tepercaya. Untuk akses internet, pakai tunnel HTTPS (cloudflared/ngrok) dan ganti `ADMIN_PASSCODE`.

## Data
- Kosongkan semua data: hentikan server, hapus `cheeko.db`, jalankan lagi. Browser yang masih terbuka akan memuat data baru dari server.
- Cadangan: Portal Pegawai, peran Digital Banking Officer, tab **Cadangan Data** (export/import JSON).
- Data lama dari versi v3 satu-perangkat (localStorage) **tidak** dibawa otomatis. Ekspor dulu dari versi lama, lalu Import di Portal Pegawai.
