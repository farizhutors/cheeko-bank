# Hosting, domain, dan HTTPS (menghilangkan "Not secure")

## Kenapa muncul `localhost` dan "Not secure"?
- `localhost` / `192.168.x.x` hanya alamat komputer Anda. Itu normal bila server dijalankan di laptop.
- "Not secure" muncul karena alamatnya `http://` (tanpa enkripsi). Menghilangkannya butuh **HTTPS**, dan HTTPS butuh nama domain. Alamat IP lokal tidak bisa mendapat sertifikat resmi.
- Untuk kelas di satu ruangan, WiFi yang sama dan `http://` sudah berfungsi. Peringatannya terlihat jelek di halaman login, tapi data tidak keluar dari jaringan itu. Hosting hanya perlu bila anggota tim bermain dari rumah masing-masing.

## Pilihan, dari yang paling mudah
**A. Cloudflare Tunnel (tanpa sewa server).** Server tetap jalan di laptop Anda, Cloudflare memberi alamat `https://...` dari luar. Pasang `cloudflared`, lalu:
`cloudflared tunnel --url http://localhost:8000`
Terminal mencetak alamat `https://xxxx.trycloudflare.com` yang bisa dibuka siapa saja. Kelemahan: alamatnya berganti tiap dijalankan, dan laptop harus tetap menyala. Alamat tetap dengan domain sendiri butuh akun Cloudflare dan domain yang dikelola di sana (lihat dokumentasi Cloudflare Tunnel).

**B. Sewa VPS kecil + domain (paling tahan lama).** Server menyala terus, alamat tetap. Langkah umum untuk Ubuntu/Debian:
1. Beli domain (registrar mana pun) dan arahkan record A ke IP VPS.
2. Salin folder `cheeko-v3` ke VPS, buat `.env`:
   ```
   ADMIN_PASSCODE=<rahasia-pengajar>
   HOST=127.0.0.1
   TRUST_PROXY=1
   DEMO_HINTS=0
   ```
3. Jalankan sebagai layanan, `/etc/systemd/system/cheeko.service`:
   ```
   [Unit]
   Description=Cheeko Bank
   After=network.target
   [Service]
   WorkingDirectory=/opt/cheeko-v3
   ExecStart=/usr/bin/python3 server.py
   Restart=always
   [Install]
   WantedBy=multi-user.target
   ```
   lalu `sudo systemctl enable --now cheeko`.
4. Pasang Caddy (HTTPS otomatis), `/etc/caddy/Caddyfile`:
   ```
   cheeko.contohdomain.id {
       reverse_proxy 127.0.0.1:8000 {
           flush_interval -1
       }
   }
   ```
   `flush_interval -1` menjaga pemberitahuan langsung (SSE) tetap lancar. Caddy mengurus sertifikat sendiri; port 80 dan 443 harus terbuka di firewall VPS.

**C. Layanan PaaS (Render, Railway, Fly.io, dll.).** Bisa, tetapi `cheeko.db` harus disimpan di **disk permanen**. Pada disk sementara, data hilang setiap layanan restart atau dideploy ulang. Cek dokumentasi dan harga terbaru masing-masing sebelum memilih. Hosting bersama (cPanel) biasanya hanya PHP dan **tidak cocok** untuk `server.py`.

## Wajib bila server terbuka di internet
- Isi `DEMO_HINTS=0`. Bila tidak, daftar passcode tampil di halaman login untuk siapa saja.
- Ganti **semua** passcode di `.env` (`ADMIN_PASSCODE` dan `PASS_*`), lalu bagikan secara pribadi ke pemain tiap peran.
- Isi `TRUST_PROXY=1` hanya bila memang di belakang proxy/tunnel; kalau tidak, orang bisa memalsukan IP dan menghindari batas percobaan login.
- PIN nasabah tersimpan teks biasa (simulasi). Jangan minta pemain memakai PIN asli mereka.
- Ini media belajar, bukan bank sungguhan. Jangan memasukkan data pribadi yang sebenarnya.

## Yang belum saya uji
Saya tidak punya akses ke VPS, Cloudflare, atau domain di lingkungan ini, jadi panduan di atas belum dijalankan ujung ke ujung. Kode sisi server (`HOST`, `TRUST_PROXY`) sudah diuji secara lokal. Bila ada langkah yang gagal, kirim pesan errornya.
