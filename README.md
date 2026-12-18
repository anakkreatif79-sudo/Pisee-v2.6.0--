# Pisee Music — Android source v2.6.0

Pisee adalah aplikasi Android Kotlin dengan GeckoView untuk menjalankan YouTube Music di balik antarmuka Pisee buatan sendiri. Bahasa desainnya terinspirasi Apple Music: tipografi sistem, kartu album membulat, glassmorphism, mini-player, dan layar Now Playing. Ini bukan replika piksel 100% dan tidak menyertakan aset atau font proprietary Apple.

- **Nama:** Pisee
- **Application ID:** `com.pisee.music`
- **Versi Android:** `1.5.0` (versionCode 6)
- **URL pemutar online:** `https://music.youtube.com/`
- **Minimum Android:** API 26 (Android 8.0)

## Fitur yang disertakan

- UI Pisee: Home, Baru, Radio, Perpustakaan, Cari, floating Liquid Glass navigation, mini-player, Now Playing, lirik, antrean, dan pengaturan. Tampilan v2.6 dirapikan mengikuti referensi Apple Music iOS 26. Seluruh elemen YouTube Music asli disembunyikan dari antarmuka; mesin pemutarnya tetap digunakan.
- GeckoView MediaSession bridge untuk notifikasi pemutar, layar kunci, dan kontrol Play/Pause/Next/Previous.
- uBlock Origin Firefox XPI resmi bertanda tangan diunduh oleh GitHub Actions (GitHub Releases dengan token, lalu Mozilla Add-ons sebagai cadangan). Jika kedua sumber menolak unduhan, build tetap berjalan tanpa uBlock; pemutar musik tetap dapat dibuka.
- Pemutar file audio lokal/offline melalui IndexedDB; pengguna memilih file sendiri.
- DSP file lokal: equalizer 6-band, preset Flat/Bass/Vocal/Treble/Lo-fi/Nightcore/Slowed+Reverb/8D-like, reverb, stereo panning, playback rate, volume, kompresor dinamis, dan crossfade 2–8 detik.
- **Trending Indonesia di posisi pertama Beranda:** feed chart Apple Music Indonesia Top 100 diambil otomatis tanpa API key, diperbarui saat aplikasi dibuka dan berkala; tersedia tombol muat ulang dan daftar hingga 100 lagu. Lagu dipilih akan dicari di YouTube Music untuk diputar. Rekomendasi katalog global diletakkan setelah chart Indonesia.
- Lirik sinkron baris dari LRCLIB tanpa API key apabila tersedia.
- Impor playlist M3U, M3U8, CSV; impor tautan layanan publik dengan metadata terbaik yang tersedia.
- ChordPro/lembar chord, transposisi semitone, dan deteksi triad berbasis spektrum yang masih eksperimental.
- Sleep Timer, Recap/Streak lokal, Poster Studio PNG, dan Backup/Restore untuk pengaturan, playlist, serta statistik Pisee.
- ListenBrainz scrobbling opsional untuk track lokal (memerlukan token yang dibuat pengguna).
- Android Auto browse/search lagu, album, dan artis dari Android MediaStore lokal.
- Dynamic Island-style overlay Android (memerlukan izin Tampil di atas aplikasi lain).
- Google Cast sender SDK dan pemilih perangkat; pemutaran di receiver tetap membutuhkan URL media yang kompatibel.
- Handoff ke aplikasi/situs Shazam untuk pengenalan lagu eksternal.

## Batasan yang perlu diketahui

1. **Equalizer, reverb, 8D-like, normalisasi kompresor, playback rate, dan crossfade hanya memproses file lokal yang diimpor.** Efek ini tidak menyisip ke aliran YouTube Music yang dilindungi.
2. Pisee tidak mengunduh atau melewati DRM/proteksi dari YouTube, Spotify, Apple Music, atau layanan streaming lain. Pemutaran offline berarti file audio yang dipilih pengguna sendiri.
3. Chart Indonesia memakai Apple Music RSS feed storefront `id` dengan iTunes Indonesia Top Songs sebagai fallback; ini adalah chart paling populer Apple Music Indonesia, bukan agregat semua viral TikTok/YouTube Shorts. YouTube menerbitkan chart lokal tersendiri, tetapi tidak menyediakan endpoint publik sederhana tanpa integrasi tambahan.
4. LRCLIB menyediakan lirik bertimestamp per baris atau teks biasa jika tersedia. Lirik karaoke per kata dan terjemahan otomatis tidak dijamin.
5. Deteksi chord otomatis adalah perkiraan spektrum triad dan dapat salah pada vokal, aransemen padat, tuning tidak standar, atau chord kompleks. ChordPro tetap lebih dapat diandalkan.
6. Android Auto menampilkan katalog file lokal MediaStore, bukan antrean YouTube Music dari GeckoView.
7. Google Cast menyiapkan SDK dan pemilih perangkat. Receiver harus dapat mengakses URL media kompatibel; Pisee tidak mengambil URL stream YouTube.
8. Shazam dibuka melalui aplikasi atau situs eksternal. Pengenalan di dalam aplikasi memerlukan ShazamKit Android SDK dan Apple Developer Token.
9. Impor tautan layanan pihak ketiga bersifat best-effort. Spotify oEmbed dapat hanya memberi metadata playlist; daftar penuh/playlist privat membutuhkan API dan otorisasi penyedia layanan.
10. ListenBrainz memerlukan token pengguna dan saat ini mencatat pemutaran lokal, bukan riwayat akun YouTube/Spotify.
11. Dynamic Island memerlukan izin overlay. Listen Together, podcast/SponsorBlock, dan sinkronisasi cloud belum disertakan pada versi ini.
12. Android/GeckoView dan kebijakan baterai produsen dapat membatasi proses latar belakang. Pemutaran tanpa jeda di semua perangkat tidak bisa dijamin.

## Build APK lewat GitHub Actions

1. Buat repositori GitHub baru.
2. Ekstrak ZIP, lalu unggah **seluruh isi folder proyek** ke root repositori (termasuk folder tersembunyi `.github`).
3. Commit ke branch `main` atau `master`.
4. Buka tab **Actions**, pilih workflow **Build Pisee Android APK**. Workflow juga dapat dijalankan manual melalui **Run workflow**.
5. Setelah workflow selesai, unduh Artifact **Pisee-Music-APK**. Artifact berisi dua APK terpisah: `Pisee-Music-armeabi-v7a.apk` (ARM 32-bit) dan `Pisee-Music-arm64-v8a.apk` (ARM 64-bit), beserta panduan.
6. Pilih **satu** APK sesuai ABI HP. Periksa bagian CPU / ABI di Device Info HW atau CPU-Z. Jangan pasang dua varian sekaligus.

Build menggunakan ABI splits: setiap APK hanya membawa library GeckoView untuk satu arsitektur. Ini menghindari ukuran APK gabungan yang membawa semua arsitektur sekaligus. Untuk Android Oreo, pilih `armeabi-v7a` bila perangkat 32-bit atau `arm64-v8a` bila perangkat 64-bit. `minSdk = 26` berarti batas minimum Android 8.0 Oreo.

Workflow memakai JDK 17, Gradle 9.3.1, Android SDK Platform 37.0 (API 37) / Build Tools 36.0.0, lalu menjalankan `assembleDebug`. Workflow mencoba mengambil XPI resmi uBlock Origin memakai token GitHub dan fallback Mozilla Add-ons. Jika kedua endpoint mengembalikan error (misalnya HTTP 403), build tidak dihentikan; APK tetap dibuat tanpa uBlock. Jika tersedia digest SHA-256 GitHub, digest tersebut diverifikasi. XPI juga diperiksa integritas ZIP, metadata tanda tangan Mozilla, dan ID ekstensi resmi sebelum dibundel. Gradle Wrapper JAR dibuat otomatis oleh workflow sebelum build.

## Perbaikan pemuatan layar dan native bridge

- Native message handler kini menerima `JSONObject` dari GeckoView, selain `Map`.
- Manifest ekstensi mencantumkan `geckoViewAddons`, yang diperlukan GeckoView untuk native messaging.
- Antarmuka Pisee mengirim sinyal `ui-ready` setelah shell benar-benar terpasang.
- Saat aplikasi dibuka, layar pemulihan tetap terlihat sampai antarmuka siap; bila belum siap dalam 18 detik, tersedia tombol **Coba lagi** alih-alih layar kosong.
- Build hanya menghasilkan APK ARM 32-bit dan ARM 64-bit untuk menghindari APK universal berukuran besar.

Pemeriksaan sintaks JavaScript serta parsing JSON, XML, YAML dan struktur file dapat dijalankan lokal. Build Android penuh belum dapat dijalankan di lingkungan ini karena Android SDK dan Gradle tidak tersedia; hasil compile akhir tetap harus diperiksa oleh GitHub Actions.

## Referensi UI dan prompt kelanjutan

- `REPOSITORY-REFERENCES.md` berisi referensi komunitas GitHub dan catatan lisensi.
- `APPLE-MUSIC-IOS26-UI-REFERENCE.md` mencatat sumber screenshot/referensi serta perubahan visual v2.6.
- `NEXT-GPT-PROMPT.md` berisi konteks lengkap agar pengerjaan dapat dilanjutkan di sesi GPT lain tanpa mengulang spesifikasi.

Catatan: repositori clone komunitas bukan source resmi Apple Music. Target desain Pisee adalah kemiripan visual tinggi dengan pengujian screenshot; jangan mengklaim identik 100% tanpa verifikasi di perangkat.
