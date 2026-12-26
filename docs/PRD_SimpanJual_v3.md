# PRD: SiJul / SimpanJual (v3.0 Roadmap Pasca-Lomba, Tugas Akhir & Rilis Play Store)

**Platform keputusan pascapanen "tahan atau jual" multi-komoditas yang menghubungkan petani, fasilitas penyimpanan terklasifikasi, pembeli institusi/industri, dan ekosistem rantai pasok daerah**

| Item | Isi |
|---|---|
| Nama Produk | **SiJul (SimpanJual)** |
| Posisi Dasar (v2.2) | Finalis SEVENT X Software Development (Go Modular Monolith, PostgreSQL 16/17, Flutter 3.47, React Web, `https://sijul.web.id`) |
| Target Evolusi (v3.0) | Pengembangan **Tugas Akhir (Skripsi)** dan rilis publik resmi ke **Google Play Store** |
| Cakupan Baru | Perluasan ke **3 klaster komoditas**, **4 tipe fasilitas penyimpanan**, **multi off-taker & mitra ekosistem**, **wilayah dinamis nasional**, **offline-first SQLite sync**, serta **kepatuhan penuh rilis Play Store (`.aab`)** |
| Versi Dokumen | **3.0 (26 Desember 2026)** |
| Status | Blueprint Perencanaan Pengembangan Pasca-Lomba |

> **Catatan Konteks & Transparansi:** Dokumen v3.0 ini disusun berdasarkan audit kode sumber aktual pada repositori `sevent_x` (per Desember 2026). Seluruh referensi file implementasi (`backend/`, `mobile/`, `web/`) menunjukkan kondisi eksisting v2.2 dan spesifikasi perubahan yang diperlukan menuju v3.0. Dokumen [PRD_SimpanJual_v2.md](PRD_SimpanJual_v2.md) tetap dipertahankan sebagai arsip cetak biru babak kompetisi SEVENT X.

---

## 1. Ringkasan Eksekutif & Arah Evolusi (v2.2 ke v3.0)

Pada versi v2.2, **SiJul** berhasil membuktikan arsitektur transaksi atomik (`SELECT ... FOR UPDATE`), mesin hitung titik impas dengan konversi kadar air, adu panjar tengkulak, peta Haversine 9 kabupaten Jawa Tengah, serta aksesibilitas suara (`id-ID`) dan mode huruf besar (`Aa+`) untuk komoditas kering Sistem Resi Gudang (**Padi/Gabah** dan **Jagung Pipil**).

Untuk membawa SiJul ke tahap **Tugas Akhir (Skripsi)** dan **rilis publik Google Play Store**, cakupan produk perlu berevolusi dari MVP lomba menjadi platform agribisnis lintas-komoditas yang siap digunakan petani di lapangan nyata.

### Perbandingan Cakupan v2.2 vs v3.0

| Aspek | Kondisi Eksisting (v2.2 Lomba) | Target Pengembangan (v3.0 TA & Play Store) |
|---|---|---|
| **Komoditas** | 2 komoditas kering awal (`gabah`, `jagung`) berbasis kadar air | **3 Klaster Perlakuan** (`dry_srg`, `cured_ventilated`, `cold_storage`): tambah palawija/perkebunan (Kedelai, Kopi) serta hortikultura/umbi unggulan (Bawang Merah, Cabai, Kentang) |
| **Rumus Ekonomi** | Satu rumus kering + pengeringan + horizon 4, 8, 12 minggu | **Mesin hitung multi-klaster** otomatis memilih rumus kering mingguan vs *curing*/pendingin harian (3-21 hari) sesuai `storage_mode` JSONB |
| **Gudang Penyimpanan** | Gudang kering/SRG tunggal dengan 6 ceklis fisik statis | **4 Tipe Fasilitas** (`srg_dry`, `cured_rack`, `cold_storage`, `rmu_bumdes`) dengan ceklis kelayakan dinamis dan pencocokan otomatis terhadap jenis panen |
| **Mitra Pembeli (*Off-Taker*)** | Koperasi dan Dapur SPPG (MBG) | Diperluas ke **Industri Pakan/Olahan, RMU & Bulog, Pasar Induk/Ritel Modern/Horeka (Grade A/B/C), & Aggregator/Eksportir** |
| **Mitra Layanan Ekosistem** | Belum ada (baru menghitung jarak Haversine) | Integrasi direktori/pemesanan **Mitra Logistik Desa, Jasa Dryer/Sortasi, & Lembaga Pembiayaan Mikro** |
| **Cakupan Wilayah** | Koordinat *hardcoded* 9 kabupaten Jawa Tengah (`JatengRegions`) | **Tabel `regions` di PostgreSQL** (provinsi, kabupaten, kecamatan, lat/lng) siap ekspansi nasional tanpa ubah kode aplikasi |
| **Sumber Data Harga** | Deret historis simulasi/seed 64 minggu | **Scheduler data harga publik berkala** (Panel Harga Pangan Bapanas / PIHPS BI) + komparasi akurasi model peramalan |
| **Mode Offline & Mobile** | `OfflineDemoStore` di memori + APK debug-signed | **SQLite (`drift`/`sqflite`) + Outbox Sync Queue**, Push Notification (FCM), Login OTP WA, Foto Geotagging |
| **Distribusi Android** | `.apk` ditandatangani `debug` key + `usesCleartextTraffic="true"` | **`.aab` Release Keystore**, HTTPS wajib (`https://sijul.web.id`), Privacy Policy, **Hapus Akun Mandiri**, Closed Testing 14 hari |

---

## 2. Identifikasi Masalah Ekspansi & Strategi Agar Terukur

Memperluas hasil panen di luar padi, gabah, dan jagung tidak cukup hanya menambah baris baru di tabel `commodities`. Dari audit kode `mobile/lib/core/engine.dart` dan `backend/internal/modules/engine/warehouse_score.go`, terdapat tiga ketergantungan teknis yang wajib dipecahkan:

1. **Ketergantungan Rumus Kadar Air:** Saat ini `calculateDrying` dan `evaluateHoldVsSell` selalu menghitung konversi bobot berdasarkan selisih `kadarAirAktual` terhadap `kadarAirAmbang` (`(100 - KA_aktual) / (100 - KA_ambang)`). Komoditas hortikultura segar (cabai, tomat) dan umbi (bawang merah, kentang) tidak dikeringkan sampai 14% air, melainkan membutuhkan **pendinginan (*cold storage*)** atau ***curing* ventilasi**.
2. **Ketergantungan Ceklis Gudang Kering:** `WarehouseChecklist` memiliki 6 kolom tetap (`atap_tidak_bocor`, `ventilasi`, `lantai_palet_kering`, `kontrol_hama`, `alat_ukur_ka`, `keamanan_suhu`). Gudang berpendingin tidak memerlukan alat ukur kadar air gabah, melainkan **kestabilan suhu (mis. 2-10 derajat C), genset cadangan, kontrol kelembapan relatif (RH), dan ruang sortasi**.
3. **Risiko *Over-Scope* Tugas Akhir:** Membuka puluhan komoditas sekaligus tanpa data harga yang valid akan melemahkan bab evaluasi penelitian. Karena itu, v3.0 menetapkan strategi **Ekspansi Bertahap Berbasis Klaster**, dengan **Klaster Kering (Gabah, Jagung, Kedelai/Kopi)** dan **1-2 Komoditas Hortikultura Unggulan Jawa Tengah (Bawang Merah Brebes / Cabai Merah)** sebagai studi kasus utama Tugas Akhir.

---

## 3. Spesifikasi Perluasan Domain (Komoditas, Gudang, Mitra, Wilayah)

### 3.1 Klasifikasi Hasil Panen (3 Klaster `storage_mode`)

Setiap komoditas di tabel `commodities` dikelompokkan berdasarkan karakteristik simpan melalui field JSONB `storage_mode`:

| Klaster & `storage_mode` | Contoh Komoditas | Satuan Horizon | Parameter Kritis Baru di JSONB | Mekanisme Nilai Tambah |
|---|---|---|---|---|
| **Klaster A: `dry_srg`** (Biji & Perkebunan Kering) | Padi/Gabah, Jagung Pipil, **Kedelai, Kacang Hijau, Kopi Biji Kering, Kakao** | Mingguan (`4, 8, 12` minggu) | `kadar_air_maks_pct`, `biaya_pengeringan_per_kg`, `susut_per_bulan` | Penjemuran ke ambang aman, tunda jual di SRG/lumbung desa, talangan resi 70% |
| **Klaster B: `cured_ventilated`** (Umbi & Rempah Semi-Tahan) | **Bawang Merah (Brebes/Tegal)**, **Kentang (Banjarnegara/Dieng)**, Bawang Putih, Jahe | Mingguan pendek (`2, 4, 6, 8` minggu) | `target_rh_pct`, `curing_cost_per_kg`, `sprout_decay_per_week` | Pengeringan tangkai (*curing*), penyimpanan rak berventilasi/para-para, cegah busuk & bertunas |
| **Klaster C: `cold_storage`** (Hortikultura Segar / *Perishable*) | **Cabai Merah, Tomat**, Sayuran Dataran Tinggi, Buah Segar | Harian (`3, 7, 14, 21` hari) | `target_temp_c` (mis. 4-10 C), `cooling_cost_per_kg_day`, `sorting_cost_per_kg`, `grade_depreciation_rate` | Pendinginan cepat (*pre-cooling*), tahan gejolak harga harian tanpa rusak grade |

### 3.2 Klasifikasi Fasilitas Penyimpanan (`warehouse_type`)

Tabel `warehouses` diperluas dari flag biner `is_srg` menjadi tipe fasilitas eksplisit beserta atribut ceklis dinamis JSONB:

1. **`srg_dry` (Gudang SRG & Lumbung Kering):** Gudang bersertifikat SRG atau lumbung desa standar kering untuk Klaster A. Wajib punya atap rapat, ventilasi, palet kering, pengendalian hama, dan alat ukur kadar air.
2. **`cured_rack` (Gudang *Curing* & Rak Berventilasi):** Gudang sentra bawang/umbi dengan rak bertingkat, sirkulasi udara paksa (*blower*), kontrol kelembapan (RH), dan fasilitas pengasapan/curing.
3. **`cold_storage` (Gudang Berpendingin):** Fasilitas rantai dingin untuk Klaster C (dan cadangan Klaster B). Ceklis dinamis menilai: *rentang suhu terjaga, ketersediaan genset cadangan, kontrol RH, ruang pre-cooling/sortasi, kebersihan sanitasi, dan alat pantau suhu digital*.
4. **`rmu_bumdes` (Penggilingan Padi & Gudang Koperasi/BUMDes):** Fasilitas skala mikro desa yang menggabungkan jasa penyimpanan dengan nilai tambah penggilingan (*titip-giling* gabah menjadi beras).

**Aturan Pencocokan Gudang (`ScoreWarehouse` v3.0):**
- *Gatekeeper* baru menolak otomatis jika `warehouse_type` tidak termasuk dalam daftar tipe gudang yang diizinkan oleh `storage_mode` komoditas (mencegah sistem merekomendasikan penyimpanan cabai di gudang gabah kering).
- Skoring tetap berjalan deterministik 0-100 bebas `NaN`, dengan bobot *Fasilitas Wajib (30)* membaca daftar kunci dinamis dari JSONB komoditas dan gudang.

### 3.3 Perluasan Mitra (*Off-Taker* & Layanan Ekosistem)

#### A. Mitra Pembeli (*Off-Taker*)
Field `tipe_pembeli` pada `users` dan `buyer_demands` diperluas mencakup:
- **Koperasi & Dapur SPPG (MBG):** Kebutuhan rutin pangan pokok dan sayur bergizi (tetap dipertahankan).
- **Industri Pakan (*Feedmill*) & Pengolahan Pangan:** Penyerap jagung, kedelai (pengrajin tahu/tempe, pabrik kecap), serta singkong dalam kontrak kuota rutin.
- **RMU Skala Menengah & Bulog Daerah:** Penyerap gabah/beras petani.
- **Pasar Induk, Ritel Modern (*Supermarket*) & Horeka:** Penyerap hortikultura segar & umbi dengan syarat **Grade (A, B, C)** dan jadwal pengiriman harian/mingguan.
- **Aggregator & Eksportir Komoditas:** Penyerap kopi, kakao, dan rempah dengan standar mutu terverifikasi.

#### B. Mitra Layanan Ekosistem (Pengembangan Bertahap)
- **Mitra Logistik / Angkutan Desa:** Terhubung ke perhitungan jarak jalan (`EstimatedRoadDistanceKm`) untuk menyediakan estimasi ongkos angkut truk/pick-up dan pemesanan muatan gabungan Poktan.
- **Mitra Jasa Pengeringan (*Dryer*) & Sortasi:** Membantu petani memproses panen basah/kotor sebelum masuk gudang atau diserahkan ke pembeli.
- **Mitra Pembiayaan Mikro (BPR / LKM / KSP / KUR):** Menyediakan opsi pendanaan talangan non-SRG berbasis kontrak *Janji Beli* terverifikasi (*off-take financing*).

### 3.4 Perluasan Wilayah Dinamis (Nasional)
- Memindahkan daftar koordinat statis `JatengRegions` di `backend/internal/modules/engine/regions.go` dan `SimpanJualEngine.jatengCoords` di `mobile/lib/core/engine.dart` ke tabel PostgreSQL **`regions`** (`id`, `kode_bps`, `provinsi`, `kabupaten`, `kecamatan`, `lat`, `lng`, `is_active`).
- Aplikasi mengambil daftar wilayah aktif lewat `GET /api/v1/regions` dan menyimpannya di *cache* lokal agar tetap dapat dipilih saat mode offline.

---

## 4. Kebutuhan Fungsional Baru (v3.0: F16 - F23)

Melanjutkan fitur inti F1-F15 yang sudah berjalan pada v2.2:

| Kode | Fitur Baru | Prioritas | Deskripsi & Kriteria Penerimaan |
|---|---|---|---|
| **F16** | **Mesin Keputusan Multi-Klaster (`dry_srg`, `cured_ventilated`, `cold_storage`)** | **M** | `evaluateHoldVsSell` otomatis memilih cabang rumus sesuai `storage_mode` komoditas, mendukung satuan waktu **hari** (`3, 7, 14, 21 hari`) maupun **minggu** (`4, 8, 12 minggu`), termasuk biaya pendingin/curing dan degradasi grade. |
| **F17** | **Katalog Gudang Multi-Tipe & Ceklis Dinamis** | **M** | Pengelola gudang memilih `warehouse_type` dan mengisi ceklis JSONB yang sesuai tipenya; mesin skor otomatis memfilter kecocokan gudang dengan komoditas stok. |
| **F18** | **Multi *Off-Taker* & Sistem Grading (A/B/C)** | **M** | Pembeli dapat memasang *Janji Beli* per komoditas dan syarat mutu/grade (`Grade A/B/C`, kadar air maks, ukuran), serta menyaring asal wilayah kabupaten. |
| **F19** | **Pipeline Data Harga Riil & Evaluasi Model Peramalan (Fokus TA)** | **M** | *Background worker* Go mengambil data harga publik berkala (Panel Harga Pangan Bapanas / PIHPS BI), menyimpan histori per kabupaten, dan melakukan *backtest* perbandingan akurasi (MAPE, RMSE) antar model (WMA-4, Holt Damped, ARIMA/SARIMA). |
| **F20** | **Offline-First SQLite + Outbox Sync Queue** | **M** | Mengganti store demo di memori dengan database lokal SQLite (`drift` / `sqflite`) + antrean sinkronisasi (*outbox*). Catatan panen yang dibuat petani di sawah tanpa sinyal otomatis terkirim saat koneksi kembali. |
| **F21** | **OTP WhatsApp, Push Notification (FCM) & Foto Geotagging** | **S** | Login alternatif nomor HP + OTP WhatsApp untuk kemudahan petani, notifikasi FCM untuk perubahan status sewa/lot/jual, serta unggah foto bukti mutu/gudang bertanda lokasi GPS. |
| **F22** | **Arbitrase Harga Lintas Wilayah & QR Code *Traceability* Lot** | **S** | (a) Perbandingan net harga jual di kabupaten asal vs kabupaten tetangga sesudah dikurangi estimasi ongkos kirim truk; (b) QR Code riwayat lot dari panen hingga gudang & serah terima pembeli. |
| **F23** | **Kepatuhan Privasi & Penghapusan Akun Play Store** | **M** | Endpoint `DELETE /api/v1/auth/me` (menghapus/menganonimkan akun dan stok bebas pengguna secara aman), menu *Hapus Akun* di dalam aplikasi Flutter, serta halaman web publik `/privacy` dan `/account-deletion`. |

---

## 5. Rancangan Perubahan Model Data & JSONB

### 5.1 Pembaruan Parameter Komoditas (`commodities.params`)
Contoh konfigurasi JSONB terstandar untuk 3 klaster:

```json
{
  "storage_mode": "cold_storage",
  "horizon_unit": "days",
  "horizons": [3, 7, 14, 21],
  "allowed_warehouse_types": ["cold_storage"],
  "target_temp_c_min": 4,
  "target_temp_c_max": 10,
  "cooling_cost_per_kg_day": 35,
  "sorting_cost_per_kg": 100,
  "susut_per_hari": 0.006,
  "susut_rumah_per_hari": 0.045,
  "tarif_sewa_murah": 25,
  "tarif_sewa_mahal": 80,
  "fasilitas_wajib": ["suhu_terjaga", "genset_cadangan", "kontrol_rh", "ruang_sortasi"]
}
```

### 5.2 Tabel Baru & Penambahan Kolom Migrasi (`002_v3_expansion.up.sql`)
1. **`regions`:** `id`, `kode_bps`, `provinsi`, `kabupaten`, `kecamatan`, `lat`, `lng`, `is_active`.
2. **`warehouses` (alter):** tambah `warehouse_type` (`srg_dry` | `cured_rack` | `cold_storage` | `rmu_bumdes`) dan `checklist_json JSONB` untuk menggantikan ketergantungan pada 6 kolom kaku.
3. **`stocks` & `buyer_demands` (alter):** tambah `grade_mutu` (`A` | `B` | `C` | `standar`), `foto_url`, `trace_code` (UUID unik QR Lot), serta `region_id` (FK ke `regions`).
4. **`logistics_partners` & `transport_quotes` (opsional Fase 3):** data kendaraan angkut mitra desa, kapasitas tonase, tarif per km/kg untuk kalkulasi arbitrase lintas kabupaten.
5. **`price_ingestion_logs`:** mencatat hasil pengambilan otomatis harga Bapanas/PIHPS dan galat *backtest* MAPE tiap model per eksekusi.

---

## 6. Audit & Checklist Kesiapan Rilis Google Play Store

Dari audit file konfigurasi Android (`mobile/`) saat ini dibandingkan dengan syarat rilis produksi Google Play Console:

| Komponen | Kondisi Saat Ini (v2.2) | Wajib Diubah untuk Play Store (v3.0) |
|---|---|---|
| **Signing Release** | `mobile/android/app/build.gradle.kts` baris 34-37 memakai `signingConfigs.getByName("debug")` | Buat **Upload Keystore (`.jks`)** + `android/key.properties` (jangan di-commit ke Git) dan atur `signingConfigs.release` |
| **Format Artefak** | `.github/workflows/release-mobile.yml` membangun `.apk` | Wajib format **Android App Bundle (`.aab`)** via `flutter build appbundle --release` |
| **Target Backend & HTTPS** | `AndroidManifest.xml` baris 7 memiliki `android:usesCleartextTraffic="true"`; `api_client.dart` default `10.0.2.2:8080` | Hapus `usesCleartextTraffic="true"`, paksa build dengan `--dart-define=API_BASE_URL=https://sijul.web.id` |
| **Application ID & Versi** | `id.simpanjual.simpanjual_mobile` (`2.2.0+1` di `pubspec.yaml`) | Pertahankan `applicationId` konsisten; naikkan `versionCode` dan `versionName` ke `3.0.0+...` |
| **Privacy Policy & Account Deletion** | Belum tersedia halaman publik maupun menu hapus akun | Wajib ada URL publik `https://sijul.web.id/privacy`, URL hapus akun web, dan tombol **Hapus Akun Saya** di profil aplikasi |
| **Kelengkapan Play Console** | Belum terdaftar di Play Console | Isi **Data Safety**, **Content Rating (IARC)**, **App Access** (kredensial 5 akun demo untuk reviewer Google), ikon `512x512`, *feature graphic* `1024x500`, 4-8 screenshot |
| **Closed Testing (Akun Personal Baru)** | - | Jalankan **Closed Testing minimal 12 penguji selama 14 hari berturut-turut** sebelum mengajukan akses Production |

---

## 7. Roadmap Bertahap & Desain Pengujian Tugas Akhir

### 7.1 Rencana Tahapan Eksekusi
1. **Tahap 1: Kepatuhan Play Store & Fondasi Nasional (Minggu 1-2)**
   - Siapkan upload keystore `.jks`, nonaktifkan `usesCleartextTraffic`, tambah fitur **Hapus Akun Mandiri (F23)** + halaman web Privacy Policy.
   - Migrasikan `JatengRegions` ke tabel database `regions` + `GET /api/v1/regions`.
   - Rilis `.aab` v3.0-alpha ke **Closed Testing** Play Console agar hitungan 14 hari uji coba tertutup bisa mulai berjalan paralel.
2. **Tahap 2: Ekspansi Multi-Klaster & Offline SQLite (Minggu 3-5)**
   - Implementasikan `storage_mode` (`dry_srg`, `cured_ventilated`, `cold_storage`) dan `warehouse_type` (ceklis dinamis) pada backend Go & Flutter engine.
   - Tambahkan studi kasus komoditas baru: **Kedelai** (Klaster Kering) + **Bawang Merah Brebes / Cabai Merah** (Klaster Cured / Cold Storage), beserta mitra off-taker pasar induk/industri olahan.
   - Bangun persistensi **SQLite (`drift`) + Outbox Sync Queue** di Flutter serta notifikasi FCM.
3. **Tahap 3: Pipeline Data Riil, Pengujian TA & Rilis Production (Minggu 6-8)**
   - Aktifkan sinkronisasi data harga berkala (Bapanas/PIHPS) dan jalankan komparasi *backtest* model peramalan (WMA-4 vs Holt vs ARIMA/SARIMA).
   - Jalankan seluruh protokol pengujian TA, selesaikan masukan dari Closed Testing 14 hari, lalu **Publish to Production** di Google Play Store.

### 7.2 Protokol Pengujian Akademis (Bab Metode & Hasil Skripsi)
Untuk memenuhi standar Tugas Akhir, v3.0 mewajibkan 4 jenis evaluasi terukur:
1. **Uji Akurasi Model Peramalan:** Perbandingan MAPE dan RMSE antar-algoritma menggunakan data harga historis aktual per kabupaten untuk komoditas kering dan hortikultura.
2. **Uji Konkurensi & Integritas Transaksi (`k6`):** Simulasi puluhan permintaan paralel berebut sisa kuota gudang dan *Janji Beli* yang sama untuk membuktikan `SELECT ... FOR UPDATE` + `Idempotency-Key` menghasilkan *zero overselling/double-booking*.
3. **Uji Fungsionalitas & Offline Sync:** Pengujian integrasi skenario putus koneksi saat input stok di Flutter dan sinkronisasi otomatis saat kembali daring, ditambah `go test ./...` dan `flutter test`.
4. **Uji Usabilitas Pengguna Lapangan (SUS / UEQ):** Evaluasi langsung kepada 10 sampai 20 responden (petani, pengurus poktan, pengelola gudang, pembeli) untuk mengukur skor kemudahan pakai serta efektivitas fitur suara `id-ID` dan mode huruf besar `Aa+`.
