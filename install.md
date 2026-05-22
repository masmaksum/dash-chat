# Instalasi Dash Chat di HP Android

Dokumen ini menjelaskan langkah praktis untuk build dan install aplikasi **Dash Chat** ke perangkat Android dari source code repo ini.

## Prasyarat

Pastikan hal berikut sudah tersedia:

1. **Rust**, **pnpm**, dan **just** sudah terpasang.
2. Prasyarat **Tauri Android** (Android SDK/NDK, Java, dsb.) sudah siap.
3. Perangkat Android sudah mengaktifkan:
   - **Developer Options**
   - **USB Debugging**
4. Koneksi USB dari komputer ke HP aktif.

> Catatan: README utama repo juga mencantumkan kebutuhan instalasi Rust, pnpm, just, dan Tauri prerequisites.

## Langkah instalasi

Jalankan dari root repository:

### 1) Install dependency JavaScript

```bash
pnpm install
```

### 2) Build APK Android

```bash
just android build
```

Perintah ini akan menjalankan build APK Tauri Android. Output APK release universal berada di:

```text
src-tauri/gen/android/app/build/outputs/apk/universal/release/app-universal-release.apk
```

### 3) Install APK ke perangkat via ADB

```bash
just android install
```

Perintah ini memasang APK ke perangkat Android yang terhubung.

## Menjalankan mode development di Android (opsional)

Jika ingin menjalankan mode development langsung ke device:

```bash
just android dev
```

## Utilitas tambahan

### Uninstall aplikasi

```bash
just android uninstall
```

### Melihat log aplikasi di Android

```bash
just android logcat
```

## Troubleshooting singkat

1. **Device tidak terdeteksi**
   - Jalankan `adb devices` dan pastikan status perangkat `device`.
   - Konfirmasi prompt RSA debugging di HP.

2. **Gagal install karena konflik signature / versi lama**
   - Coba uninstall dahulu:
     ```bash
     just android uninstall
     ```
   - Lalu install ulang.

3. **Build gagal karena environment Android**
   - Periksa kembali Android SDK/NDK dan Java sesuai prasyarat Tauri Android.

## Informasi package aplikasi

Identifier aplikasi Dash Chat pada konfigurasi Tauri:

- `studio.darksoil.dashchat`
