<div align="center">

# BLOK'U OS v4.2

### Custom Android Launcher · Cyber-HUD · BLOK'U Keyboard IME

`BLOK'U OS v4.2 • SUBANG, ID`

[![Kotlin](https://img.shields.io/badge/Kotlin-1.9.24-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Compose](https://img.shields.io/badge/Jetpack%20Compose-BOM%202024.06-22D3EE?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/jetpack/compose)
[![Android](https://img.shields.io/badge/Android-10%2B%20%7C%20minSdk%2024%20%7C%20targetSdk%2034-34D399?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![Gradle](https://img.shields.io/badge/Gradle-8.7%20%7C%20AGP%208.5.2-F59E0B?style=for-the-badge&logo=gradle&logoColor=white)](https://gradle.org)
[![CI](https://github.com/uwae206-dev/bloku-launcher/actions/workflows/android-build.yml/badge.svg)](https://github.com/uwae206-dev/bloku-launcher/actions/workflows/android-build.yml)

</div>

---

<table align="center">
  <tr>
    <td align="center" width="50%"><b>HomeScreen · Android 10</b><br/><img src="https://user.uploads.dev/file/e786c60a1eddc1342c63efb997a4a235.png" width="240" alt="BLOK'U OS v4.2 HomeScreen" /></td>
    <td align="center" width="50%"><b>BLOK'U Keyboard · IME</b><br/><img src="https://user.uploads.dev/file/749614a3bdcad3f5980259853bfd0275.png" width="240" alt="BLOK'U Keyboard IME" /></td>
  </tr>
</table>

> Launcher Android kustom berbasis **Kotlin + Jetpack Compose**, dengan HUD neon, X-Cluster poligonal, indikator jaringan yang bisa diatur, wallpaper kustom, ikon aplikasi seragam, AI Core BYO, dan **keyboard sendiri (BLOK'U Keyboard IME)**. Dibangun otomatis menjadi APK debug lewat GitHub Actions.

---

## ▸ Sorotan Fitur

| Fitur | Penjelasan |
| :--- | :--- |
| **Header HUD** | Jam besar (Electrolize), baterai asli `BatteryManager`, indikator `4G / 5G / 3G / 2G / AUTO`, VPN, Wi-Fi, waveform animasi, dan cuaca. Ikon status rata kanan; status bar Android bisa disembunyikan agar tidak ganda. |
| **X-Cluster Poligonal** | 5 zona interaktif (Telepon, Musik, Pesan, Sosmed, File Manager) dengan hit-box ray-casting `polyContains` dan efek border neon. |
| **BLOK'U Keyboard** | IME bergaya keyboard laptop: baris angka, QWERTY, **CTRL / ALT / SHIFT sticky**, tombol panah, TAB/ESC/HOME/END/DEL, shortcut sekali ketuk (`CTRL+A/C/V/X/Z/Y`) serta `Ctrl+<huruf>` lewat `sendKeyEvent` asli. Compose di dalam `InputMethodService` dengan `ViewTreeLifecycleOwner` + `ViewTreeSavedStateRegistryOwner`. |
| **Ikon Kustom** | 20 package populer Indonesia (WhatsApp, TikTok, Shopee, Gojek/GoPay, DANA, Tokopedia, dst.) memakai glyph neon BLOK'U yang seragam; sisanya fallback ke ikon `PackageManager`. |
| **Wallpaper Kustom** | Default / Sistem / 3 Preset / Galeri (downscale ≤1440px + JPEG ke `filesDir`), scrim gelap adjustable, dan tombol terapkan ke wallpaper OS. |
| **Tipografi Bundled** | Bahianita Regular (wordmark), Electrolize (jam & label status), Chakra Petch 600/700 (UI) — font statis lokal berlisensi OFL 1.1, tanpa fetch saat runtime. |
| **BLOK'U AI Core (BYO)** | Endpoint milik sendiri: mode OpenAI (`/chat/completions`) atau Custom/Raw dengan header auth opsional/kustom. Tidak ada kunci API hardcoded; kunci tersimpan lokal di perangkat. |
| **Play Store Aman** | `openPlayStore()` berlapis: launch intent → `market://details` → `market://search` → web, lengkap dengan `try/catch` + Toast. |
| **Android 10 Ready** | `minSdk 24`, `targetSdk 34`, JDK 17, `usesCleartextTraffic` untuk endpoint AI lokal/LAN, dan `TelephonyCallback` API 31+ dipisah dari jalur API 29. |

---

## ▸ Build Otomatis (GitHub Actions)

Cukup **dua file** di root repository:

1. Arsip project `BlokuLauncher-*.zip` (satu saja — hapus ZIP lama jika ada)
2. `.github/workflows/android-build.yml`

Workflow akan mengekstrak ZIP bila folder `BlokuLauncher/` belum ada, lalu menjalankan:

```bash
cd BlokuLauncher
./gradlew assembleDebug --no-daemon --stacktrace
```

Artefak **`BlokuLauncher-debug`** (`app-debug.apk`) siap diunduh dari tab **Actions** → run terbaru. Gradle wrapper 8.7 (`gradlew`, `gradlew.bat`, `gradle-wrapper.jar`) sudah disertakan, dengan fallback bootstrap bila jar belum ter-commit.

<p align="center">
  <a href="https://github.com/uwae206-dev/bloku-launcher/actions"><img src="https://img.shields.io/badge/Unduh%20APK-Actions%20Artifact-22D3EE?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Actions" /></a>
</p>

---

## ▸ Install & Aktivasi

1. Unduh `app-debug.apk` dari artefak GitHub Actions.
2. Install di HP Android 10+, tekan **Home**, pilih **BLOK'U Launcher**.
3. Buka **Pengaturan Launcher** untuk tema (Cyber HUD / Aurora), jam 12/24, lokasi, indikator jaringan, wallpaper, dan status bar Android.
4. Untuk keyboard: *Pengaturan › Bahasa & Input › Keyboard layar › Kelola keyboard* → aktifkan **BLOK'U Keyboard** → pilih sebagai metode input. Atau buka layar **BLOK'U** di home lalu ketuk **Pilih BLOK'U Keyboard** (atau *Quick Settings → BLOK'U Keyboard*).
5. Buka kolom teks apa pun (mis. *PESAN* atau *AI Core*) untuk mencoba mengetik, **CTRL+panah / Ctrl+A/C/V/X/Z/Y**, atau tombol shortcut sekali ketuk.

---

## ▸ Struktur Project

```text
BlokuLauncher/
├── app/
│   ├── src/main/
│   │   ├── AndroidManifest.xml        # HOME activity + BIND_INPUT_METHOD service
│   │   ├── java/com/bloku/launcher/   # 18 file Kotlin (Compose + IME + AI client)
│   │   └── res/
│   │       ├── font/                  # Bahianita, Electrolize, Chakra Petch
│   │       ├── xml/method.xml         # metadata IME + settingsActivity
│   │       └── mipmap-*/              # icon launcher 5 densitas
│   └── build.gradle.kts
├── gradlew / gradlew.bat / gradle/wrapper/
├── build.gradle.kts / settings.gradle.kts
└── README.md                          # dokumentasi teknis lengkap
```

Komponen utama: `MainActivity.kt`, `HomeScreen.kt`, `XCluster.kt`, `AppDrawer.kt`, `QuickSettings.kt`, `AppScreens.kt`, `BlokuImeService.kt`, `BlokuKeyboardSettingsActivity.kt`, `BlokuWallpaper.kt`, `BlokuIconOverride.kt`, `BlokuPrefs.kt`, `BlokuFonts.kt`, `NetworkStatus.kt`, `AiCoreClient.kt`.

---

## ▸ Catatan Privasi & Izin

| Izin / Data | Tujuan |
| :--- | :--- |
| `QUERY_ALL_PACKAGES` | Menampilkan seluruh aplikasi di App Drawer |
| `READ_PHONE_STATE` | Hanya diminta saat mode jaringan **AUTO** dipilih, untuk label 4G/5G/3G/2G |
| `SET_WALLPAPER` | Menerapkan wallpaper pilihan ke wallpaper sistem |
| `INTERNET` | Hanya dipakai jika pengguna mengisi endpoint AI sendiri di AI Core |

Preferensi, catatan, wallpaper kustom, dan kunci API tersimpan lokal di perangkat. Tidak ada telemetry, tidak ada kunci hardcoded, dan tidak ada gambar yang diunggah.

---

## ▸ Lisensi & Komponen Pihak Ketiga

| Komponen | Asal | Lisensi | Status |
| :--- | :--- | :--- | :--- |
| Kode Kotlin/Compose, XML, ikon & SVG BLOK'U | Original proyek ini | Bebas digunakan oleh pemilik proyek | 100% buatan sendiri |
| Bahianita Regular | The Bahianita Project Authors | **SIL OFL 1.1** | Gratis (komersial OK) |
| Electrolize Regular | Cyreal | **SIL OFL 1.1** | Gratis (komersial OK) |
| Chakra Petch 600 / 700 | The Chakra Petch Project Authors | **SIL OFL 1.1** | Gratis (komersial OK) |
| Gradle wrapper 8.7 | Gradle Project | **Apache 2.0** | Gratis (komersial OK) |
| AndroidX / Jetpack Compose / Material Icons / Kotlin / AGP | Android Open Source & JetBrains | **Apache 2.0** | Dependensi build standar, bukan kode disalin |

**Tidak ada** komponen berbayar, proprietari, ad SDK, analytics, Google Play Services, atau aset berlisensi terbatas. Semua pihak ketiga di atas adalah open-source gratis; syaratnya hanya menyertakan notice hak cipta & lisensi saat mendistribusikan (sudah dipenuhi lewat `app/src/main/assets/FONT-LICENSES.txt`, `src/fonts/OFL-*.txt`, dan header Apache di `gradlew`). Teks lengkap OFL 1.1 ada di `src/fonts/OFL-*.txt`.

---

<p align="center">
  <b>BLOK'U OS v4.2</b> · Subang, ID · Dibangun dengan Kotlin & Jetpack Compose<br/>
  Font: Bahianita, Electrolize, Chakra Petch — lisensi <a href="https://openfontlicense.org/">SIL OFL 1.1</a>
</p>
