<p align="center">
  <img src="banner.png" alt="Ghostfreeze" width="720">
</p>

<p align="center">
  <b>Bekukan app di latar belakang saat bermain. Pilih game, nyalakan switch, selesai.</b><br>
  <a href="README.md">English</a> · <a href="CHANGELOG.md">Changelog</a>
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Unduh-rilis_terbaru-7fd6ff?style=for-the-badge&labelColor=0e141c" alt="Unduh"></a>
</p>

---

## Apa itu Ghostfreeze?

Modul KernelSU / APatch / Magisk yang **membekukan app, bukan membiarkannya berjalan di latar belakang**. App yang beku tidak memakai CPU dan statusnya tetap tersimpan, jadi langsung lanjut saat dibuka lagi.

Pilih game yang kamu mainkan. Saat salah satunya dibuka, Ghostfreeze otomatis membekukan semua app pengguna lain yang sedang berjalan, lalu mencairkannya lagi setelah kamu keluar dari game.

## Cara pakai (gampang banget)

**Bayangkan begini:** HP-mu itu rumah, dan app-app itu orang yang ngobrol berisik di belakang. Saat kamu main game, kamu butuh tenang. **Ghostfreeze menyuruh mereka tidur** selama kamu main, lalu **membangunkan mereka** lagi setelah kamu selesai. Jadi game-mu lebih lancar dan tidak ada yang rebutan tenaga HP.

Kamu cuma perlu lakukan 5 langkah ini, **sekali saja**:

**1. Unduh**
[**Tekan di sini untuk mengunduh**](../../releases/latest), lalu unduh file `Ghostfreeze-vX.X.zip`. Tidak usah dibuka atau diekstrak.

**2. Pasang**
Buka aplikasi **KernelSU** → tekan menu **Modul** → tekan tombol **+** (pasang dari penyimpanan) → pilih file zip tadi → tunggu sampai selesai → tekan **Reboot**.

**3. Buka Ghostfreeze**
Setelah HP menyala: **KernelSU → Modul → cari Ghostfreeze** → tekan tombol **WebUI** di kartunya (ikon seperti jendela web). Halaman Ghostfreeze akan terbuka.

**4. Nyalakan**
Di pojok kanan atas ada **switch** (saklar). Tekan sampai warnanya **biru** dan tulisannya **AKTIF**. Di bawah tulisan "Ghostfreeze" harus ada tulisan **● daemon berjalan**.

**5. Pilih game-mu**
Tekan tab **Game**, cari game yang kamu mainkan, lalu **geser tombolnya sampai biru**. Selesai!

### Terus gimana pas main?

- **Buka game-mu** → app-app lain otomatis "tidur".
- **Keluar dari game** → semuanya bangun lagi seperti biasa.

Kamu tidak perlu menekan apa-apa lagi. Semua jalan sendiri.

### Ada app yang jangan sampai tidur? (misalnya musik)

Tekan tab **Pengecualian**, cari app-nya, geser tombolnya sampai biru. App itu **tidak akan pernah dibekukan**.

### Pertanyaan yang sering muncul

- **Kok WhatsApp tidak bunyi pas aku main?** Karena dia sedang tidur. Pesannya akan masuk setelah kamu keluar dari game.
- **Kok tidak ada yang terjadi?** Cek dua hal: switch kanan atas sudah **biru**, dan ada tulisan **● daemon berjalan**. Kalau masih tidak jalan, coba **reboot** lalu cek lagi.
- **Ada app yang jadi error setelah dibangunkan?** Masukkan app itu ke tab **Pengecualian**.
- **Mau berhenti memakainya?** Matikan switch kanan atas, atau matikan modulnya di KernelSU.
- **Mau ganti bahasa?** Tekan ikon pengaturan (gir) di pojok kanan atas, lalu pilih **Bahasa**: Otomatis, Indonesia, atau English.
- **Bingung dengan menu Pengaturan?** Biarkan saja seperti semula. Pengaturan bawaannya sudah pas.
- **Ada yang rusak?** Buka **Pengaturan (ikon gir) → Salin laporan**, lalu kirim hasilnya ke aku di Telegram atau tulis di tab Issues.

> Pakai **Magisk** atau **APatch**? Cara pasangnya sama (Modul → pasang dari penyimpanan → reboot). Bedanya, Magisk tidak punya WebUI bawaan, jadi buka WebUI-nya lewat aplikasi **MMRL**.

## Tampilan aplikasi

<table align="center">
  <tr>
    <td align="center" width="50%"><img src="ss-game.png" width="240"><br><b>Game</b><br>Tambah game yang diinginkan.</td>
    <td align="center" width="50%"><img src="ss-freeze.png" width="240"><br><b>Freeze</b><br>Tambahkan aplikasi yang ingin dibekukan saat bermain game.</td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="ss-except.png" width="240"><br><b>Pengecualian</b><br>Pilih app yang ingin tetap berjalan walau sedang bermain game.</td>
    <td align="center" width="50%"><img src="ss-settings.png" width="240"><br><b>Bahasa dan pengaturan</b><br>Ganti bahasa lewat ikon pengaturan (gir) di pojok kanan atas, lalu pilih Bahasa: Otomatis, Indonesia, atau English.</td>
  </tr>
</table>

## Fitur

- 🎮 **Mode game**: buka game dari daftar Game, semua app pengguna lain yang berjalan otomatis dibekukan. Keluar dari game, semuanya kembali.
- ❄️ **Daftar Freeze** (opsional): app yang dibekukan setiap masuk latar belakang, dengan jeda singkat (default 3 detik).
- 🛡️ **Daftar Pengecualian**: app yang tidak pernah dibekukan (musik, navigasi, dll). Selalu menang atas daftar lain.
- 🧩 **App terlindungi**: launcher, keyboard, SystemUI, dialer, Play Services, dan manager root tidak akan pernah dibekukan.
- 📱 **WebUI** dengan daftar app otomatis, pencarian, dan toggle per app. Tidak perlu mengetik nama paket.
- 🌐 **Bahasa Indonesia dan Inggris**, otomatis mengikuti bahasa sistem atau diatur manual.
- 🔘 **Tombol Action** di manager untuk menyalakan atau mematikan modul.
- 🪵 **Log dan laporan bug bawaan**: satu ketukan untuk menyalin semua yang dibutuhkan.

## Kebutuhan

- Android 10 ke atas
- **KernelSU** (WebUI bawaan), **APatch**, atau **Magisk** (buka WebUI lewat [MMRL](https://github.com/MMRLApp/MMRL) / KsuWebUI, atau pakai CLI)

> Diuji di KernelSU. APatch dan Magisk seharusnya jalan tapi belum diuji; laporan sangat diterima.

## Cara kerja

| Bagian | Fungsi |
|---|---|
| Deteksi | Membaca app di depan dari event log sistem (pindah ke polling kalau gagal) |
| Pembekuan | Freezer `cgroup` jika kernel mendukung, kalau tidak `SIGSTOP` / `SIGCONT`; force-stop opsional |
| Mode game | Membekukan semua app pihak ketiga yang berjalan (bukan app sistem) kecuali daftar Pengecualian |
| Overlay diabaikan | File picker, share sheet, dialog izin, dan popup Play Services tidak dianggap "keluar" dari app |

## Pengaturan

| Pengaturan | Pilihan |
|---|---|
| Bahasa | Otomatis / Indonesia / English |
| Mode game | Aktif / Mati |
| Bekukan semua app saat mode game | Aktif / Mati |
| Jeda freeze | 0 – 10 detik |
| Deteksi | Auto / Event / Poll |
| Metode freeze | Auto / SIGSTOP / Force-stop |
| Level log | Mati / Normal / Debug |

## Perintah terminal

```sh
su -c ghostfreeze status
su -c ghostfreeze add game <paket>      # juga: freeze, except
su -c ghostfreeze remove game <paket>
su -c ghostfreeze enable | disable
su -c ghostfreeze report                # tempel ke laporan bug
```

## Perlu diketahui

- App yang beku **tidak menerima notifikasi** sampai kamu keluar dari game. App yang harus tetap hidup, taruh di daftar Pengecualian.
- Tanpa cgroup freezer, dipakai `SIGSTOP`. Beberapa app bisa bermasalah saat dibekukan; mohon dilaporkan.
- App multi-user / work profile belum didukung.

## Melaporkan bug

Buat issue dan tempel hasil **WebUI → Pengaturan → Salin laporan** (atau `su -c ghostfreeze report`). Isinya versi modul, info perangkat, pengaturan, daftar app, dan baris log terakhir.

## Kredit dan lisensi

Dibuat oleh **SEiskyuiso**. Berlisensi [GPL-3.0](LICENSE).

---

<p align="center">
  <b>Sudah selesai membaca? Tinggal unduh </b><br><br>
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Unduh-rilis_terbaru-7fd6ff?style=for-the-badge&labelColor=0e141c" alt="Unduh"></a>
</p>
