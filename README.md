# SIM-SARPRAS SMA NEGERI 2 CIAMIS (TP 2026-2027)
## Aplikasi Terintegrasi Sarana & Prasarana Sekolah Berbasis Denah Vektor Interaktif & Google Apps Script

Aplikasi ini dikembangkan dengan merujuk pada:
1. **Permendikbudristek No. 22 Tahun 2023** (Standar Sarpras Pendidikan Menengah).
2. **Permendagri No. 19/2016 jo. No. 47/2021** (Pedoman Pengelolaan Barang Milik Daerah/BMD).
3. **Standar Format Tata Naskah Dinas Pemerintah Provinsi Jawa Barat (Dinas Pendidikan Cabang Dinas Pendidikan Wilayah XIII)**.

---

## 🚀 PANDUAN PENGGUNAAN CEPAT

Aplikasi terpasang di:
`C:\Users\HP\.gemini\antigravity\scratch\sim-sarpras-sman2-ciamis\index.html`

### Cara Menjalankan Aplikasi
- Cukup buka file `index.html` langsung dengan peramban web (*Google Chrome, Microsoft Edge, Mozilla Firefox, dll.*) melalui klik ganda atau mengetikkan lokasinya di address bar peramban.

---

## 🌟 STRUKTUR 9 MENU NAVIGASI UTAMA

Aplikasi kini menggunakan **Sidebar Navigasi Modern (Dark Navy)** dengan 9 modul utama yang saling terintegrasi:

1. **Dashboard**
   - **Banner Sorotan Siap Periksa**: Pemantauan skor kesiapan mutlak (76%), status kelayakan audit, dan tombol loncat cepat ke instrumen audit.
   - **4 Kartu Statistik**: Total Aset (1.245), Kondisi Baik (892), Dipinjam (213), Maintenance (140).
   - **Visualisasi Interaktif (Chart.js & SVG)**: Kondisi Aset, Kategori Aset, Circular Gauge Stock Opname (78%).
   - **Status Aset Terkini & 3 Tombol Pintas**.

2. **Siap Periksa (FITUR INTI: SARPRAS OS KEMENDIKDASMEN)**
   - **Motto & Filosofi**: *"Tahu Seberapa Siap. Tahu Apa yang Harus Dibenahi."* (25 butir • 5 area • prioritas perbaikan).
   - **Skor Kesiapan Otomatis**: Menghitung persentase kesiapan mutlak (76% = 19/25 butir terpenuhi penuh) dan skor terbobot (86%), lengkap dengan predikat kelayakan audit (*Sangat Siap / Siap / Perlu Pembenahan*).
   - **Status Kesiapan per 5 Area**:
     1. *Pendataan & Kodefikasi* (5 Butir - Standar KIB & Pelabelan QR-Code).
     2. *Dokumen Administrasi* (5 Butir - Sinkronisasi Dapodikdasmen, SOP, & BAST).
     3. *Kondisi & Pemeliharaan* (5 Butir - Tingkat Kerusakan <30% PUPR & Preventive Maintenance).
     4. *Penempatan & Pengamanan* (5 Butir - K3L, APAR, Jalur Evakuasi, & Sanitasi Jamban).
     5. *Pelaporan & Perencanaan* (5 Butir - Stock Opname, RKAS, & RKBMD Dinas).
   - **Prioritas Perbaikan Otomatis**: Daftar tindakan mendesak terurut (#1, #2, #3...) yang mengidentifikasi item yang belum/sebagian terpenuhi untuk dibenahi sebelum inspeksi dinas.
   - **Tabel Checklist Interaktif 25 Butir**: Filter multi-area, filter status, pencarian realtime, select toggle status (Terpenuhi, Sebagian, Belum), dan input catatan bukti arsip.
   - **Pusat Cetak Berita Acara & Lembar Hasil Audit**: Cetak resmi ber-Kop SMAN 2 Ciamis lengkap dengan tanda tangan Kepala Sekolah & Wakasek Sarpras.
   - **4 Kartu Statistik**:
     - **TOTAL ASET**: `1.245 Unit`
     - **KONDISI BAIK**: `892 Unit` (*71,7% dari total*)
     - **DIPINJAM**: `213 Unit` (*17,1% dari total*)
     - **MAINTENANCE**: `140 Unit` (*11,2% dari total*)
   - **Visualisasi Interaktif (Chart.js & SVG)**:
     - Donut Chart: **KONDISI ASET** (*Baik 71,7%, Dipinjam 17,1%, Perlu Servis 11,2%*)
     - Horizontal Bar Chart: **ASET BERDASARKAN KATEGORI** (*TIK: 452, Kelas: 328, Lab: 245, Perabot: 145, Lainnya: 75*)
     - Circular Gauge: **STOCK OPNAME (78%)** (*1.245 / 1.600 Unit*)
   - **Status Aset Terkini**: Tabel pergerakan aset terkini lengkap dengan badge kondisi, status pinjam, nama peminjam, dan batas tanggal kembali.
   - **3 Tombol Sorotan Pintas**: *Dashboard Inventaris*, *Peminjaman & Kerusakan*, dan *Laporan Digunakan*.

2. **Siap Periksa (FITUR INTI: SARPRAS OS KEMENDIKDASMEN)**
   - **Motto & Filosofi**: *"Tahu Seberapa Siap. Tahu Apa yang Harus Dibenahi."* (25 butir • 5 area • prioritas perbaikan).
   - **Skor Kesiapan Otomatis**: Menghitung persentase kesiapan mutlak (76% = 19/25 butir terpenuhi penuh) dan skor terbobot (86%), lengkap dengan predikat kelayakan audit (*Sangat Siap / Siap / Perlu Pembenahan*).
   - **Status Kesiapan per 5 Area**:
     1. *Pendataan & Kodefikasi* (5 Butir - Standar KIB & Pelabelan QR-Code).
     2. *Dokumen Administrasi* (5 Butir - Sinkronisasi Dapodikdasmen, SOP, & BAST).
     3. *Kondisi & Pemeliharaan* (5 Butir - Tingkat Kerusakan <30% PUPR & Preventive Maintenance).
     4. *Penempatan & Pengamanan* (5 Butir - K3L, APAR, Jalur Evakuasi, & Sanitasi Jamban).
     5. *Pelaporan & Perencanaan* (5 Butir - Stock Opname, RKAS, & RKBMD Dinas).
   - **Prioritas Perbaikan Otomatis**: Daftar tindakan mendesak terurut (#1, #2, #3...) yang mengidentifikasi item yang belum/sebagian terpenuhi untuk dibenahi sebelum inspeksi dinas.
   - **Tabel Checklist Interaktif 25 Butir**: Filter multi-area, filter status, pencarian realtime, select toggle status (Terpenuhi, Sebagian, Belum), dan input catatan bukti arsip.
   - **Pusat Cetak Berita Acara & Lembar Hasil Audit**: Cetak resmi ber-Kop SMAN 2 Ciamis lengkap dengan tanda tangan Kepala Sekolah & Wakasek Sarpras.

3. **Inventaris (Fitur CRUD Lengkap untuk Seluruh 5 Sub-Modul)**
   - **Buku Induk Aset (KIB A-F)**: Tambah aset baru (`+ Tambah Aset Baru`), Edit data teknis & harga, Hapus aset, filter tanggal & kategori, serta cetak rekap KIB resmi.
   - **KIR Ruangan (Model D)**: Tambah aset langsung ke ruangan aktif (`+ Tambah Aset ke Ruangan`), Edit barang KIR, dan Hapus/Pindah barang.
   - **Logistik BHP KBM**: Tambah BHP baru (`+ Tambah Logistik BHP`), Tambah stok cepat (`+Stok`), Edit stok minimum/satuan, dan Hapus logistik.
   - **Armada Kendaraan Dinas**: Tambah kendaraan (`+ Tambah Kendaraan Dinas`), Edit odometer/tgl servis/pajak STNK, Hapus armada, dan cetak kartu armada.
   - **Jadwal Lab & Aula**: Tambah agenda (`+ Tambah Jadwal Pemakaian`), Edit jam/materi/guru, Hapus jadwal pemakaian, dan cetak jadwal anti-bentrok.

4. **Peminjaman**
   - Pencatatan peminjaman aset sarpras (nama peminjam, peran guru/siswa, keperluan, tanggal pinjam, dan rencana kembali).
   - Tindakan **Kembalikan 1-Klik** untuk memperbarui status barang kembali *Tersedia*.
   - Cetak bukti peminjaman sarpras resmi.

5. **Pemeliharaan**
   - **Helpdesk Pengaduan Kerusakan Warga Sekolah**: Formulir pengaduan kerusakan fasilitas langsung memicu **kedip merah peringatan darurat** pada denah kampus.
   - Tindakan teknisi/admin **Tandai Selesai** yang seketika mematikan kedip merah pada denah.
   - Cetak rekapitulasi evaluasi pemeliharaan berkala.

6. **Lokasi (Denah Interaktif Kampus SMAN 2 Ciamis)**
   - **Denah Vektor Presisi 60+ Ruangan**: Lantai 1 (putih), Lantai 2 (hijau), tangga, lapangan upacara, lapangan tenis, taman, parkir mobil, dan parkir motor.
   - **Pencarian Cepat Berkedip Biru (*Cyan Glow Pulse*)**: Ketik nama barang/ruangan (misal: *"Proyektor"*, *"X E-1"*, *"Lab Kimia"*). Kamera denah otomatis menyorot dan ruangan berkedip lembut.
   - **Indikator Bahaya Berkedip Merah (*Red Danger Alert*)**: Ruangan dengan kendala aktif otomatis menyala berkedip merah terang.
   - **Modal Rincian Ruangan**: Klik ruangan untuk melihat seluruh aset KIR di ruangan tersebut atau klik tangga untuk info jalur evakuasi K3L.

7. **Stock Opname**
   - Rekonsiliasi audit fisik aset berkala (*Progres 78% tercapai*).
   - Tabel perbandingan jumlah tercatat di sistem vs fisik lapangan, selisih, dan kondisi fisik.
   - Cetak Berita Acara Hasil Stock Opname (BA-SO).

8. **Laporan**
   - **Pusat Cetak Dokumen Resmi**: Mengacu pada format tata naskah dinas Pemprov Jabar Cabang Dinas Pendidikan Wilayah XIII.
   - Ber-Kop Surat Resmi SMA Negeri 2 Ciamis dan bertandatangan tunggal dinamis atas nama **Wakil Kepala Sekolah Bidang Sarpras**.
   - Menyediakan pratinjau cetak untuk KIR, KIB, Peminjaman, Pemeliharaan, Stock Opname, Jadwal Lab, BHP, dan Armada Kendaraan.

9. **Pengaturan**
   - **Pengaturan Pejabat Wakasek Sarpras Dinamis**: Ubah nama pejabat, NIP, pangkat/golongan, dan kota kedudukan dalam hitungan detik.
   - **Integrasi Database Online Google Apps Script (GAS)**: Tersinkronisasi otomatis dengan Google Sheets setiap 8 detik tanpa biaya server.
   - **Manajemen Sesi & Hak Akses**: Tombol **Masuk Instan (Bypass 1-Klik)** dan autentikasi kredensial bawaan (`admin_sarpras` / `Sarpras2026!`).

---

## 🛡️ HAK AKSES PENGGUNA VS ADMIN
- **Mode Warga Sekolah (Default)**: Mode lihat denah, pencarian barang, cek ketersediaan lab, dan formulir pengaduan kerusakan.
- **Mode Admin Sarpras**: Hak akses pengubahan data, peminjaman barang, tindakan teknisi, verifikasi audit fisik, dan cetak dokumen resmi ber-kop surat.
