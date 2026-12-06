# Video Walkthrough Remotion — Sistem Informasi PMB Ria Indrasti J., S.Keb

Video walkthrough lengkap berdurasi **105 detik (1 menit 45 detik)** resolusi **Full HD 16:9 (`1920x1080`, 30 fps)** yang mendemonstrasikan seluruh fitur dan peran pada Sistem Informasi Praktik Mandiri Bidan Ria Indrasti.

## Daftar Adegan (Compositions)

- **`WalkthroughSistemBidan`** *(Master — 105 detik / 3150 frame)*
- **`01-Intro`** *(7 detik)* — Identitas sistem & 4 pilar peran pengguna
- **`02-Publik-Reservasi`** *(15 detik)* — Web publik, artikel edukasi, testimoni berinisial (`G. H.`) dengan smooth-scroll internal, serta reservasi antrean online hingga tiket digital `A004`
- **`03-Registrasi-Portal-Pasien`** *(13 detik)* — Registrasi akun pasien baru (auto Title Case nama, batas tanggal lahir `<= hari ini`, alamat domisili, penjamin BPJS) & portal tiket aktif pasien
- **`04-Admin-Antrean-WalkIn`** *(16 detik)* — Antrean Ruang Periksa (panggil pasien + pagination) & formulir Walk-In ringkas (`Nama`, `NIK`, `No. RM`) + daftar pasien tanpa akses RME
- **`05-Admin-Kasir-FEFO-Konten`** *(16 detik)* — Kasir & tagihan otomatis, inventaris batch FEFO, riwayat harga append-only, laporan operasional PDF/Excel, & kelola konten publik
- **`06-Bidan-RME-SOAP`** *(19 detik)* — Workspace pemeriksaan RME (SOAP 4 kartu seragam, alergi atomik & red-flag obat, kotak khusus resep) + modal Rincian RME rapi
- **`07-Superadmin-Audit`** *(10 detik)* — Pengawasan RBAC server-side & pencatatan percobaan akses ditolak (`403`) di Audit Log
- **`08-Outro`** *(9 detik)* — Ringkasan alur pelayanan terpadu ujung-ke-ujung

## Cara Menjalankan Preview Interaktif (Remotion Studio)

```powershell
cd "C:\Users\ACER NITRO\.gemini\antigravity\scratch\remotion-bidan-demo"
npm run studio
```

## Cara Render Menjadi File Video MP4 (1080p)

```powershell
cd "C:\Users\ACER NITRO\.gemini\antigravity\scratch\remotion-bidan-demo"
npm run render
```

Hasil video akan tersimpan di `out/walkthrough-sistem-bidan.mp4`.
