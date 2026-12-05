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

- **Kustomisasi karakter diperluas** (6 tab: Tubuh, Rambut, Baju, Celana, Sepatu, Tas).
  - Rambut: 10 model (Cepak, Panjang Terurai, Kuncir Kuda baru) dan 10 warna.
  - Topi/aksesori kepala: baseball, kupluk, ikat kepala, peci, headphone. Tidak dipakai bersama hijab.
  - Kacamata: 6 model. Baju: 8 model. Aksesori leher/dada: dasi, syal, tali ID card, medali.
  - Celana/rok: 7 model. Sepatu: 8 model dan 10 warna sepatu. Tas: 6 model.
- **Item langka ⭐ (terkunci 🔒).** Terbuka setelah akun meraih **Juara 1 sebanyak 3 kali**. Isi item langka:
  - Kulit Perak dan Emas, rambut Spike Neon dan Mohawk Api, warna rambut Biru dan Pink Neon.
  - Mahkota Emas, Topi Toga Juara, Visor Cyber, Jaket Juara Emas, Celana Neon Cyber.
  - Sepatu Roket, warna sepatu Emas dan Cyan Neon, Jetpack Roket, Jubah Juara, warna Emas Juara.
  - Juara 1 dihitung di mode balapan (bukan Ujian Tenang) dan hanya bila ada minimal satu lawan. Progres tampil di layar karakter dan di layar hasil.
  - Hitungan tersimpan per akun: di perangkat dan (online) di `users/<nama>/pub/wins`. Rules hanya mengizinkan angka naik.
  - Batasan: pengecekan di sisi klien. Murid yang paham DevTools bisa menembusnya. Untuk kosmetik ini dianggap cukup.
- **Sistem poin.** Poin ujian = (jumlah peserta - peringkat) x 10. Juara 1 dapat paling banyak, peringkat terakhir 0 poin. Contoh 16 peserta: juara 1 = 150, juara 2 = 140, juara 16 = 0. Ujian Tenang atau tanpa lawan = 0. Total poin per akun tampil di layar hasil dan layar karakter. Online tersimpan di `users/<nama>/pub/pts` (hanya boleh naik), offline di perangkat. Poin tiap ujian juga masuk rekap guru.
- **Podium juara.** Setelah ujian selesai (mode balapan dan Zona Sortir), podium 1-2-3 muncul di depan karakter dengan karakter juara berdiri di atas stand, ada konfeti dan lampu sorot. Kalau pemain masuk 3 besar, karakternya naik ke stand. Kotak hasil mulai dalam mode ringkas supaya podium terlihat; tombol 📋 / 🏆 untuk bolak-balik. Kalau pesaing lain belum selesai, klasemen ditandai sementara.
- **Guru memulai ujian serentak.** Alur baru: guru 📢 Kirim Kode Room, siswa memasukkan kode lalu menunggu di arena (soal disembunyikan). Guru memilih lama hitung mundur (5, 10, 15, 30 detik) dan menekan ▶️ Mulai Ujian untuk Semua. Semua siswa menghitung mundur ke waktu server yang sama, lalu mulai bersama. Panel guru menampilkan jumlah siswa yang sudah menunggu dan tombol ↩️ Batalkan Hitung Mundur. Siswa yang masuk setelah ujian berjalan tetap mendapat masa siap 2,5 detik. Kirim kode lagi untuk membuat sesi mulai baru. Tidak perlu mengubah rules.
- **Dunia kampus baru (gaya UE5 stylized PBR).** Tata letak organik: gerbang utama, boulevard, plaza bundar dengan air mancur dan monumen papan nama, tiga lab dan gerbang Taman berseberangan dengan sudut serong 15 sampai 30 derajat. Jalur batu berliku, taman bunga bertingkat, bangku, lampu taman, tempat sampah pilah, papan denah kampus, pohon rindang, palem, cemara, semak. Jalan raya dua jalur dengan bus sekolah, sedan, SUV, dan van yang berhenti saat pemain menyeberang di zebra cross; rambu sekolah dan batas kecepatan; pembatas trotoar. Gedung bertingkat dengan kolom, kaca besar, interior terlihat (meja, monitor menyala, rak server, lampu gantung), kisi-kisi, jembatan kaca, ramp kursi roda dengan handrail, jalur pemandu kuning timbul. Pencahayaan golden hour, peta lingkungan prosedural (PMREM), kabut hangat, debu cahaya dan daun melayang.
- **Tabrakan dan rute.** Pemain tidak lagi menembus gedung, pohon, bangku, atau air mancur. Jalan otomatis (klik tanah atau tombol Lab) memakai pencari rute A* sehingga memutar bangunan. Pintu, zona masuk, dan posisi keluar arena memakai titik kedatangan tiap gedung (`LABS[i].ax/az`).
- **Karakter.** Mata berlapis (iris bergradasi, pupil, kelopak, bulu mata), tangan dengan jari dan ibu jari, lutut yang menekuk saat berjalan. Segitiga per karakter turun sekitar 45 persen dibanding sebelumnya lewat sphere LOD.
- **Arena.** Debu cahaya emas semua mode, riak dan percikan air di Lompat Pulau, awan lembut di Menara, balok Jembatan menyala.
- Kode tampilan karakter kini 16 digit. Kode lama 13 digit tetap terbaca.

**Wajib:** tempel ulang `database.rules.json` ke tab Rules Realtime Database lalu Publish. Tanpa ini papan nilai online dan room Lomba Ketik ditolak (`PERMISSION_DENIED`).
