<p align="center"><img src="img/icon.svg" width="96" height="96" alt="Althom icon"></p>
<h1 align="center">Althom</h1>
<p align="center">Tunes your keyboard, mouse, display, GPU, CPU and RAM for gaming, and lightens slow PCs for everyday use.<br>Free, for 64-bit Windows 10 and 11. Made by <a href="https://www.empukjusilab.com/en">empukjusilab</a>.</p>
<p align="center"><strong><a href="https://github.com/rusydanpro/althom/releases/latest">Download Althom</a></strong> · <a href="#bahasa-indonesia">Bahasa Indonesia</a></p>

![Althom dashboard with game mode on](img/dashboard.png)

## What it does

**Game mode**, for everything or only the parts you pick, such as just the mouse:

- **Keyboard:** SOCD for WASD or any pair of keys, key remapping, faster key repeat. Works with any keyboard.
- **Mouse:** 1:1 movement without acceleration on any mouse. DPI, polling rate and light colour on wired Logitech mice.
- **Display:** refresh rate, shadow brightness, contrast and colour vibrance. You can also bring out one colour, such as an enemy outline: pick it from the screen, pin it for later, or copy its code. **Only this code** changes nothing but the exact colour you chose, on the desktop and in offline games.
- **GPU:** low latency, maximum performance and an FPS limit on NVIDIA cards.
- **CPU and RAM:** high performance power, priority for the game you pick, and a list of the apps using the most RAM.
- **Network:** holds back Wi-Fi scans that can make ping jump, turns off Wi-Fi power saving, and checks whether lag comes from your Wi-Fi, your router or the internet. It cannot make your internet plan faster, and the Wi-Fi options have not been tested on a live Wi-Fi connection yet.
- **Sensitivity finder:** a one-minute aim test scores how well your sensitivity suits you, suggests a number and converts it for VALORANT, CS2, Apex Legends, Overwatch 2, Call of Duty and Fortnite. Althom reads your VALORANT sensitivity but never writes game files.
- **Movement trainer:** measures how cleanly you switch from A to D or W to S. It never changes a key.

**Safe game mode** is a separate, optional button. While VALORANT, CS2, Apex Legends or another competitive game is running, it releases SOCD, key remapping and the chosen colour, then brings them back once the game closes. It lowers the risk to your account, but does not guarantee anything.

**Daily mode**, for slower PCs and laptops: fewer Windows visual effects, and background apps give way to the one you are using.

**Works with other Empukjusi Lab apps:** they can show whether Althom is on and switch game mode with one click. This stays on your PC and never goes online. You can do the same from a shortcut with `althom.exe --nyala` (game mode on) and `althom.exe --mati` (off).

You choose which parts Althom may change. Original values are saved first and restored when you turn a mode off or close the app. The one exception is mouse lighting, because the old colour cannot be read.

![Choosing which parts join game mode](img/game-mode.png)

![Althom keyboard page](img/keyboard.png)

## Install

1. Download `Althom-Setup` from the [latest release](https://github.com/rusydanpro/althom/releases/latest) and open it. It does not need administrator rights.
2. The installer is not code-signed yet, so Windows may show "Windows protected your PC". Choose **More info**, then **Run anyway**. You can compare the file with the SHA-256 on the release page first.

**SOCD not working?** Open the Keyboard page: it says whether SOCD is on and lets you try it. Settings has a **Guide** with the next steps.

To update, open Settings and press **Check for updates**. Versions before 0.3.0 do not have this button, so download the installer once more. Your settings are kept.

Althom can start with Windows. It opens minimised in the taskbar and resumes your last mode. Turn this on or off in Settings, where you can also switch between English and Indonesian.

## Good to know

- **Online games:** Counter-Strike 2 kicks players who use SOCD, so Althom pauses SOCD while CS2 is in front. VALORANT has no clear official position on software SOCD, so using it there is at your own risk. Check the rules of any other online game before using SOCD or key remapping. Althom has not been tested with anti-cheat software yet.
- **A 60 Hz display stays a 60 Hz display.** Althom can reduce input delay, but it cannot create frames the panel is unable to show.
- **Highlighting a colour** applies to every display. Black, grey and white stay the same, but other colours can shift as well. With **Only this code** no other colour changes, but it covers the main display only, needs Windows 10 version 2004 or newer, uses some GPU, and always turns itself off while a competitive game is running. In games, use Windowed Fullscreen, because regular Fullscreen may ignore it.
- **Not supported yet:** keyboard RGB, AMD and Intel GPU settings, and more than one monitor.
- **Privacy:** no account, no ads, no tracking. Althom only goes online when you press **Check for updates**, which contacts GitHub, or **Check connection**, which pings your router and Cloudflare (1.1.1.1). It never reads your Wi-Fi name or location. Key presses are only read for SOCD, remapping and the trainer, and are never recorded.

This is an early version (0.7), tested on one PC so far. If something goes wrong, please [open an issue](https://github.com/rusydanpro/althom/issues).

## Bahasa Indonesia

Althom mengatur keyboard, mouse, layar, GPU, CPU, dan RAM untuk bermain game, dan meringankan PC lambat untuk pemakaian sehari-hari. Gratis, untuk Windows 10 dan 11 64-bit. Dibuat oleh [empukjusilab](https://www.empukjusilab.com).

**Cara pasang:** unduh `Althom-Setup` dari [rilis terbaru](https://github.com/rusydanpro/althom/releases/latest), lalu buka. Tidak perlu hak administrator. Pemasang ini belum ditandatangani, jadi Windows bisa menampilkan "Windows protected your PC". Pilih **More info**, lalu **Run anyway**.

- **Mode game:** untuk semuanya atau hanya bagian yang kamu pilih, misalnya mouse saja. Isinya SOCD dan tukar tombol untuk keyboard apa pun, gerakan mouse 1:1, warna dan refresh rate layar, latensi rendah di GPU NVIDIA, dan prioritas untuk game pilihanmu.
- **Koneksi:** menunda pencarian Wi-Fi yang bisa membuat ping melonjak, mematikan hemat daya Wi-Fi, dan mengecek apakah lag berasal dari Wi-Fi, router, atau internet. Kecepatan paket internetmu tidak bertambah, dan bagian Wi-Fi belum diuji pada Wi-Fi yang tersambung.
- **Mode game aman:** tombol terpisah yang boleh dipakai atau tidak. Selama VALORANT, CS2, Apex, atau game kompetitif lain berjalan, SOCD, tukar tombol, dan warna pilihan dilepas, lalu kembali setelah gamenya ditutup. Mengurangi risiko, bukan jaminan.
- **Mode harian:** efek visual Windows diringankan, dan aplikasi di latar mengalah pada yang sedang dipakai.
- **Cari sensitivitas:** uji bidik satu menit memberi skor kecocokan dan menyarankan angka, lalu memindahkannya ke game lain.
- **Warna pilihan:** satu warna, misalnya garis musuh, dibuat lebih terang atau menonjol. Warnanya bisa diambil dari layar, disimpan, dan disalin. Dengan **Hanya kode ini**, warna lain tidak berubah sama sekali; ini untuk desktop dan game offline, dan mati sendiri selama game kompetitif berjalan.
- **Latih gerak:** mengukur seberapa tajam kamu pindah dari A ke D atau W ke S, tanpa mengubah tombol.

**Terhubung dengan aplikasi Empukjusi Lab lain:** aplikasi lain bisa menampilkan status Althom dan menyalakan Mode game dengan sekali klik. Semuanya di PC-mu, tanpa internet. Dari pintasan juga bisa: `althom.exe --nyala` untuk menyalakan dan `althom.exe --mati` untuk mematikan.

**SOCD tidak bekerja?** Buka halaman Keyboard: di sana tertulis apakah SOCD aktif, dan kamu bisa mencobanya. Langkah berikutnya ada di **Panduan** di Setelan.

**Cara memperbarui:** buka Setelan, lalu tekan **Cek pembaruan**. Versi sebelum 0.3.0 belum punya tombol ini, jadi unduh pemasangnya sekali lagi. Setelanmu tetap tersimpan. Althom hanya terhubung ke internet saat tombol itu atau **Cek koneksi** ditekan. Cek koneksi mengirim ping ke router dan Cloudflare (1.1.1.1).

Setelan asli disimpan sebelum diubah, lalu dikembalikan saat mode dimatikan atau Althom ditutup, kecuali warna lampu mouse. Althom bisa jalan sendiri saat PC menyala; nyalakan atau matikan di Setelan.

**Penting:** Counter-Strike 2 mengeluarkan pemain yang memakai SOCD, jadi Althom menjedanya selama CS2 di depan. Sikap resmi VALORANT soal SOCD lewat aplikasi belum jelas, jadi risikonya ada di akunmu. Untuk game online lain, periksa aturannya dulu. Althom belum diuji dengan anti-cheat.

## License

Althom is free to use. © 2026 empukjusilab. It includes the Inter font (SIL Open Font License) and open source Rust crates; their licenses are listed in the `licenses` folder of the installed app.
