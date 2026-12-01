# 🕌 Knowledge Base: MasjidKU TV (Smart Digital Signage & Jadwal Sholat Android TV)

**MasjidKU TV** adalah aplikasi Android TV / STB digital signage & jadwal sholat masjid yang dikembangkan oleh **Ali Jaya Net** (Kotlin 2.0.0, Jetpack Compose for Android TV, Room SQLite Database, Media3 ExoPlayer RTSP, dan Embedded HTTP Server port `8080`).

---

## 1. Fitur Utama MasjidKU TV
1. **Jadwal Sholat Akurat & Presisi (`PrayerCalculator.kt`, `IndonesiaCityData.kt`):**
   - Mendukung metode hisab Kemenag RI, MWL, Umm al-Qura, ISNA, dll.
   - Koreksi menit (Ihtiyat) per waktu sholat (Subuh, Terbit, Dhuha, Dzuhur, Ashar, Maghrib, Isya).
   - Countdown adzan real-time, alarm adzan & suara buzzer/beep (`BuzzerSoundPlayer.kt`), countdown iqomah dinamis per waktu sholat, serta suara pengingat Imsak (`ImsakTtsPlayer.kt`).
   - **Mode Layar Redup / Standby / Auto-Off Sholat (`PrayerOverlays.kt`):** Layar otomatis meredup/gelap saat sholat berjamaah berlangsung agar tidak mengganggu kekhusyukan jamaah.

2. **Web Remote Control & Web Display (`LocalHttpServer.kt`, `WebDisplayHtml.kt` — Port `8080`):**
   - Server HTTP lokal tertanam di aplikasi Android TV: `http://[IP-TV]:8080`.
   - Pengurus DKM cukup membuka browser HP/Laptop di WiFi yang sama untuk mengatur seluruh konten masjid tanpa keyboard/mouse.
   - Dilengkapi **Keamanan Login & Proteksi PIN** (ubah PIN langsung dari browser HP atau lihat PIN di menu TV).
   - Mendukung **Multi-TV Mirror / Web Display Client** (`WebDisplayHtml.kt`): TV atau layar kedua dapat menampilkan mirror tampilan MasjidKU TV lewat browser/client.

3. **Model Tampilan, Tema & Jam (`HomeScreen.kt`, `SpecialMosqueLayouts.kt`, `PortraitMosqueLayouts.kt`, `AnalogClock.kt`):**
   - Mendukung berbagai layout eksklusif (Standard Klasik / Split Dashboard, Landscape Dual Column, Vertical Right Sidebar, Modern Minimalist, Elegant Clean, Grand Royal Mihrab, Cordoba Alhambra Moorish, Nabawi, serta dukungan orientasi Portrait & Landscape).
   - Kustomisasi **Jam Digital & Jam Analog**: 6 pilihan font (Default, Montserrat Bold, Orbitron 7-Segment, Bebas Neue, Cinzel Decorative, Poppins), 8 preset warna jam, format detik, serta opsi Jam Analog.

4. **Multi-Kamera RTSP CCTV & Background Live (`RtspCctvPlayerView.kt`):**
   - Mendukung kamera IP RTSP (Tapo, Hikvision, Dahua, Ezviz, BARDI, dll.) via Media3 ExoPlayer RTSP dengan fallback hardware/software decoder dan audio muting.
   - Mendukung banyak kamera CCTV, penjadwalan otomatis (saat kajian/sholat), carousel CCTV, dan **CCTV Live sebagai Background** di belakang jadwal sholat dengan contrast dimming.

5. **YouTube Live Streaming & Video Lokal (`LocalVideoPlayerView.kt`):**
   - Mendukung pemutaran video lokal dan siaran langsung YouTube (Official API / Autoplay Mute) untuk kajian, tabligh akbar, atau Mekkah/Madinah Live di area media utama.

6. **Pemutar Murottal 30 Juz & 50+ Qari (`MurottalAudioPlayer.kt`):**
   - Koleksi 114 surah dengan 50+ pilihan Qari (Al-Afasy, As-Sudais, Al-Ghamidi, dll.).
   - Penjadwalan otomatis sebelum adzan (misal 15 menit sebelum masuk waktu sholat) dan otomatis berhenti saat adzan tiba.

7. **WhatsApp Gateway & Telegram Bot (`WhatsAppGatewayManager.kt`, `TelegramBotManager.kt`):**
   - **WhatsApp Gateway (Fonnte / MPWA):** Pengingat otomatis petugas Jum'at (Khotib, Imam, Muadzin, Bilal) setiap Kamis (H-1) & Jum'at (Hari H) pukul 09:00 WIB, pengingat pemateri kajian, template pesan dinamis (`{nama_masjid}`, `{nama_petugas}`, `{peran}`, `{tanggal}`, `{judul_khutbah}`, `{waktu_sholat}`), cek status/kuota API dari Web Remote, dan broadcast manual 1-klik.
   - **Telegram Bot (`TelegramBotManager.kt`):** Rekap laporan kas, jadwal petugas Jum'at, dan notifikasi masjid ke Telegram.

8. **Informasi Masjid, Keuangan, Hadits & PHBI (`CarouselCards.kt`, `DailyHadithProvider.kt`, `PhbiHelper.kt`, `QrCodeUtils.kt`):**
   - **Laporan Kas Masjid:** Saldo terkini, total pemasukan, dan pengeluaran secara transparan.
   - **Petugas Sholat Jum'at:** Nama Khotib, Imam, Muadzin, Bilal, tanggal, dan judul khutbah (layout Column full-width agar nama panjang tidak terpotong).
   - **Infaq Digital QRIS & Rekening:** Upload gambar QRIS dan nomor rekening donasi langsung dari HP via Web Remote.
   - **Running Text (`RunningTextTicker.kt`), Hadits Harian, & Pengingat PHBI** (Hari Besar Islam).
   - **Auto-Start on Boot (`BootLauncherService.kt`, `BootReceiver.kt`):** Aplikasi otomatis terbuka saat Android TV/STB dinyalakan.

---

## 2. Panduan Pemecahan Masalah (Troubleshooting) MasjidKU TV
1. **Web Remote `http://[IP-TV]:8080` tidak bisa dibuka:**
   - Pastikan HP/Laptop berada di jaringan WiFi/LAN yang sama dengan Android TV/STB.
   - Pastikan aplikasi MasjidKU TV sedang terbuka di layar TV (server HTTP port `8080` berjalan di dalam aplikasi) dan cek IP TV yang tampil di layar TV.
   - Jika lupa PIN Web Remote, cek PIN langsung dari menu Pengaturan di layar TV (`SettingsDialog`).
2. **CCTV RTSP blank / macet / lag:**
   - Pastikan URL RTSP benar (contoh format Tapo/Hikvision/Dahua), codec kamera diset ke **H.264** (bukan H.265/HEVC jika STB tidak mendukung), dan gunakan stream sekunder (`sub-stream` / `stream2`) agar ringan di STB.
   - Pastikan TV dan NVR/IP Camera saling terjangkau di jaringan lokal.
3. **YouTube Live tidak memutar otomatis:**
   - Pastikan perangkat TV terhubung ke internet, YouTube API Key / ID video atau channel valid, dan gunakan mode autoplay mute jika WebView memblokir suara otomatis.
4. **Pengingat WhatsApp Petugas Jum'at tidak terkirim:**
   - Cek API Key Fonnte / konfigurasi MPWA di menu Web Remote, pastikan nomor HP petugas memakai format valid (`08...` atau `628...`), dan pastikan TV terhubung ke internet saat jadwal pengiriman (Kamis & Jum'at pukul 09:00 WIB).
5. **Jam / Jadwal Sholat meleset 1–2 menit:**
   - Periksa koordinat Latitude/Longitude kota di Pengaturan Web Remote dan sesuaikan koreksi menit (**Ihtiyat**) per waktu sholat.
6. **Build APK dari Source Code (`C:\Users\DELL\antigravity\MasjidKU-TV`):**
   - `.\gradlew.bat assembleRelease` untuk `.apk` atau `.\gradlew.bat bundleRelease` untuk `.aab` (ditandatangani dengan `masjidku-release-key.jks`, `minSdk 24`, `targetSdk 36`).
