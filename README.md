<p align="center"><img src="img/icon.svg" width="96" height="96" alt="Althom icon"></p>
<h1 align="center">Althom</h1>
<p align="center">Tunes your keyboard, mouse, display, GPU, CPU and RAM for gaming, and lightens slow PCs for everyday use.<br>Free, for 64-bit Windows 10 and 11. Made by <a href="https://www.empukjusilab.com/en">empukjusilab</a>.</p>
<p align="center"><strong><a href="https://github.com/rusydanpro/althom/releases/latest">Download Althom</a></strong> · <a href="#bahasa-indonesia">Bahasa Indonesia</a></p>

![Althom dashboard with game mode on](img/dashboard.png)

## What it does

**Game mode**

- **Keyboard:** SOCD for WASD or any pair of keys, key remapping, faster key repeat. Works with any keyboard.
- **Mouse:** 1:1 movement without acceleration on any mouse. DPI, polling rate and light colour on wired Logitech mice.
- **Display:** refresh rate, shadow brightness, contrast and colour vibrance.
- **GPU:** low latency, maximum performance and an FPS limit on NVIDIA cards.
- **CPU and RAM:** high performance power, priority for the game you pick, and a list of the apps using the most RAM.
- **Movement trainer:** measures how cleanly you switch from A to D or W to S. It never changes a key.

**Daily mode**, for slower PCs and laptops: fewer Windows visual effects, and background apps give way to the one you are using.

You choose which parts Althom may change. Original values are saved first and restored when you turn a mode off or close the app. The one exception is mouse lighting, because the old colour cannot be read.

![Althom keyboard page](img/keyboard.png)

## Install

1. Download `Althom-Setup` from the [latest release](https://github.com/rusydanpro/althom/releases/latest) and open it. It does not need administrator rights.
2. The installer is not code-signed yet, so Windows may show "Windows protected your PC". Choose **More info**, then **Run anyway**. You can compare the file with the SHA-256 on the release page first.

Althom can start with Windows. It opens minimised in the taskbar and resumes your last mode. Turn this on or off in Settings, where you can also switch between English and Indonesian.

## Good to know

- **Online games:** Counter-Strike 2 kicks players who use SOCD, so Althom pauses SOCD while CS2 is in front. Check the rules of any other online game before using SOCD or key remapping. Althom has not been tested with anti-cheat software yet.
- **A 60 Hz display stays a 60 Hz display.** Althom can reduce input delay, but it cannot create frames the panel is unable to show.
- **Not supported yet:** keyboard RGB, AMD and Intel GPU settings, and more than one monitor.
- **Privacy:** no account, no ads, and Althom sends nothing over the internet. Key presses are only read for SOCD, remapping and the trainer, and are never recorded.

This is an early version (0.1), tested on one PC so far. If something goes wrong, please [open an issue](https://github.com/rusydanpro/althom/issues).

## Bahasa Indonesia

Althom mengatur keyboard, mouse, layar, GPU, CPU, dan RAM untuk bermain game, dan meringankan PC lambat untuk pemakaian sehari-hari. Gratis, untuk Windows 10 dan 11 64-bit. Dibuat oleh [empukjusilab](https://www.empukjusilab.com).

**Cara pasang:** unduh `Althom-Setup` dari [rilis terbaru](https://github.com/rusydanpro/althom/releases/latest), lalu buka. Tidak perlu hak administrator. Pemasang ini belum ditandatangani, jadi Windows bisa menampilkan "Windows protected your PC". Pilih **More info**, lalu **Run anyway**.

- **Mode game:** SOCD dan tukar tombol untuk keyboard apa pun, gerakan mouse 1:1, warna dan refresh rate layar, latensi rendah di GPU NVIDIA, dan prioritas untuk game pilihanmu.
- **Mode harian:** efek visual Windows diringankan, dan aplikasi di latar mengalah pada yang sedang dipakai.
- **Latih gerak:** mengukur seberapa tajam kamu pindah dari A ke D atau W ke S, tanpa mengubah tombol.

Setelan asli disimpan sebelum diubah, lalu dikembalikan saat mode dimatikan atau Althom ditutup, kecuali warna lampu mouse. Althom bisa jalan sendiri saat PC menyala; nyalakan atau matikan di Setelan.

**Penting:** Counter-Strike 2 mengeluarkan pemain yang memakai SOCD, jadi Althom menjedanya selama CS2 di depan. Untuk game online lain, periksa aturannya dulu. Althom belum diuji dengan anti-cheat.

## License

Althom is free to use. © 2026 empukjusilab. It includes the Inter font (SIL Open Font License) and open source Rust crates; their licenses are listed in the `licenses` folder of the installed app.
