# Chatbot WhatsApp Pelayanan Umum — Kantor Desa Tanggung, Kec. Turen, Kab. Malang

Aplikasi chatbot otomatis berbasis **Node.js** dan **whatsapp-web.js** untuk melayani pertanyaan umum warga, informasi persyaratan surat, pengajuan surat online, cek status tiket, serta pengaduan/aspirasi masyarakat di **Kantor Desa Tanggung, Kecamatan Turen, Kabupaten Malang**.

## Fitur Utama

1. **Informasi & Persyaratan Surat (Menu 1)** — Menampilkan syarat berkas, estimasi waktu, dan informasi biaya (Gratis / Rp 0) untuk 7 jenis surat utama (Domisili, SKU, SKTM, Pengantar KTP/KK/Pindah, Pengantar SKCK, Kelahiran/Kematian, dan Pengantar Nikah N1–N4).
2. **Pengajuan Surat Online Multi-Langkah (Menu 2)** — Warga dapat mengisi formulir langsung di chat WhatsApp dengan validasi NIK 16 digit, mendapatkan **Nomor Tiket** (`TGG-YYYYMMDD-NNN`), dan sistem mengirim notifikasi otomatis ke WhatsApp Operator Desa.
3. **Cek Status Pengajuan (Menu 3)** — Warga dapat memantau progres pengajuan menggunakan Nomor Tiket atau NIK.
4. **Pengaduan & Aspirasi Warga (Menu 4)** — Mencatat laporan infrastruktur, pelayanan, bansos, atau lingkungan dengan tiket (`ADU-YYYYMMDD-NNN`) serta meneruskannya ke Operator Desa.
5. **Informasi Kantor Desa & Lokasi (Menu 5)** — Alamat resmi kantor (`Jl. Raya Tanggung No. 45, Dusun Tanggung, Kec. Turen, Kab. Malang 65175`), jadwal pelayanan, tautan portal resmi ([Linktree Pemerintah Desa Tanggung](https://linktr.ee/pemdestanggung)), dan tautan Google Maps.
6. **Hubungi Petugas / Mode Operator (Menu 6)** — Menjeda bot otomatis selama 30 menit (dapat diubah di `.env`) agar staf desa dapat membalas warga secara manual.
7. **Perintah Operator Desa via WhatsApp** — Khusus nomor terdaftar di `NOMOR_ADMIN_WA`:
   - `!rekap` — Statistik total pengajuan & pengaduan.
   - `!daftar` — Daftar 10 pengajuan surat terbaru.
   - `!status <NO_TIKET> <DIPROSES|SIAP|SELESAI|DITOLAK> [catatan]` — Memperbarui status tiket dan **otomatis mengirim notifikasi WhatsApp** ke warga pemohon.
   - `!aduan` — Daftar 10 pengaduan warga terbaru.
   - `!bantuan` — Menampilkan daftar perintah operator.

## Prasyarat

- **Node.js** versi 18 atau lebih baru ([nodejs.org](https://nodejs.org/))
- Komputer/laptop atau VPS yang terhubung internet dan memiliki browser Chromium (otomatis diunduh oleh `whatsapp-web.js`)
- Nomor WhatsApp khusus pelayanan Kantor Desa Tanggung

## Cara Instalasi & Menjalankan

1. Ekstrak arsip `chatbot-wa-desa-tanggung.zip` dan buka terminal di dalam folder proyek.
2. Pasang paket dependensi:
   ```bash
   npm install
   ```
3. Salin file konfigurasi contoh `.env.example` menjadi `.env`:
   ```bash
   cp .env.example .env
   ```
   *(Di Windows Command Prompt gunakan `copy .env.example .env`)*
4. Buka file `.env` dan sesuaikan minimal bagian berikut:
   - `NOMOR_ADMIN_WA` — isi dengan nomor WhatsApp Operator/Admin Desa (format `628...` tanpa tanda `+`).
   - `JAM_LAYANAN` — sesuaikan jika jam operasional kantor desa berbeda.
5. Jalankan aplikasi:
   ```bash
   npm start
   ```
6. **Scan QR Code** yang muncul di terminal menggunakan aplikasi WhatsApp di HP resmi Kantor Desa (**Perangkat Tertaut / Linked Devices**). Sesi login tersimpan otomatis di folder `.wwebjs_auth/` sehingga tidak perlu scan ulang saat dijalankan kembali.

## Uji Coba Tanpa WhatsApp (Simulator Offline & Pengujian Otomatis)

Anda dapat mencoba seluruh alur percakapan langsung di terminal sebelum menghubungkannya ke WhatsApp:

- Simulasi sebagai Warga:
  ```bash
  npm run simulasi
  ```
- Simulasi sebagai Operator/Admin Desa:
  ```bash
  npm run simulasi:admin
  ```
- Menjalankan pengujian otomatis:
  ```bash
  npm test
  ```

## Tips Operasional 24 Jam (Produksi)

Agar bot tetap berjalan di latar belakang pada komputer kantor atau VPS Linux, gunakan **PM2**:

```bash
npm install -g pm2
pm2 start src/index.js --name chatbot-desa-tanggung
pm2 save
```

## Referensi Data Desa
- Alamat & portal resmi: [Linktree Pemerintah Desa Tanggung](https://linktr.ee/pemdestanggung)
- Profil wilayah & dusun: [Malangkab.com — Desa Tanggung](https://malangkab.com/desa-turen/desa-tanggung-turen)
