# SiJul (SimpanJual): Platform Keputusan Pascapanen "Tahan atau Jual"

**SEVENT X Software Development Competition (HMSE Telkom University Purwokerto)**
- **Kategori Lomba:** **Mobile Application (Flutter & Dart)** + Pendamping Lintas Platform (**React.js Web**)
- **Fokus SDG Utama:** **SDG 8: Decent Work and Economic Growth** *(Dampak Ikutan: SDG 2 & SDG 12)*
- **Dokumentasi Khusus Aplikasi Mobile:** [mobile/README.md](mobile/README.md)

**SiJul (SimpanJual)** adalah platform keputusan pascapanen yang membantu petani padi dan jagung menghitung secara objektif apakah hasil panen lebih menguntungkan **ditahan di Gudang Sistem Resi Gudang (SRG)** atau **dijual segera**, mengadu tawaran panjar/tebasan tengkulak dengan skema dana talangan subsidi **S-SRG bunga 6%/tahun**, menggabungkan panen petani kecil lewat **Lot Kolektif Kelompok Tani (Poktan)**, serta mempertemukan stok langsung dengan pembeli siaga daerah (*Janji Beli* Koperasi & SPPG).

---

## Ringkasan Masalah & Inovasi Utama

| Tantangan Nyata Pascapanen | Solusi Teknis di SiJul (SimpanJual) |
|---|---|
| Petani merugi akibat potongan kadar air basah dan tebasan murah tengkulak saat panen raya | **Konversi Massa Kering ($Q_{\text{siap}}$) & Panjar Tandingan:** Menghitung susut pengeringan aktual ke ambang simpan gudang, ongkos sewa, angkut, bunga S-SRG 6%, titik impas harga (`ceil`), serta selisih uang tunai terhadap panjar per kg maupun borongan. |
| Syarat volume minimal gudang SRG (5 sampai 10 ton) sulit ditembus petani lahan sempit | **Lot Kolektif Poktan (`TANIJAYA`):** Menghimpun stok beberapa anggota kelompok tani secara proporsional (*pro-rata*) hingga memenuhi kuota minimal sewa gudang atau kontrak pembeli. |
| Petani tidak mengetahui lokasi, sisa ruang, dan kelayakan fisik gudang terdekat | **Peta Gudang OpenStreetMap & Skor Fisik (0-100):** Pemetaan jarak gudang regional dengan perhitungan skor deterministik anti-`NaN` dari 6 ceklis fisik wajib, tarif harian, kapasitas kosong, dan status SRG. |
| Risiko bentrok kuota gudang atau pemesanan ganda saat panen puncak | **Transaksi PostgreSQL Atomik & Idempoten:** Penguncian baris `SELECT ... FOR UPDATE` dengan urutan kunci konsisten dan dukungan header `Idempotency-Key` pada mutasi API. |
| Hambatan literasi digital dan kondisi baca di lapangan terbuka | **Aksesibilitas Lapangan & AI Terjaga:** Pembaca suara Bahasa Indonesia (`id-ID`), Mode Huruf Besar (`Aa+`), Mode Terang/Gelap berstandar kontras WCAG AA, ekstraksi pesan WhatsApp tengkulak, penjelasan bahasa sederhana ber-guardrail angka (`aiguard.go`), dan **Mode Simulasi Mandiri (Offline)**. |

---

## Arsitektur: Cross-Platform Modular Monolith

Repositori ini menggunakan arsitektur **Modular Monolith** agar aplikasi utama Flutter Mobile dan aplikasi pendamping React.js Web berbagi aturan perhitungan ekonomi serta integritas transaksi database yang seragam.

```text
sevent_x/
├── mobile/                 # Aplikasi Utama (Flutter & Dart): Android APK, Web, & Desktop + Offline Engine
│   ├── lib/                # Mesin hitung Dart, manajemen sesi, 5 layar utama, & widget peta/grafik
│   ├── test/               # Pengujian unit rumus PRD & uji widget anti-overflow layar 360px Aa+
│   └── README.md           # Dokumentasi lengkap khusus modul Flutter Mobile
├── web/                    # Aplikasi Pendamping Web: React 19 + TypeScript + Vite + Tailwind CSS
│   ├── src/                # Antarmuka 4 peran, kalkulator publik, peta regional, & circuit-breaker offline
│   └── tests/              # Pengujian unit mesin simulasi & ekstraksi teks WhatsApp
├── backend/                # Go 1.26 Modular Monolith API + Migrasi SQL + Seeder Idempoten
│   ├── cmd/api/            # Server HTTP REST (timeout 3-lapis + graceful shutdown)
│   ├── cmd/dbtool/         # CLI migrasi database (up/down/reset/seed/verify)
│   ├── migrations/         # Skema PostgreSQL 17, 20+ B-Tree Indexes, & tabel idempotency_keys
│   └── internal/
│       ├── platform/       # Config env, pgxpool, TTLCache, Rate Limiter, JWT+RBAC, Idempotency, slog JSON
│       └── modules/        # Modul: engine (+aiguard), auth, catalog, stock, lot, warehouse, demand, impact, ai
├── compose.yaml            # Orkestrasi kontainer Podman (PostgreSQL 17 port 5435 & profil full stack)
├── render.yaml             # Blueprint deployment Cloud Go API + PostgreSQL
├── DESIGN.md               # Spesifikasi sistem visual Tema Rimbun Panen & rasio kontras terukur
├── AGENTS.md               # Panduan standar kualitas antarmuka dan kebersihan kode
└── docs/                   # PRD v2.2, Audit Spesifikasi Teknis, & Panduan Proposal/Deploy/Video
```

## Tech Stack

| Lapisan | Teknologi Utama |
|---|---|
| **Mobile Application (Utama)** | Flutter `3.47`, Dart `>=3.6`, `flutter_map` (OpenStreetMap), `flutter_tts` (`id-ID`), `http`, `shared_preferences`, `url_launcher` |
| **Web Companion** | React `19`, TypeScript `5.8`, Vite `6`, Tailwind CSS `3.4` |
| **Backend API** | Go `1.26.1` (`net/http` ServeMux, Modular Monolith, Stateless JWT `HS256`, `golang.org/x/crypto/bcrypt`) |
| **Database** | PostgreSQL `17` (`jackc/pgx/v5` connection pool, JSONB parameter komoditas dinamis, SQL migrations) |
| **QA & CI/CD** | `go vet` & `go test`, `flutter analyze` & `flutter test`, Node TAP test, GitHub Actions CI + artefak `app-release.apk` |
| **Kontainer & Cloud** | Podman Compose, Render (`render.yaml`), Vercel (`web/vercel.json`) |

---

## Cara Menjalankan & Menguji Secara Lokal

### 1. Database PostgreSQL (Podman) & Backend Go
```powershell
Copy-Item .env.example .env
npm run db:up

cd backend
go vet ./...
go test -v ./...
go run ./cmd/api
```
Server API aktif di `http://localhost:8080` (otomatis menjalankan migrasi skema dan *seeder* idempoten saat menyala; cek status di `http://localhost:8080/healthz` atau `http://localhost:8080/api/v1/health`).

### 2. Aplikasi Utama Mobile: Flutter (`mobile/`)
Aplikasi memiliki **Mode Simulasi Mandiri (Offline)** otomatis apabila dibuka di HP tanpa server lokal, dan dapat dihubungkan ke backend Go kapan saja melalui dialog **Koneksi Server** di dalam aplikasi:

```powershell
cd mobile
flutter pub get
flutter analyze --fatal-infos --fatal-warnings
flutter test

# Menjalankan di HP Android fisik via USB Debugging:
adb reverse tcp:8080 tcp:8080
flutter run

# Menjalankan via jaringan Wi-Fi / LAN yang sama:
flutter run --dart-define=API_BASE_URL=http://<IP_LAN_PC>:8080

# Merakit berkas APK rilis siap pasang:
flutter build apk --release
```
Hasil rakitan APK tersedia di `mobile/build/app/outputs/flutter-apk/app-release.apk`. Panduan lebih rinci tersedia di [mobile/README.md](mobile/README.md).

### 3. Aplikasi Pendamping Web: React.js (`web/`)
```powershell
cd web
npm install
npm test
npm run typecheck
npm run dev
```
Aplikasi Web dapat diakses melalui `http://localhost:5173`.

---

## Akun Demo Lintas Peran (1-Klik & Login Manual)

Tersedia fitur **Masuk Cepat 1-Klik** untuk 5 skenario peran di aplikasi Mobile maupun Web. Jika masuk secara manual dengan email, gunakan kata sandi: **`demo12345`**

| Peran | Email | Skenario Pengujian |
|---|---|---|
| **Petani** | `petani@demo.id` | **Pak Slamet (Banyumas):** Evaluasi stok jagung 5 ton & gabah basah 4 ton (KA 22%), adu panjar, sewa gudang, dan ajukan jual |
| **Ketua Poktan** | `poktan@demo.id` | **Bu Rini (Poktan Tani Jaya):** Kelola Lot Kolektif 10 ton dengan kode gabung `TANIJAYA` |
| **Pengelola Gudang** | `gudang@demo.id` | **Pak Joko (Gudang SRG):** Persetujuan sewa ruang simpan secara atomik & pembaruan 6 ceklis fisik gudang |
| **Pembeli Siaga** | `pembeli@demo.id` | **Koperasi & SPPG Mitra Banyumas:** Terbitkan kuota kontrak *Janji Beli* dan proses penawaran masuk petani |
| **Admin** | `admin@demo.id` | **Admin Sistem:** Tambah/ubah parameter komoditas JSONB tanpa ubah skema tabel & pantau kesehatan server |

---

## Referensi Dokumen Proyek
- [Dokumentasi Aplikasi Mobile Flutter (mobile/README.md)](mobile/README.md)
- [Sistem Desain & Verifikasi Kontras WCAG (DESIGN.md)](DESIGN.md)
- [Dokumen Kebutuhan Produk / PRD v2.2 (docs/PRD_SimpanJual_v2.md)](docs/PRD_SimpanJual_v2.md)
- [Audit Kritis & Spesifikasi Teknis (docs/Audit_Kritik_dan_Spesifikasi_Teknis.md)](docs/Audit_Kritik_dan_Spesifikasi_Teknis.md)
- [Panduan Proposal, Cloud Deployment, & Video Demo SEVENT X (docs/Panduan_Proposal_Deploy_dan_Video_SEVENT_X.md)](docs/Panduan_Proposal_Deploy_dan_Video_SEVENT_X.md)
