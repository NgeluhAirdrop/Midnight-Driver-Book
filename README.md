# Midnight-Driver-Book
Laporan Catatan Transaksi

MASTER PROMPT — APLIKASI PEMBUKUAN & PIUTANG "MIDNIGHT TOPUP" (MULTI-USER 6 ORANG)

Salin dan gunakan prompt di bawah ini kapan saja Anda ingin membuat ulang, memperbaiki, atau mengembangkan sistem MIDNIGHT TOPUP secara utuh dan konsisten.

Buatkan sistem aplikasi web pembukuan siap pakai untuk usaha "MIDNIGHT TOPUP" (menggunakan GrabKios sebagai katalog produk/layanan utama) yang terdiri dari:
1) Satu file aplikasi web mandiri (index.html) bertema gelap modern (midnight blue / dark-slate), responsif di HP dan laptop, berbahasa Indonesia.
2) Satu file backend Google Apps Script (google_apps_script_midnight_topup.gs) yang terhubung ke satu Google Sheets pusat agar dapat digunakan bersama oleh 6 orang (multi-user) secara sinkron.

Terapkan seluruh aturan bisnis dan teknis berikut secara ketat:

====================================================================
A. ARSITEKTUR MULTI-USER (6 ORANG) & GOOGLE SHEETS
====================================================================
1. Backend Google Apps Script (.gs):
   - Sediakan fungsi `doGet` dan `doPost` menggunakan `LockService` agar aman saat 6 pengguna membaca/menulis data bersamaan.
   - Otomatis membuat sheet `Transaksi` dan `Pengaturan` beserta header kolomnya jika belum ada.
   - Mendukung aksi `upsert` (tambah/update 1 transaksi), `delete` (hapus transaksi berdasarkan ID), `settings` (simpan `modalAwal` dan `saldoAwal`), dan `syncAll` (sinkronisasi penuh data).
   - Normalisasi tanggal ke format `yyyy-MM-dd` agar konsisten di semua perangkat.

2. Pengaturan Koneksi Tim di index.html:
   - Sediakan menu/modal "Koneksi Tim (6 User)" yang dapat dibuka dari header (desktop & HP) maupun banner status.
   - Input pengaturan meliputi: Web App URL Google Apps Script (`/exec`), Nama/Peran Petugas di perangkat tersebut (otomatis ditambahkan ke kolom Catatan transaksi jika belum tercantum), dan Auto-Sync (aktif tiap 20 detik atau manual).
   - Sediakan tombol "Sync Sheets" (tarik data terbaru dari Google Sheets) dan "Kirim Data Lokal ke Sheets" (push data lokal ke Google Sheets pusat).
   - Tetap sertakan penyimpanan lokal (`localStorage`) sebagai cadangan offline, fitur "Export CSV", serta "Backup JSON" dan "Import JSON".

====================================================================
B. PRINSIP SATU SUMBER DATA & ATURAN TRANSAKSI
====================================================================
1. Satu Sumber Utama:
   - Tab/menu "Transaksi" adalah satu-satunya sumber input dan edit transaksi.
   - Dashboard, Rekap Pelanggan, Rekap Mingguan & Bulanan, serta Piutang & Denda dihitung otomatis dari data Transaksi tanpa input ganda.

2. Perhitungan Nominal, Admin, Modal, dan Keuntungan:
   - Kolom "Biaya Admin ke Pelanggan" diisi normal (misalnya Rp2.000 atau Rp0).
   - Rumus: `Total Tagihan = Nominal ke Pelanggan + Biaya Admin ke Pelanggan`.
   - `Omzet = Total Tagihan`.
   - `Keuntungan = Omzet - Modal / Harga Provider`.
   - Denda keterlambatan TIDAK boleh dicampur ke dalam Biaya Admin.

3. Status Transaksi & Piutang:
   - Jika bayar penuh -> Status "Sukses" (Jumlah Dibayar otomatis terisi `Nominal + Admin`).
   - Jika belum bayar penuh -> Status "Piutang", catat "Jumlah Dibayar", dan hitung otomatis `Sisa Tagihan Pokok = MAX(0, Total Tagihan - Jumlah Dibayar)`.
   - Jika pembayaran diupdate hingga `Jumlah Dibayar >= Total Tagihan` (dan `Total Tagihan > 0`), status dapat otomatis menjadi "Sukses".
   - Jika status "Menunggu", "Gagal", "Dibatalkan", atau "Refund", transaksi tidak dihitung sebagai piutang aktif maupun omzet/keuntungan transaksi sukses.

====================================================================
C. ATURAN JATUH TEMPO "1 MALAM" & DENDA RP2.000/HARI
====================================================================
1. Jatuh Tempo ("1 Malam"):
   - Saat memilih status "Piutang", jika Tanggal Jatuh Tempo masih kosong, otomatis isi sama dengan Tanggal Transaksi (berlaku 1 malam / akhir hari tanggal transaksi).
   - Jika dibayar pada hari/malam yang sama -> aman (denda Rp0).

2. Denda Keterlambatan:
   - Jika melewati tanggal jatuh tempo (`hari ini > jatuhTempo`), hitung `hariTelat = selisih hari (today - jatuhTempo) > 0`.
   - Tarif denda: Rp2.000 per transaksi per hari keterlambatan (dihitung terpisah per ID transaksi).
   - Denda berhenti bertambah (`hariTelat = 0` / denda Rp0) jika `Sisa Tagihan Pokok <= 0` (LUNAS) atau status bukan lagi "Piutang".
   - Rumus: `Total Kewajiban = Sisa Tagihan Pokok + Total Denda`.

====================================================================
D. KATALOG PRODUK / LAYANAN GRABKIOS
====================================================================
Sediakan dropdown "Produk / Layanan GrabKios" dengan pilihan lengkap berikut:
- Saldo Mitra Pengemudi Grab
- Pulsa
- Paket Data
- Tagihan PLN / Listrik
- Token PLN
- BPJS
- PDAM / Air
- Internet / TV Kabel
- Telepon
- Cicilan / Multifinance
- Transfer ke Bank
- OVO / E-Money
- DANA
- GoPay
- ShopeePay
- LinkAja
- Voucher
- Tiket Transportasi
- Produk Digital Lainnya
- Produk Retail Lainnya
- Lainnya

Sertakan pula kolom "Detail / Nomor Tujuan" dan "Catatan".

====================================================================
E. DASHBOARD, REKAP PELANGGAN, MINGGUAN & BULANAN, SERTA PIUTANG
====================================================================
1. Dashboard:
   - Posisi Modal Awal & Saldo Provider Awal (dapat diedit dan tersimpan) serta Saldo Provider Saat Ini (`Saldo Awal - Total Modal Transaksi Sukses`).
   - Ringkasan Transaksi: Total Omzet Pelanggan, Total Modal / Biaya Provider, Total Keuntungan Transaksi, Total Biaya Admin Diterima, serta jumlah transaksi (Total, Sukses, Piutang).
   - Ringkasan Piutang & Denda Berjalan: Total Piutang Pokok, Total Denda Berjalan, Total Keseluruhan Kewajiban, dan Total Pembayaran Piutang.
   - Sorotan Pelanggan: Top 5 Transaksi Terbanyak dan Top 5 Volume Terbesar.

2. Rekap Pelanggan:
   - Kelompokkan nama pelanggan secara case-insensitive (menggabungkan huruf besar/kecil yang sama sambil menampilkan nama rapi).
   - Tampilkan Rank, Nama Pelanggan, Jumlah Transaksi, Sukses / Piutang, Volume Transaksi, Total Keuntungan, dan Sisa Piutang.
   - Sediakan pencarian nama dan pengurutan: Transaksi Terbanyak, Volume Terbesar, Keuntungan Terbesar, dan Sisa Piutang Terbesar.

3. Rekap Mingguan & Bulanan:
   - Mode Rekap Mingguan (Senin–Minggu) dan Rekap Bulanan (bulan kalender), urutan terbaru di atas.
   - Tampilkan ringkasan kartu atas dan tabel rincian: Periode, Rentang Tanggal, Jumlah TX, Sukses / Piutang, Omzet, Modal, Keuntungan, dan Sisa Piutang.

4. Piutang & Denda:
   - Tampilkan seluruh transaksi berstatus "Piutang" beserta Tanggal, Pelanggan & ID, Produk, Total Tagihan, Sudah Dibayar, Sisa Pokok, Jatuh Tempo, Hari Telat, Denda (Rp2.000/hr), Total Kewajiban, Badge Status (LUNAS / BELUM LUNAS), dan tombol aksi "Catat Pembayaran".

====================================================================
F. PANDUAN DEPLOYMENT HTTPS & APK BERSIH (TANPA KODING RUMIT)
====================================================================
- Agar tidak terblokir iframe dan minim/bebas deteksi virus/false-positive, host `index.html` di layanan HTTPS (GitHub Pages, Cloudflare Pages, atau Vercel), hubungkan ke Web App URL `/exec` Google Sheets, bagikan link ke 6 anggota tim, dan jika perlu bungkus link HTTPS tersebut menjadi APK melalui PWABuilder atau wrapper bersih tanpa izin berbahaya.
