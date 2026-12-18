# PROMPT LANJUTAN PROYEK PISEE — UNTUK GPT LAIN

Salin seluruh prompt ini ke akun GPT lain, lalu lampirkan file ZIP **Pisee-Android-Source-v6-Apple-Music-Style.zip** (atau ZIP handoff yang menyertakan prompt ini). Jangan mulai dari nol dan jangan menganggap semua fitur dalam README otomatis sudah benar-benar bekerja. Audit source code terlebih dahulu.

---

## PERAN DAN TUJUAN

Bertindak sebagai senior Android engineer, Kotlin engineer, UI/UX engineer, dan build/release engineer. Kerjakan proyek Android bernama **Pisee** sampai menjadi repositori sumber yang rapi, konsisten, dan siap dibangun otomatis melalui GitHub Actions.

Pengguna ingin seluruh antarmuka Pisee memiliki kemiripan visual yang sangat tinggi dengan Apple Music: struktur layar, hirarki teks, ukuran, jarak, kartu album, tab bawah, mini-player, halaman Now Playing, lirik, antrean, halaman album/artis/playlist, pencarian, koleksi, menu, sheet, animasi, dan pengaturan. Target referensi visual: Apple Music iOS 26. Targetnya tampilan yang sedekat mungkin saat dibandingkan berdampingan pada ukuran layar dan versi sistem yang sama; jangan menjanjikan piksel 100% identik. **Jangan mengklaim “100% identik” atau “tidak ada perbedaan” sebelum ada bukti screenshot side-by-side dan pengujian di perangkat.** Jangan membuat janji yang tidak bisa dibuktikan.

Pisee harus tetap menjadi merek sendiri. Gunakan ikon orisinal Pisee dengan gradasi merah-pink `#FA243C` ke `#FA5C7C` dan not musik putih sebagai inspirasi, bukan logo atau aset proprietary Apple. Jangan mengambil font SF Pro atau aset Apple yang tidak memiliki izin redistribusi. Gunakan system font Android yang paling mendekati dan aset ikon orisinal/licensed.

## INPUT PROYEK

File lampiran adalah proyek sumber Pisee sebelumnya. Nama paket dan identitas yang wajib dipertahankan:

- Nama aplikasi: `Pisee`
- Application ID / package: `com.pisee.music`
- Bahasa UI utama: Bahasa Indonesia
- Platform: Android, Kotlin
- Pemutar online saat ini: GeckoView membuka `https://music.youtube.com/`
- Build otomatis: GitHub Actions menghasilkan APK terpisah untuk ABI arm64-v8a, armeabi-v7a, x86, dan x86_64 sebagai Artifact
- Jangan mewajibkan akun/login Pisee.

Ekstrak ZIP dan baca semua file terlebih dahulu. Audit khusus:

- `app/src/main/java/com/pisee/music/MainActivity.kt`
- `PlaybackService.kt`, `CarMediaLibraryService.kt`, `FloatingIslandService.kt`, `PiseeCastOptionsProvider.kt`
- seluruh isi `app/src/main/assets/pisee_apple_ui/`
- `AndroidManifest.xml`, seluruh resource ikon, Gradle, dan `.github/workflows/build-apk.yml`
- `README.md`, `FEATURE-MATRIX.md`, dan `INDONESIA-TRENDING.md`

Periksa apakah source yang ada benar-benar cocok dengan dokumentasi. Perbaiki fitur yang hanya berupa placeholder, handler kosong, tombol palsu, atau kode yang tidak terhubung. Jangan hanya mengubah README agar terlihat selesai.

## RISET REPOSITORI OPEN-SOURCE DAN LISENSI

Gunakan tautan berikut sebagai referensi nyata. Buka repositori, periksa source, screenshot, commit terakhir, dependensi, dan file lisensinya sebelum mengadaptasi kode. Jangan menganggap repositori berikut dibuat atau diterbitkan Apple.

1. Android Kotlin Apple Music Clone:
   https://github.com/igorqueirozzz/apple-music-clone
   - README menyebut Android, Kotlin, MVVM, Kotlin Flow, iTunes Search API, daftar rekomendasi, pencarian dan player dengan warna dinamis.
   - Daftar root yang terlihat tidak menunjukkan file LICENSE; anggap kode tidak boleh disalin sampai izin/lisensi yang sah ditemukan. Boleh dipakai sebagai referensi struktur/visual secara terbatas.

2. Shiny — Android music player bergaya Apple Music:
   https://github.com/lastdaytheOG/Shiny
   - Android, Kotlin, Jetpack Compose, Media3, katalog YouTube Music, lirik word-by-word, download/offline, Listen Together.
   - Repositori menampilkan lisensi GPL-3.0. Jika mengadaptasi atau menggabungkan kode, patuhi GPL-3.0 dan semua kewajiban distribusinya; jangan menyalin sebagian kode secara diam-diam atau mengabaikan lisensi.
   - Evaluasi apakah lebih baik mengambil pola arsitektur/komponen, atau melakukan migrasi UI Pisee secara terencana. Jangan menggabungkan dua aplikasi penuh secara membabi buta.

3. AMLV — Apple Music-like Lyrics View:
   https://github.com/dokar3/amlv
   - Jetpack Compose, tampilan lirik bergaya Apple Music, animasi, gradient fluid, fading edges, play/pause/seek.
   - Repositori menunjukkan Apache-2.0. Jika menggunakan atau mem-port kode, sertakan lisensi dan atribusi yang diwajibkan.

4. MyPlaylists — Apple Music clone iOS:
   https://github.com/aisultanios/MyPlaylists
   - Swift, UIKit, SwiftUI, MVVM/MVC; referensi perilaku dan layar iOS. Bukan kode Kotlin siap tempel. Verifikasi lisensi sebelum penggunaan source.

5. Apple Music UI (iOS community project):
   https://github.com/outsource-systems/music-app-ios
   - Referensi UI SwiftUI. Bukan source resmi Apple; verifikasi lisensi sebelum menyalin kode.

6. Dokumentasi resmi Apple MusicKit:
   https://developer.apple.com/musickit/
   https://developer.apple.com/documentation/musickit
   - Apple menyediakan MusicKit, Apple Music API, SDK dan dokumentasi integrasi. Apple tidak menyediakan source code penuh aplikasi Apple Music resmi. Jangan menulis atau menyatakan sebaliknya.

## ARAH ARSITEKTUR — PUTUSKAN BERDASARKAN AUDIT

Source saat ini menggunakan GeckoView dan UI JavaScript/CSS yang disuntikkan. Tentukan apakah kebutuhan kualitas UI lebih baik dipenuhi dengan:

A. mempertahankan GeckoView sebagai mesin pemutar tersembunyi dan mengganti UI dengan antarmuka native Jetpack Compose; atau
B. tetap memakai UI WebExtension khusus Pisee tetapi membangun ulang semua halaman sebagai aplikasi web satu halaman yang konsisten dan terhubung ke GeckoView melalui native bridge.

Jangan mengambil jalan pintas dengan hanya menyembunyikan elemen YouTube Music lalu membuat UI parsial. Pengguna tidak boleh melihat logo, tab, menu, banner Premium, branding, atau navigasi YouTube Music pada layar Pisee. Namun, pertahankan fungsi pemutar yang benar-benar dibutuhkan dan jangan mematikan sesi pemutaran secara tidak sengaja.

Jika memakai UI native Compose, buat bridge native ↔ GeckoView yang teruji untuk metadata lagu, artwork, playback state, seek, volume bila didukung, previous/next, queue, lyrics, dan event error. Bila data tidak tersedia, tampilkan status kosong yang jujur, bukan metadata palsu. Jangan mengklaim kontrol/fitur bekerja jika tidak tersambung ke pemutar.

## DESAIN PISEE — AUDIT DAN BANGUN ULANG SEMUA LAYAR

Gunakan screenshot Apple Music resmi terkini sebagai referensi visual yang dapat diakses secara sah. Periksa versi OS/perangkat yang sedang dijadikan target. Jika pengguna melampirkan screenshot, jadikan screenshot tersebut acuan utama. Buat matriks perbandingan dan ukur perbedaan layout.

Seluruh layar dan state berikut harus diperiksa satu per satu:

1. Beranda / Dengarkan Sekarang.
2. Jelajahi / Browse.
3. Radio.
4. Perpustakaan / Koleksi.
5. Pencarian dan hasil pencarian.
6. Halaman detail album.
7. Halaman detail artis.
8. Halaman playlist.
9. Mini-player.
10. Now Playing fullscreen.
11. Lyrics / tampilan lirik sinkron, termasuk highlight baris aktif dan animasi.
12. Queue / antrean dengan reorder, remove, play next, dan clear bila didukung.
13. Context menu dan bottom sheet.
14. Pengaturan, tema, equalizer, audio effects, impor, backup/restore.
15. Notifikasi dan lock-screen controls.
16. Empty state, loading state, offline/error state, permission prompts.

Detail desain yang harus konsisten:

- Hierarki tipografi, ukuran judul, berat font, baseline dan line-height.
- Spasi horizontal/vertikal dan safe-area/insets Android.
- Ukuran dan crop artwork; rasio cover; corner radius; shadow/elevation.
- Warna light/dark mode, aksen merah-pink Pisee, kontras dan status aktif.
- Tab bar bawah, selected state, label, ikon, mini-player, progress line.
- Now Playing: artwork, blur/gradient berdasarkan warna album, title/artist, favorite, AirPlay/Cast jika nyata, shuffle/repeat, seek, duration, lyrics dan queue.
- Transisi halaman, sheet, gesture, scroll, haptic feedback yang sesuai Android.
- Accessibility: content descriptions, touch targets, font scaling, contrast.
- Tidak boleh ada elemen YouTube Music yang terlihat.

Jangan sekadar menambah `backdrop-filter` lalu menyebut UI selesai. Buat komponen reusable dan design tokens yang konsisten. Pastikan tampilan tidak terpotong di layar kecil dan layar besar. Hormati edge-to-edge Android dan status/navigation bar.

## FITUR DAN KONTEN MUSIK

Pertahankan serta audit fitur berikut. Beri label status berdasarkan hasil pengujian, bukan klaim:

- Trending Indonesia harus menjadi blok utama pertama di Beranda, sebelum Global. Tampilkan ranking, artwork, judul, artis, refresh, cache, error/retry, dan waktu pembaruan.
- Jangan menampilkan hanya lagu luar negeri. Buat filter Indonesia / Global dan utamakan artis serta chart Indonesia.
- Apple Music RSS / iTunes Indonesia boleh menjadi sumber chart; jelaskan itu chart Apple Music Indonesia, bukan seluruh tren TikTok, YouTube Shorts, Spotify dan seluruh internet. Jika memungkinkan tambahkan sumber chart resmi lain dengan metode legal dan dokumentasi.
- Search lagu, album, artis, playlist; detail; queue; recently played; favorites; playlist lokal.
- Lirik LRCLIB tanpa API key bila tersedia; sinkron baris dan cache. Word-by-word hanya jika timestamp per kata benar-benar tersedia dari penyedia yang sah. Jangan mengarang data lirik.
- Impor M3U/M3U8/CSV dan playlist; jelaskan metadata yang tidak bisa didapat tanpa API pihak ketiga.
- Pemutar file lokal/offline untuk file milik pengguna; jangan mengambil/menembus DRM atau proteksi layanan streaming.
- Equalizer, bass, treble, reverb, 8D-like/panning, crossfade, playback speed: jelaskan sumber audio mana yang benar-benar diproses. Jangan mengaku mengolah audio YouTube jika engine tidak bisa mengakses PCM stream-nya.
- Sleep Timer, Recap, Streak, poster PNG, Backup/Restore.
- Android Auto, media notification, lock screen, background audio, audio focus, Bluetooth/headset actions.
- Dynamic Island-style overlay hanya jika izin Android dan service berjalan dengan benar; sediakan non-overlay fallback.
- Cast, Shazam, ListenBrainz/Listen Together: hanya aktif bila integrasinya betul. Jika memerlukan token, developer account, layanan backend atau perangkat khusus, buat penjelasan dan konfigurasi yang aman; jangan menaruh secret dalam source.

## IDENTITAS DAN IKON

- App label: Pisee.
- Package tetap `com.pisee.music`.
- Buat launcher icon vector/adaptive icon yang bersih: gradasi merah-pink `#FA243C` → `#FA5C7C`, not musik putih bergaya orisinal.
- Sediakan icon legacy fallback untuk launcher yang tidak mendukung adaptive icon.
- Jangan menampilkan logo YouTube Music atau logo Apple seolah-olah Pisee produk Apple.

## BUILD DAN GITHUB ACTIONS

Pertahankan dan periksa workflow GitHub Actions. Syarat:

- JDK 17, Android SDK, Gradle dan Android Gradle Plugin yang versi kompatibel.
- Sertakan Gradle Wrapper JAR yang valid atau generate dengan langkah yang benar dan teruji.
- Build harus menjalankan `./gradlew --no-daemon clean assembleDebug`.
- Jika mengunduh uBlock Origin, gunakan release resmi `gorhill/uBlock`, pilih Firefox signed XPI yang benar, verifikasi SHA-256 jika tersedia, lalu pastikan GeckoView benar-benar dapat menginstalnya. Jangan sekadar menyimpan XPI jika tidak dipakai.
- Upload Artifact `Pisee-Music-APK` yang berisi APK mandiri per ABI dan panduan pemilihannya.
- Pastikan workflow tidak memakai action version yang tidak valid atau belum ada. Sematkan versi action yang benar.
- Jangan pernah menyimpan API key, token, keystore atau password ke repository.
- Jika memungkinkan, siapkan debug APK dan release signing sebagai opsi terpisah; jangan mengklaim APK debug dapat update-in-place ke build dengan signature berbeda.

## PENGUJIAN WAJIB

Lakukan sebanyak mungkin secara nyata:

1. Jalankan `./gradlew clean assembleDebug` dan perbaiki semua compile error.
2. Jalankan lint/test bila konfigurasi memungkinkan.
3. Validasi JSON, XML, CSS, JavaScript, manifest, Gradle, YAML, dan permission.
4. Periksa semua tombol: tidak ada kontrol dekoratif tanpa aksi.
5. Uji start, playback, pause, next/previous, minimize, screen-off, notification, back, reopen.
6. Uji Trending Indonesia dengan internet gagal/berhasil, cache, refresh, artwork rusak, metadata kosong.
7. Uji layar Android kecil dan besar, portrait dan landscape jika didukung.
8. Jika bisa memakai emulator/screenshot, buat screenshot setiap layar dan bandingkan dengan referensi Apple Music. Catat perbedaan yang masih terlihat.
9. Uji bahwa YouTube Music original branding tidak tampil di layar Pisee.
10. Periksa lisensi semua dependensi dan kode yang diambil dari GitHub.

Jangan menyatakan build berhasil jika perintah build tidak benar-benar berhasil. Bedakan status: `Dibuat`, `Dikompilasi`, `Diuji di emulator`, `Diuji di perangkat fisik`, `Belum diuji`.

## OUTPUT YANG WAJIB DIKIRIM

Selesaikan pekerjaan sekarang dalam sesi ini. Jangan hanya memberikan tutorial atau potongan kode. Berikan:

1. ZIP repositori lengkap terbaru yang dapat diunggah ke GitHub.
2. Prompt/README pembaruan dan daftar perubahan.
3. Ringkasan arsitektur dan semua file yang diubah.
4. Tabel status fitur: berfungsi, parsial, memerlukan token/izin, belum dibuat.
5. Hasil build/test sebenarnya dan log error yang belum terselesaikan.
6. Instruksi ringkas untuk mengunggah ZIP ke GitHub dan mengambil Artifact APK.

Jangan meminta pengguna mengulang informasi yang sudah tersedia di prompt atau source ZIP. Jangan menunggu pekerjaan latar belakang. Jika ada bagian yang tidak mungkin, kerjakan bagian lain dan nyatakan batasannya dengan jelas.

---

## KONTEKS DAN KEINGINAN PENGGUNA

Pengguna memakai bahasa Indonesia santai dan ingin hasil langsung jadi, bukan tutorial panjang. Dia beberapa kali kecewa karena proyek sebelumnya mengklaim UI 100% identik Apple Music, padahal belum dibuktikan dan source belum dikompilasi. Karena itu:

- Jangan pernah mengklaim “sama persis 100%” tanpa screenshot pembanding dan pengujian nyata.
- Jangan memberikan ZIP yang hanya berisi README atau kode parsial.
- Jangan menghapus fitur lama tanpa alasan dan laporan.
- Jangan mengganti package name `com.pisee.music`.
- Prioritaskan kualitas UI seluruh halaman, bukan hanya home/Now Playing.
- Trending Indonesia harus muncul paling atas; global tetap ada sebagai kategori terpisah.
- Aplikasi harus bernama Pisee, bukan Apple Music atau YouTube Music.

Mulai dengan memeriksa ZIP yang dilampirkan. Lanjutkan dengan implementasi dan pengujian, bukan bertanya ulang.


## Update v2.6.0

This handoff includes the Apple Music iOS 26-inspired visual pass. Read `APPLE-MUSIC-IOS26-UI-REFERENCE.md`. It reworks Home, New/Baru, Radio, Library, Search, floating Liquid Glass navigation, mini-player, and Now Playing. It is not a 100% pixel clone and has not been verified side-by-side on a physical device. The app is still GeckoView-based and still uses YouTube Music behind the custom UI.


## Current state after UI pass

- JavaScript UI now uses Home / Baru / Radio / Perpustakaan / Cari tabs.
- Navigation is a floating Liquid Glass capsule for Home/Baru/Radio/Perpustakaan plus an independent Search glass button.
- Mini-player floats above the navigation.
- Home is compact and places Trending Indonesia first.
- Library is presented as Playlist, Artis, Album, Lagu, Diunduh destination rows.
- Apple Music iOS 26 references and links are documented in `APPLE-MUSIC-IOS26-UI-REFERENCE.md`.
- This pass is CSS/JS only for UI. It has not been rendered to screenshots or compared on a physical Android device.
