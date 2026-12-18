# Desktune-Suite
Offline single-file HTML office workspace with calculators, templates, CSV/TSV cleaner, image-to-PDF, batch rename &amp; safe Windows PowerShell builder.

# DeskTune Suite v1.0.0

Aplikasi produktivitas kantor **1 file HTML mandiri** yang berjalan **100% offline** di browser tanpa server, tanpa dependensi eksternal, dan tanpa mengirim data ke internet.

## Fitur Utama

### Workspace
- **Ringkasan & Catatan Cepat** — Dashboard KPI lokal dan scratchpad tersimpan otomatis.
- **Template Balasan Cepat** — Pengelolaan pesan berulang dengan variabel dinamis (`{nama}`, `{tanggal}`, `{nominal}`, `{shift}`, `{catatan}`).
- **Kalkulator & Kas** — Diskon & PPN (0%, 11%, 12%, excl/incl), Margin & Markup, serta rekonsiliasi pecahan uang fisik Rupiah.
- **Laporan Harian / Shift** — Generator format WhatsApp atau teks polos/email lengkap dengan riwayat lokal (maks. 50).
- **Tugas & Fokus** — Checklist prioritas dengan fitur undo hapus terakhir dan timer Pomodoro berbasis timestamp agar akurat di background.

### Otomasi & PC
- **SheetPilot Data** — Parser RFC-4180 CSV/TSV (batas aman 5 MB / 20.000 baris), trim spasi, hapus baris kosong/duplikat, normalisasi angka, ubah kapitalisasi, serta ekspor CSV UTF-8 BOM dengan proteksi formula injection (CWE-1236) dan salin TSV.
- **DocKit Lokal** — Konversi gambar (JPG, PNG, WebP, maks. 50 file) ke PDF A4/F4/Letter via cetak browser, serta generator skrip batch rename Windows 2-fase (`PowerShell 5.1+`, sanitasi karakter ilegal & nama terlarang, dry-run default, dan skrip rollback `rename_undo_*.ps1`).
- **DeskTune Windows** — Generator skrip `DeskTune-Run.ps1` (PowerShell 5.1+) dengan mode simulasi (`$DryRun = $true`) default, audit RAM/Disk/Top 10 proses/Startup, pembersihan file Temp (>24 jam) & thumbnail cache, opsi Recycle Bin, refresh cache DNS, dan opsi Power Plan (*Balanced* / *High Performance*).

## Keamanan & Privasi
- Content Security Policy (CSP) memblokir seluruh koneksi jaringan keluar (`connect-src 'none'`).
- Rendering DOM menggunakan teks aman tanpa `innerHTML` dinamis.
- Data disimpan lokal di `localStorage` browser (`desktune_suite_v1`) dengan dukungan **Mode Gelap/Terang** dan **Backup / Pulihkan JSON**.
- Skrip PowerShell yang dihasilkan transparan untuk ditinjau sebelum dijalankan dan tidak mengubah Windows Defender, Windows Update, Print Spooler, atau data login browser.

## Cara Menggunakan
1. **Langsung Offline:** Unduh `DeskTune-Suite-v1.0.0.html` (atau `index.html`) dan buka dengan Chrome/Edge/Firefox.
2. **Menjalankan skrip Windows (`DeskTune-Run.ps1`):**
   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File ".\DeskTune-Run.ps1"
