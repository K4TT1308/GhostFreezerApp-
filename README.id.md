<p align="center">
  <img src="banner.png" alt="Ghostfreeze" width="720">
</p>

<p align="center">
  <b>Bekukan app di latar belakang saat bermain. Pilih game, nyalakan switch, selesai.</b><br>
  <a href="README.md">🇬🇧 English</a> · <a href="CHANGELOG.md">Changelog</a>
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/⬇_Unduh-rilis_terbaru-7fd6ff?style=for-the-badge&labelColor=0e141c" alt="Unduh"></a>
</p>

---

## Apa itu Ghostfreeze?

Modul KernelSU / APatch / Magisk yang **membekukan app, bukan membiarkannya berjalan di latar belakang**. App yang beku tidak memakai CPU dan statusnya tetap tersimpan, jadi langsung lanjut saat dibuka lagi.

Pilih game yang kamu mainkan. Saat salah satunya dibuka, Ghostfreeze otomatis membekukan semua app pengguna lain yang sedang berjalan, lalu mencairkannya lagi setelah kamu keluar dari game.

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

## Pemasangan

1. [Unduh zip terbaru](../../releases/latest).
2. Buka manager root → **Modul** → pasang dari penyimpanan → pilih zip.
3. Reboot.
4. Buka **WebUI** modul, nyalakan switch utama, lalu pilih game di tab **Game**.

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
