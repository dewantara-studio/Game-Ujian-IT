# Asesmen Vokasi IT - Game Ujian IT

Kampus 3D di browser: tiga ruang ujian (Hardware, Aplikasi & Desain, Jaringan & Keamanan) dan Lomba Kelas di Taman. Multiplayer real-time lewat Firebase Realtime Database.

## Isi folder

| File | Fungsi |
|---|---|
| `index.html` | Game lengkap. Config Firebase sudah terisi. |
| `database.rules.json` | Rules untuk **Realtime Database** (bukan Firestore). |
| `README.md` | Panduan ini. |

## Setup Firebase (sekali saja)

1. **Buat Realtime Database.** Console, Build, Realtime Database, Create Database. Pilih region.
2. **Cek `databaseURL`.** Salin URL di bagian atas tab Data. Cocokkan dengan nilai `databaseURL` di `index.html` (cari `FIREBASE_CONFIG`). Beda? Ganti di `index.html`.
3. **Pasang rules.** Realtime Database, tab Rules. Tempel isi `database.rules.json`. Klik Publish. Jangan tempel ke Firestore: formatnya beda dan akan error `mismatched input '{'`.
4. **Aktifkan Anonymous Auth.** Authentication, Sign-in method, Anonymous, Enable.
5. **Authorized domains.** Authentication, Settings, Authorized domains. Tambah `dewantara-studio.github.io`.

## Deploy ke GitHub Pages

1. Upload `index.html`, `database.rules.json`, `README.md` ke repo `Game-Ujian-IT`.
2. Settings, Pages, Source: branch `main`, folder `/ (root)`.
3. Buka `https://dewantara-studio.github.io/Game-Ujian-IT/`. Hard refresh (Ctrl+Shift+R).
4. Cek banner di layar login: **"Mode Online"** berarti sukses. **"Mode Simulasi Offline"** berarti Firebase belum terhubung.

## Kalau masih offline

Buka DevTools, tab Console. Cari `Firebase tidak tersedia, memakai mode offline:`. Penyebab umum:

- `databaseURL` salah atau beda region.
- Anonymous Auth belum aktif.
- Domain GitHub Pages belum masuk Authorized domains.
- Rules belum di-publish di Realtime Database.

## Catatan keamanan

- `apiKey` Firebase publik by design. Keamanan data ada di rules.
- Hash kode admin ada di `database.rules.json`. Kalau repo publik, hash itu terlihat. Ganti hash dengan SHA-256 dari kode admin baru bila perlu.
