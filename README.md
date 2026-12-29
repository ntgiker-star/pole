# Audio Timestamp Studio (Native Android)

Aplikasi native Android (Java + XML, tanpa dependensi eksternal / tanpa WebView) untuk melihat posisi lagu hingga **menit, detik, dan milidetik** (`MM:SS.mmm` dan format LRC `[MM:SS.cc]` / `<MM:SS.cc>`).

## Fitur Utama
- **Presisi Milidetik 60fps:** Jam besar `MM:SS.mmm` dengan interpolasi halus di atas `MediaPlayer` + `SEEK_CLOSEST` (API 26+).
- **Waveform Native:** Decoding audio lokal menggunakan `MediaExtractor` + `MediaCodec` ke grafik gelombang interaktif (tap/drag untuk seek, pinch-to-zoom & tombol `+` / `–` / `Reset`).
- **Kontrol Mikro:** Tombol lompat `-5s`, `-1s`, `-0.5s`, `-0.1s`, `-0.05s`, `-0.01s` hingga `+5s`.
- **Loop A–B:** Ulang bagian vokal pendek terus-menerus untuk mencari timing kata per kata.
- **Kecepatan Putar:** `0.25×`, `0.5×`, `0.75×`, `1×`, `1.25×`, `1.5×`, `2×`.
- **Pencatat Marker & Export:** Simpan marker dengan label opsional (tersimpan otomatis di `SharedPreferences`), tap marker untuk langsung lompat ke waktu tersebut, salin satu per satu atau semua, dan ekspor ke format **LRC**, **Enhanced (`<>`)**, **Presisi (`mmm`)**, atau **CSV** melalui penyimpanan sistem (`.lrc` / `.txt` / `.csv`).
- **Kompatibel Android 16:** `targetSdk 34`, `minSdk 23`, tanpa izin penyimpanan lama (menggunakan Storage Access Framework).

## Cara Build APK via GitHub Actions
1. Ekstrak seluruh isi ZIP ini lalu upload ke repository GitHub baru (pastikan `.github/workflows/build-apk.yml` ikut ter-upload).
2. Buka tab **Actions** → pilih workflow **Build Native APK** → tunggu sampai selesai (bisa juga klik **Run workflow** secara manual).
3. Download artifact **`AudioTimestampStudio-debug-apk`**, ekstrak, lalu install `app-debug.apk`.
