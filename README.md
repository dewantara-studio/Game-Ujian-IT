# Asesmen Vokasi IT - Game Ujian IT

Sekolah 3D di browser: tiga ruang ujian (Hardware, Aplikasi & Desain, Jaringan & Keamanan) dan Lomba Kelas di Taman. Multiplayer real-time lewat Firebase Realtime Database + Anonymous Auth.

## Isi folder

| File | Fungsi |
|---|---|
| `index.html` | Game lengkap. Config Firebase sudah terisi. |
| `database.rules.json` | Rules untuk **Realtime Database**. Tempel utuh ke tab Rules. |
| `README.md` | Panduan ini. |

## Setup Firebase (urut, sekali saja)

1. **Aktifkan Anonymous Auth.** Console, Build, Authentication, Get started, tab Sign-in method, Anonymous, Enable, Save. Tanpa ini login ke server gagal total.
2. **Buat Realtime Database.** Console, Build, Realtime Database, Create Database. Pilih region. Pilih locked mode.
   - Menu ini **bukan** "Firestore Database". Firestore dan Realtime Database beda produk.
3. **Cek `databaseURL`.** Salin URL di atas tab Data. Cocokkan dengan `databaseURL` di `index.html` (cari `FIREBASE_CONFIG`). Beda? Ganti di `index.html`.
4. **Pasang rules.** Di halaman Realtime Database, buka tab Rules. Hapus isi lama. Tempel seluruh isi `database.rules.json`. Klik Publish.
   - Error `mismatched input '{' expecting {'function', 'import', 'service', 'rules_version'}` berarti kamu menempel ke Firestore. Pindah ke Realtime Database.
5. **Authorized domains.** Authentication, Settings, Authorized domains. Tambah `dewantara-studio.github.io`.

## Deploy ke GitHub Pages

1. Upload `index.html`, `database.rules.json`, `README.md` ke repo `Game-Ujian-IT`. Timpa file lama.
2. Settings, Pages, Source: branch `main`, folder `/ (root)`.
3. Buka `https://dewantara-studio.github.io/Game-Ujian-IT/`. Hard refresh (Ctrl+Shift+R).
4. Banner di layar login:
   - 🟢 Mode Online: sukses.
   - 🔴 Gagal terhubung (kode): ikuti tabel di bawah.

## Cara cek sukses

- Daftar akun. Console, Authentication, Users: muncul user Anonymous.
- Realtime Database, tab Data: muncul `users`, `sessions`, `rooms`.
- Kemandirian bot: 15 bot hanya muncul di mode offline. Online, hanya pemain asli yang tampil.
- Guru buat room, lalu Kirim. Murid yang online melihat pop-up room.

## Kode error di banner

| Kode | Penyebab | Perbaikan |
|---|---|---|
| `auth/operation-not-allowed` atau `auth/admin-restricted-operation` | Anonymous belum aktif | Langkah 1 |
| `auth/unauthorized-domain` | Domain belum diizinkan | Langkah 5 |
| `auth/api-key-not-valid...` | `apiKey` salah | Salin ulang config dari Project settings |
| `timeout` | SDK gagal dimuat, internet lambat, atau `databaseURL` salah | Cek Console browser (F12), langkah 3 |
| `PERMISSION_DENIED` | Rules belum dipublish di Realtime Database | Langkah 4 |

Detail lain: buka DevTools, tab Console. Cari `Firebase tidak tersedia:`.

## Catatan

- `apiKey` Firebase publik by design. Keamanan data ada di rules.
- Hash kode guru ada di `database.rules.json` dan `index.html`. Kalau repo publik, hash itu terlihat. Ganti dengan SHA-256 dari `vokasi-it-guru|KODEBARU` bila perlu, di kedua file.
- Akun yang dibuat saat offline tersimpan di perangkat saja dan tidak muncul di Firebase.

## Fitur baru

- **Guru ikut ke arena.** Setelah guru menekan 📢 Kirim, begitu ada siswa masuk arena, kamera guru otomatis pindah ke arena dan menyorot siswa itu. Tombol 🏟️ Masuk Arena & Awasi Siswa di Panel Pengawas melakukan hal yang sama kapan saja. Guru tetap tidak terlihat siswa.
- **Papan Nilai di taman.** Papan 3D di dekat titik awal. Tombol 🏆 Papan Nilai (menu Pilih Lab) berjalan ke sana. Papan menampilkan 8 nilai terbaik. Guru reset lewat Panel Pengawas, 🧹 Reset Papan Nilai. Online: tersimpan di node `scores`. Offline: tersimpan di perangkat.
- **Lomba Ketik (mode 7).** Siswa mengetik kalimat. Huruf biru = benar, merah = salah. Karakter maju ke finish sesuai progres. Nilai = akurasi ketikan (0-100). Guru bisa menempel teks sendiri (1 kalimat per baris) saat membuat room.
- Kata "Kampus" diganti "Sekolah".

**Wajib:** tempel ulang `database.rules.json` ke tab Rules Realtime Database lalu Publish. Tanpa ini papan nilai online dan room Lomba Ketik ditolak (`PERMISSION_DENIED`).
