# Rekap pembaruan Kasir Putraguci — Desember 2026

Semua perubahan ada di `index.html`, `sw.js`, `cloud.js`, `PANDUAN-FIREBASE.md`, dan folder baru `foto/`.
Data lama (transaksi, menu, pengeluaran, rekap hari) **tidak diubah atau dihapus**; yang ditambahkan hanya kolom baru.
Semua warna memakai variabel tema, jadi setiap layar ikut berubah sesuai **Profil → Info toko → Tema warna**.

## 1. Perbaikan perhitungan
| Bagian | Sebelumnya | Sekarang |
|---|---|---|
| Modal awal laci | Terkunci saat hari dibuka; ubah di Profil baru berlaku besok | Langsung berlaku untuk hari yang sedang buka |
| Patungan | Selalu dihitung QRIS | Tiap orang dipilih Tunai/QRIS; data lama tanpa keterangan dianggap tunai |
| Uang laci | Modal + tunai | Modal + tunai − belanja yang diambil dari laci |
| Nomor pesanan | Bisa ganda bila ada pesanan belum bayar dari kemarin | Nomor hari ini melanjutkan setelah pesanan yang masih menunggu |
| Struk 58 mm | Baris patah (huruf terlalu besar) | 32 karakter per baris, pas lebar cetak 48 mm |

## 2. Fitur baru
- **Pesanan belum bayar (pending)**: "Simpan pesanan, bayar nanti" untuk tunai, QRIS, dan patungan. Daftar "Belum bayar" di atas Kasir; ketuk untuk menambah menu atau membayar. Tidak masuk laporan, laci, maupun stok sampai lunas.
- **QRIS GoPay Merchant**: tombol "Tunggu notifikasi GoPay"; pesanan masuk daftar QRIS ⏳.
  - Manual: ketuk pesanan → "Sudah masuk".
  - Otomatis (Profil → QRIS otomatis + MacroDroid): notifikasi dengan nominal sama langsung melunasi pesanan; nominal kembar → antrean paling lama dulu; nominal tak cocok → daftar "QRIS masuk belum cocok" untuk dipasangkan manual. Pembeli bayar sesuai harga, tanpa kode unik.
- **Foto menu bawaan**: 33 foto di folder `foto/` (960×720), tampil di semua HP dan toko baru. Foto yang diganti di Profil tetap diutamakan; "hapus" kembali ke foto bawaan.
- **Tema warna**: Ungu (asli), Biru, Ceria, Pink, Oranye. Berlaku untuk semua HP dengan kode toko yang sama.
- **Tab Hari Ini (baru)**: kotak Pendapatan, Tunai, QRIS, Transaksi; panel Tunai vs QRIS; Transaksi terakhir; Terlaris hari ini; Hari sebelumnya dengan rincian tunai/QRIS. **Ketuk hari sebelumnya untuk pratinjau** (pendapatan, tunai/QRIS, terlaris, belanja hari itu, pendapatan − belanja) lalu "Lihat semua transaksi". Panel "Tutup hari" (hitung laci & sisa ayam) dihapus; hari tetap ditutup dan disimpan otomatis pukul 00.00.
- **Tab Stok & Belanja** (menggantikan Pengeluaran):
  - Kartu stok per bahan seperti keranjang: sisa besar, perkiraan dalam satuan beli, bar sisa, harga biasa, tombol − dan +. Tanda merah bila sisa ≤ 20% dari pembelian terakhir.
  - Kategori: Ayam & Daging, Ikan, Telur & Pelengkap, Sayur Bumbu & Beras, Minuman (+ Lainnya untuk bahan buatan sendiri).
  - Tombol **+**: jumlah beli (satuan beli atau satuan pakai), harga per satuan atau total nota, pilihan "diambil dari laci", lalu masuk keranjang.
  - **Pengingat harga**: bila harga beli beda dari harga biasa → pilih **Rata-rata (Average)**, **Harga terakhir (LIFO)**, atau **Tidak, sekali ini saja**. Harga di Profil dan modal menu ikut diperbarui saat belanja disimpan.
  - **Keranjang belanja**: rincian, total dari uang pemilik vs laci, "Simpan belanja & tambah stok". "+ Belanja lain" untuk belanja tanpa stok (es batu, plastik, gaji).
  - Tombol **−**: kurangi stok karena basi/rusak, dimakan sendiri, atau salah hitung (tidak dihitung penjualan).
  - **+ Bahan baru**: nama, kategori, dibeli per, jadi berapa, satuan pakai, harga biasa.
  - Daftar pengeluaran per bulan tetap ada di panel kanan.
  - Stok bahan tambahan untuk pelengkap & minuman (tempe, kerupuk, dorokdok, peyek, sayur, cabai, bawang, santan, gas, Nutrisari, air mineral, Teh Pucuk, Teh Botol, susu, kopi). Bahan ini hanya untuk stok, **tidak mengubah modal menu**. Beras berkurang 1 porsi untuk setiap menu "pakai nasi".
  - HP: kartu 2 kolom + bar keranjang melayang. Tablet/laptop: kartu 3–4 kolom + panel keranjang di samping.

## 2b. Hasil bug testing & perbaikan (simulasi 2 HP sinkron)
Diuji dengan dua HP tiruan yang tersinkron lewat database tiruan (meniru Firestore: tulis, terima, offline lalu online).

| # | Lubang yang ditemukan | Dampak | Perbaikan |
|---|---|---|---|
| 1 | Dua HP jual bersamaan → nomor sama (A-001 dua kali); juga saat satu HP offline | Resi & riwayat membingungkan | Tiap HP dapat huruf sendiri otomatis: HP pertama A-001…, HP kedua B-001…; terlihat di Profil → Kasir & PIN |
| 2 | Pengaturan (tema, modal laci, dll.) diubah di dua HP hampir bersamaan → salah satu hilang | Setelan kembali sendiri | Pengaturan dikirim per kolom; perubahan HP lain di kolom lain tetap ada |
| 3 | Harga bahan diubah di HP A sambil HP B menambah bahan baru → harga A hilang | Modal salah | Bahan digabung per bahan & per kolom |
| 4 | Pesanan belum bayar dilunasi di HP B, lalu HP A menyimpan ubahan pesanan yang sama → **kembali jadi belum bayar** | Uang tercatat hilang | Status lunas/batal tidak bisa mundur ke belum bayar; HP yang terlambat diberi tahu "sudah dibayar di HP lain" dan tidak bisa membayar dua kali |
| 5 | Keranjang belanja hilang bila aplikasi tertutup/di-refresh | Catatan belanja hilang | Keranjang disimpan di HP sampai disimpan/dihapus |
| 6 | Kotak angka di Hari Ini terpotong di HP 320 px | Angka tidak terbaca | Ukuran huruf menyesuaikan lebar layar |
| 7 | Tombol "Tutup hari →" di Profil mengarah ke panel yang sudah dihapus | Membingungkan | Diganti "Lihat Hari Ini →" |

Lolos tanpa masalah: stok lintas HP, batal transaksi tersinkron, QRIS otomatis dengan 2 HP & nominal kembar (tidak dobel), tema tersinkron, total tunai/QRIS sama di kedua HP, semua layar (Kasir, Hari Ini, Menu Laris, Untung, Stok & Belanja, Riwayat, Profil) di lebar 320, 360, 768, 1024, 1366 px dengan 2 tema tanpa elemen meluber.

**Risiko yang masih ada (belum diperbaiki):**
- Tanggal & jam mengikuti jam HP. Bila jam HP salah, transaksi masuk ke tanggal yang salah → pastikan jam HP otomatis (jaringan).
- Teks notifikasi GoPay: nominal diambil dari angka "Rp" **pertama**. Bila notifikasi menyebut saldo lebih dulu, nominal salah → perlu screenshot notifikasi asli.
- Simulasi memakai database tiruan; penggabungan per kolom di Firestore asli memakai `set(..., {merge:true})` dan perlu dicek sekali setelah deploy (ubah tema di HP A dan modal laci di HP B, lalu pastikan keduanya tersimpan).
- Huruf HP baru dibuat bila data browser dihapus (A, B, C… terus bertambah); tidak merusak data.

## 3. Cara pasang (deploy)
1. **Cadangkan dulu**: Profil → Data & cadangan → Cadangkan.
2. Upload ke repo GitHub: `index.html`, `sw.js`, `cloud.js`, `PANDUAN-FIREBASE.md`, `REKAP-PEMBARUAN.md`, dan **seluruh folder `foto/`**.
3. Tunggu 1–2 menit, lalu tutup-buka aplikasi di **semua HP sekaligus** (versi cache `kasir-pg-v39`).
4. Hanya bila memakai QRIS otomatis: ganti Rules Firestore sesuai `PANDUAN-FIREBASE.md` bagian "QRIS otomatis".

## 4. Sudah dites (mode lokal, layar HP 390 px & laptop)
- Pergantian hari saat aplikasi terbuka dan saat HP mati semalaman; pesanan belum bayar melewati tengah malam.
- Tunai/QRIS/patungan per orang, uang laci dengan belanja dari laci.
- Pending → bayar tunai/QRIS/patungan; nomor tidak ganda.
- QRIS: nominal kembar, salah ketik, pasang manual, "Sudah masuk".
- Stok: beli ayam 20 ekor (+160 potong), pengingat harga Average, Teh Botol 1 krat (+24), jual → berkurang (ayam 160→157, teh 24→21), kurangi basi (21→20), bahan baru, tetap tersimpan setelah dibuka ulang.
- 5 tema di Kasir, Profil, dan Stok & Belanja; pratinjau hari sebelumnya.
- Tidak ada error JavaScript.

**Belum dites**: sinkron Firebase (mode kode toko) dengan database asli, dan teks notifikasi GoPay Merchant yang asli (perlu screenshot notifikasinya).

## 5. Catatan
- Pasangkan QRIS manual untuk pembayaran yang kurang/lebih: selisihnya disimpan di transaksi tetapi belum tampil di laporan.
- Stok baru dihitung sejak belanja pertama bahan itu dicatat; sebelum itu tertulis "belum ada catatan".
- Foto asli Ayam Goreng, Ati Ampela, dan Paket Ayam Bakar berukuran kecil (400 px), sehingga agak buram di layar tajam.

## Pembaruan 9 Des 2026 (malam)
- Fitur baru: cetak langsung ke printer Bluetooth (Profil → Resi), RawBT sebagai cadangan, struk menyesuaikan panjang isi
- Fitur baru: pesanan belum bayar bisa dibatalkan tanpa PIN; tombol Batal di layar bayar; "+ Tambah menu" untuk pesanan yang sudah lunas (pesanan susulan)
- Fitur baru: Hari Ini bisa pilih tanggal atau bulan
- Stok & Belanja dibagi dua: Bahan harian dan Bumbu & dapur (pengingat beli ulang); form + Bahan baru disederhanakan
- Form tambah menu: tanpa isian modal; modal diambil dari bahan di Stok & Belanja
- Untung = harga jual − harga beli bahan (bumbu, gas, listrik tidak dihitung)
- Menu baru: Ikan Nila Bakar 17rb, Ikan Nila Goreng 17rb, Paru Goreng 16rb, Es Teh Manis 5rb, Es Teh Tawar 5rb (+ foto)
- Cache service worker: kasir-pg-v42
