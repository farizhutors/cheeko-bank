# Prompt lanjutan untuk AI

Kamu adalah front-end developer senior. Saya punya prototipe website bank digital fiktif "Cheeko Bank" (maskot hamster, bahasa Indonesia) berupa HTML/CSS/JS statis tanpa framework. Lanjutkan pengerjaannya TANPA mengubah struktur file.

## Struktur
- index.html -> SATU halaman berisi 5 <main class="pg"> (#beranda #profil #simpanan #kredit #lantam). Navigasi memakai hash + history.pushState di js/app.js, TANPA reload halaman. Jangan ubah jadi multi-file.
- css/style.css  -> semua gaya; token warna di :root (--plum #8e3a6b, --pink #fbd0e6, --dark #3b1230, --blue #0047ff, --bg #fff7fb)
- js/app.js      -> modal (M('id') / C()), drawer notifikasi D(1/0), tab Lantam, simulator Vault V() dan kredit K()
- Header, footer, dan modal hanya ada sekali di index.html.
- Font: Plus Jakarta Sans. Bahasa UI: Indonesia. Mata uang format "Rp 1.000.000".

## Aturan
- Jangan pakai framework/library; tetap HTML + CSS + JS biasa.
- Jaga konsistensi dengan class yang ada (.card, .btn, .pill, .row, .tag, .grid .g2/.g3/.g4, .ph).
- Responsif sampai lebar 375px. Pertahankan teks Indonesia yang sudah ada.
- Berikan hasil sebagai file lengkap per file yang diubah (bukan potongan), sebutkan nama filenya.

## Tugas (kerjakan berurutan, satu per satu, tunggu konfirmasi saya)
1. (SUDAH SELESAI) Maskot 01-05 sudah terpasang dan beranimasi; pilihan/pill/kartu/step sudah bisa diklik. Lewati tugas ini.
2. Samakan visual halaman Beranda dengan desain referensi saya (saya lampirkan screenshot): lingkaran pink dekoratif di hero, ikon bintang kecil, avatar nasabah, baris logo BI-FAST/QRIS/GPN/GoPay/OVO/DANA, dan ikon di kartu ekosistem.
3. Halaman Lantam: tambahkan ikon lonceng dengan badge angka "1", tombol "Reset Demo", tombol mata untuk sembunyikan/tampilkan saldo, dan tombol salin nomor rekening.
4. Buat transaksi benar-benar berfungsi (state di localStorage): transfer, bayar tagihan, QRIS, dan top-up mengurangi saldo, menambah baris di Riwayat Transaksi, memvalidasi PIN 6 digit, dan menampilkan modal sukses dengan ID transaksi unik. "Reset Demo" mengembalikan saldo Rp 2.500.000.
5. Tombol "Ajukan FlexiCash/GrowUMKM" mengisi otomatis jenis kredit di formulir, dan "Gunakan Hasil Simulasi" menyalin plafon & tenor dari kalkulator ke formulir.
6. Panel Lantam Care: FAQ bisa dibuka-tutup (accordion) dan live chat bot sederhana dengan balasan otomatis untuk "Cek Saldo" dan "Kendala Transfer".
7. Rapikan aksesibilitas (fokus keyboard, label form, kontras) dan pindahkan header/footer ke satu sumber memakai JS fetch atau include sederhana.

Mulai dari tugas 1. Tanyakan dulu jika ada yang kurang jelas.
