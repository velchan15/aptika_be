# Panduan Demo — WhatsApp Bot & Smart AI (APTIKA Tools)

Dokumentasi ini berisi langkah-langkah praktis untuk menyalakan layanan backend WhatsApp Bot (`aptika_be/wa-bot`), menghubungkannya ke internet melalui **Cloudflare Named Tunnel** permanen, serta panduan verifikasi sebelum sesi demo bersama tim atau penguji.

---

## Arsitektur Koneksi Demo

```text
[Dashboard Frontend - Vercel]
https://aptika-fe.vercel.app/wa-bot
        │
        ▼ (HTTPS - URL Permanen)
[Cloudflare Named Tunnel]
https://wabot.sapaai.me
        │
        ▼ (HTTP/2 Tunnel)
[Backend Lokal - Laptop Demo]
http://localhost:3005 (wa-bot)
```

> **Catatan:** Selama backend masih berjalan di laptop lokal, laptop demo **harus tetap menyala dan terhubung ke internet** dengan dua terminal aktif (Server WA-Bot dan Cloudflare Tunnel).

---

## Prasyarat Sebelum Demo

Pastikan hal-hal berikut sudah siap di laptop yang digunakan untuk demo:

1. **Node.js** sudah terpasang dan dependensi di folder `wa-bot` sudah terinstal (`npm install`).
2. **Environment Variable (`.env`)** di dalam folder `wa-bot` sudah dikonfigurasi dengan benar (termasuk **Gemini API Key** agar fitur *Smart Chat AI* dapat merespons).
3. **Koneksi Internet Stabil** untuk menjaga sesi WhatsApp (Baileys) dan Cloudflare Tunnel tetap aktif.
4. **Konfigurasi Vercel Frontend (`aptika_fe`)** sudah menggunakan URL permanen:
   ```env
   NEXT_PUBLIC_WA_BOT_URL=https://wabot.sapaai.me
   ```
5. **Keamanan Repository:** Pastikan folder sesi `auth_info_baileys/` dan file `.env` sudah terdaftar di `.gitignore` agar tidak ikut ter-push ke GitHub.

---

## Langkah Menyalakan Layanan (Wajib 2 Terminal)

Buka **dua tab terminal (PowerShell)** terpisah di direktori backend `D:\App\APTIKA\aptika_be\wa-bot`.

### 1. Terminal 1 — Jalankan Server WhatsApp Bot
```powershell
cd D:\App\APTIKA\aptika_be\wa-bot
node index.js
```
Pastikan log berikut muncul di terminal:
```text
API Server WA-Bot aktif di http://localhost:3005
Menjalankan Layanan WhatsApp Bot Aptika Tools...
✅ Bot WhatsApp Aptika Tools berhasil terhubung!
```

### 2. Terminal 2 — Jalankan Cloudflare Named Tunnel
```powershell
cd D:\App\APTIKA\aptika_be\wa-bot
npx cloudflared tunnel --protocol http2 run --url http://localhost:3005 aptika-wa-bot
```
Pastikan muncul beberapa baris log **`Registered tunnel connection`** yang menandakan tunnel ke `https://wabot.sapaai.me` sudah aktif.

---

## Checklist Verifikasi Sebelum Presentasi (1 Menit)

Lakukan pengecekan cepat ini beberapa menit sebelum demo dimulai:

- [ ] **Cek Endpoint Publik:** Buka [`https://wabot.sapaai.me/api/wa/status`](https://wabot.sapaai.me/api/wa/status) di browser dan pastikan respons JSON status koneksi muncul.
- [ ] **Cek Dashboard Web:** Buka [`https://aptika-fe.vercel.app/wa-bot`](https://aptika-fe.vercel.app/wa-bot), lalu tekan **`Ctrl + Shift + R`** (*hard refresh*).
- [ ] **Cek Indikator Status:** Pastikan badge **WhatsApp Connection** di pojok kanan atas dan kartu **Koneksi WA** menunjukkan status **Terhubung / Online**.
- [ ] **Cek Daftar Grup:** Pastikan dropdown **Pilih Grup Target** sudah berhasil memuat daftar grup WhatsApp (tidak lagi bertuliskan *"Menunggu bot terhubung..."*).

---

## Alur Demonstrasi yang Disarankan

1. **Ringkasan Dashboard (`Ringkasan WA Bot`)**
   - Tunjukkan status koneksi WhatsApp yang aktif secara *real-time*, status **Smart Chat AI (ON)**, jumlah agenda terjadwal, serta ringkasan aturan otomatisasi.
2. **Simulasi Smart Chat AI (Web Chat)**
   - Uji kategori pertanyaan cepat di panel **Tanya Bot Aptika (Web Chat)** seperti *Data Magang*, *Aset & Inventaris TI*, *Data Pegawai*, atau perintah `/tambahagenda`.
3. **Kirim Pesan dari Admin Panel**
   - Tunjukkan fitur **Chat Personal (One-by-One)** atau **Broadcast Grup** langsung dari dashboard menggunakan template cepat (*Muat Rekap Agenda Resmi*, *Pengumuman*, atau *Undangan Rapat*).
4. **Uji Interaksi Langsung di Aplikasi WhatsApp**
   - Kirim pesan dari HP ke nomor bot atau di dalam grup uji coba untuk menunjukkan respons otomatis Smart Chat AI dan pencatatan di menu **Log Aktivitas WA**.

---

## Troubleshooting Cepat Saat Demo

| Kendala | Penyebab Umum | Solusi Cepat |
| :--- | :--- | :--- |
| **Dashboard masih berstatus `Terputus / Offline`** | Terminal 1 atau 2 mati, atau browser menyimpan *cache* lama. | Cek kedua terminal masih berjalan, lalu tekan **`Ctrl + Shift + R`** di browser. |
| **Peringatan `API key should be set when using the Gemini API`** | Variabel Gemini API Key di `.env` belum terisi atau belum terbaca. | Periksa file `.env` di folder `wa-bot`, isi API key yang valid, lalu restart `node index.js`. |
| **Bot tidak merespons pesan WA** | Sesi WhatsApp terputus atau *logout* dari perangkat tertaut. | Buka menu **Koneksi WhatsApp** di dashboard (atau cek Terminal 1) untuk scan ulang QR Code. |
| **Tunnel gagal terhubung (`connection error`)** | Koneksi Wi-Fi/hotspot berubah atau sempat terputus. | Tekan `Ctrl + C` di Terminal 2, lalu jalankan ulang perintah `npx cloudflared tunnel ...`. |

---

## Menutup Layanan Setelah Demo

Jika sesi demo sudah selesai, cukup tekan **`Ctrl + C`** pada kedua terminal (Terminal 1 dan Terminal 2). Saat ingin demo lagi di lain waktu, kamu tidak perlu mengubah link di Vercel—cukup jalankan ulang dua perintah di bagian **Langkah Menyalakan Layanan**.