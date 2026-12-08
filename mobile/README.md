# SiJul (SimpanJual) Mobile: Aplikasi Keputusan Pascapanen Flutter

Modul `mobile/` merupakan **aplikasi utama** pada kompetisi **SEVENT X Software Development (Kategori Mobile Application)** dengan fokus **SDG 8 (Decent Work and Economic Growth)**. Aplikasi ini dibangun menggunakan **Flutter & Dart** untuk perangkat Android (`.apk`), serta mendukung kompilasi lintas platform ke Web dan Desktop.

Untuk gambaran menyeluruh ekosistem monorepo (Backend Go Modular Monolith, PostgreSQL 17, dan React.js Web Companion), lihat [README utama repositori](../README.md).

---

## Fitur Utama Aplikasi Mobile

1. **Kalkulator Pascapanen "Tahan atau Jual" & Konversi Kadar Air:**
   - Menghitung penyusutan bobot panen basah ke standar kering simpan gudang ($Q_{\text{siap}}$), rincian biaya penjemuran, sewa harian, angkut, biaya tetap, susut simpan bulanan, hingga titik impas harga jual (`titikImpasPerKg`).
   - Menampilkan grafik riwayat harga dan proyeksi 4, 8, serta 12 minggu ke depan lengkap dengan pita ketidakpastian 80% dan garis batas titik impas.
2. **Simulasi Panjar Tandingan & Ekstraksi Pesan WhatsApp:**
   - Membandingkan tawaran tengkulak (baik mode **Harga per Kg** maupun **Tebasan Borongan Total**) terhadap dana talangan awal **Subsidi Resi Gudang (S-SRG bunga 6%/tahun, plafon 70%)** dan proyeksi hasil bersih simpan.
   - Membaca nominal harga dan berat otomatis dari teks penawaran WhatsApp tengkulak.
3. **Aksesibilitas Lapangan untuk Petani:**
   - **Pembaca Suara Bahasa Indonesia (`flutter_tts` `id-ID`):** Membacakan kesimpulan rekomendasi dan penjelasan bahasa petani secara lisan.
   - **Mode Huruf Besar Lapangan (`Aa+`):** Memperbesar skala tipografi (`TextScaler 1.14x`) dan ketebalan garis kontrol tanpa menyebabkan luapan tampilan (*overflow*) pada layar ponsel sempit (`360dp`).
   - **Mode Terang & Mode Rimbun Gelap:** Seluruh pasangan warna diuji memenuhi standar kontras WCAG AA (lihat [DESIGN.md](../DESIGN.md)).
4. **Peta Gudang OpenStreetMap & Lot Kolektif Kelompok Tani:**
   - Visualisasi lokasi petani dan gudang menggunakan `flutter_map` disertai rincian skor kelayakan fisik gudang (`0-100` anti-`NaN`) berdasarkan 6 ceklis fasilitas, jarak, kapasitas tersedia, tarif, dan status SRG.
   - Penggabungan panen petani kecil melalui kode gabung kelompok tani (`TANIJAYA`) dan pengajuan sewa ruang gudang maupun penawaran jual ke pembeli siaga (*Janji Beli*).
5. **Arsitektur Offline-First (Mode Simulasi Mandiri):**
   - Dilengkapi mesin hitung lokal (`lib/core/engine.dart`) dan penyimpanan skenario mandiri (`OfflineDemoStore`), sehingga APK tetap berfungsi penuh saat diuji tanpa koneksi internet atau tanpa server lokal, serta dapat dialihkan kapan saja ke server Go API melalui dialog **Koneksi Server**.

---

## Struktur Direktori `mobile/`

```text
mobile/
├── android/                        # Konfigurasi Gradle Android & ikon peluncur kustom (mipmap-*)
├── assets/images/                  # Aset ilustrasi hasil panen lokal (hero_harvest & crop_cluster)
├── lib/
│   ├── main.dart                   # Entrypoint aplikasi, pengatur tema Terang/Gelap, & skala teks Aa+
│   ├── core/
│   │   ├── api_client.dart         # Klien HTTP REST ke Go API, auto-probe USB, & OfflineDemoStore
│   │   ├── app_state.dart          # State sesi pengguna, preferensi tampilan, & kontrol suara TTS
│   │   ├── engine.dart             # Mesin rumus ekonomi pascapanen, peramalan 3 model, & skor gudang
│   │   ├── formatters.dart         # Pemformat mata uang Rupiah, kilogram, & label status
│   │   ├── models.dart             # Model data terketik (Stock, Warehouse, Lot, Demand, Decision)
│   │   └── theme.dart              # Sistem desain SimpanJualPalette & komponen UI bersama
│   ├── screens/
│   │   ├── landing_screen.dart     # Panggung utama, alat bantu lapangan, & kalkulator publik tanpa login
│   │   ├── auth_screen.dart        # Masuk 1-klik 4 akun demo, login email (termasuk Admin), & registrasi akun baru
│   │   ├── petani_shell.dart       # Ruang kerja Petani & Ketua Poktan (Stok, Gudang/Lot, Janji Beli)
│   │   ├── stock_decision_screen.dart # Evaluasi mendalam per stok, penjelasan bahasa petani, & ubah asumsi
│   │   └── role_dashboards.dart    # Dasbor khusus Pengelola Gudang, Pembeli Siaga, & Admin Sistem
│   └── widgets/
│       ├── price_forecast_chart.dart  # Grafik CustomPainter histori, pita prediksi, & garis impas
│       ├── warehouse_map_card.dart    # Kartu peta interaktif OpenStreetMap lokasi gudang Jawa Tengah
│       ├── role_app_bar.dart          # Bilah atas seragam lintas peran dengan kontrol Aa+, tema, & server
│       └── server_config_dialog.dart  # Dialog pengatur URL API Backend Go & sakelar Mode Offline
├── test/
│   └── widget_test.dart            # Uji akurasi rumus PRD 8.6, konversi GKP->GKG, & uji layout 360px Aa+
└── pubspec.yaml                    # Konfigurasi paket & dependensi Dart/Flutter
```

---

## Pustaka Pihak Ketiga & Lisensi

| Paket | Kegunaan | Lisensi |
|---|---|---|
| `flutter` & `cupertino_icons` | Kerangka kerja UI lintas platform | BSD-3-Clause / MIT |
| `http` | Komunikasi HTTP JSON dengan backend Go Modular Monolith | BSD-3-Clause |
| `shared_preferences` | Penyimpanan token sesi JWT & preferensi URL server/tampilan | BSD-3-Clause |
| `flutter_map` & `latlong2` | Peta interaktif lokasi gudang berbasis OpenStreetMap (ODbL) | BSD-3-Clause / Apache-2.0 |
| `flutter_tts` | Pembacaan suara hasil rekomendasi Bahasa Indonesia (`id-ID`) | MIT |
| `url_launcher` | Tautan langsung komunikasi tindak lanjut WhatsApp (`wa.me`) | BSD-3-Clause |

---

## Prasyarat & Cara Menjalankan

Pastikan **Flutter SDK (`>=3.24` / Dart `>=3.6`)** sudah terpasang di perangkat Anda.

### 1. Instalasi Paket & Verifikasi Kualitas Kode
```powershell
cd mobile
flutter pub get
flutter analyze --fatal-infos --fatal-warnings
flutter test
```

### 2. Menjalankan Aplikasi di Perangkat atau Emulator
- **HP Android Fisik via Kabel USB (Terhubung ke Backend Go Lokal `port 8080`):**
  ```powershell
  adb reverse tcp:8080 tcp:8080
  flutter run
  ```
- **HP Android Fisik via Jaringan Wi-Fi / LAN yang Sama:**
  ```powershell
  flutter run --dart-define=API_BASE_URL=http://<IP_LAN_KOMPUTER>:8080
  ```
- **Emulator Android Studio (AVD):**
  ```powershell
  flutter run
  ```
  *(Pada emulator Android, alamat default `http://10.0.2.2:8080` juga dapat dipilih langsung lewat ikon pengaturan server di pojok kanan atas aplikasi).*
- **Peramban Chrome (Demo Lintas Platform Cepat):**
  ```powershell
  flutter run -d chrome
  ```

### 3. Merakit Berkas Instalasi Android Rilis (`.apk`)
```powershell
# Rakitan standar (dilengkapi fallback Mode Simulasi Mandiri otomatis + pengatur URL di dalam aplikasi):
flutter build apk --release

# Rakitan terhubung ke server produksi sijul.web.id:
flutter build apk --release --dart-define=API_BASE_URL=https://sijul.web.id
```
Berkas hasil rakitan tersimpan di:
`mobile/build/app/outputs/flutter-apk/app-release.apk` (atau unduh `sijul-mobile-release.apk` pada halaman **GitHub Releases**).
