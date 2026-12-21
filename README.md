<div align="center">

<img src="docs/images/icon.png" width="112" alt="Archiv Player icon">

# Archiv Player

**A fast, no-nonsense desktop music player for your own music collection.**<br>
Classic column browser, smart playlists, a mini player, tag editing and automatic updates.<br>
For Windows and Linux, in 10 languages. Free.

[**⬇ Download the latest version**](https://github.com/RonnyDi/Archiv-releases/releases/latest)
&nbsp;·&nbsp; [All releases](https://github.com/RonnyDi/Archiv-releases/releases)
&nbsp;·&nbsp; [Nederlands](#nederlands)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/main-dark.png">
  <img src="docs/images/main-light.png" alt="Archiv Player: column browser with genres, artists and albums above the track list" width="100%">
</picture>

</div>

## Why Archiv Player?

Archiv Player is made for people who keep their music as **files**: MP3, FLAC, M4A, OGG, WMA and more, on a disk or a NAS. No streaming service, no account, no ads, no cloud.
Point it at your music folder and you get a familiar, quick way to browse, play and tidy up your collection, even with tens of thousands of songs.

## Features

### 🎵 Browse and play
- **Column browser**: pick a Genre, then an Artist, then an Album, and the list below follows. Ctrl/Shift select several at once.
- **Fast track list**: sort by any column, resize and drag columns, and add extra ones (year, bitrate, composer, date added, format, location…).
- **Instant search** across title, artist, album, genre and composer.
- **Shuffle and repeat** (all or one song).
- **Up Next**: right-click songs › *Play Next* or *Play Later* to slip them in. Afterwards the music carries on where it was.
- **Show current song** (Ctrl+Shift+L): jump straight to what is playing.

### 📋 Playlists
- Your own **playlists**: drag songs onto them, reorder by dragging, import and export **.m3u / .m3u8**.
- **Smart playlists** that fill themselves: *Top Rated*, *Recently Added*, *Recently Played*, *Most Played*.
- **Star ratings**, also saved **inside the files**, so other players and Windows Explorer see them too (you can turn this off).

### 🏷️ Tidy up your collection
- **Edit tags**: title, artist, album artist, album, genre, composer, year, track and disc numbers, BPM, comment. Edit one song or many at once, with suggestions from your library.
- **Album covers**: shown from the file or from a `cover.jpg` in the folder. Change, remove or enlarge them.
- **Look up missing details** online via [MusicBrainz](https://musicbrainz.org) and the Cover Art Archive. You choose the right release and see *current → new* for every field. Nothing is written until you click *Apply*.
- **Watched folders**: new, changed and deleted files are picked up automatically, even when they changed while the app was closed.

<p align="center">
  <img src="docs/images/tag-editor.png" alt="The tag editor with album cover, title, artist, album, genre, year and track number" width="85%">
</p>

### 🪟 Mini player
A small window with cover, title and controls that can stay **on top of other programs**. Turn the mouse wheel over the cover to change the volume, and click the title to jump back to the song in the full window.

<p align="center">
  <img src="docs/images/mini-player.png" alt="The mini player in the dark and the light theme" width="80%">
</p>

### ⌨️ Media keys and system controls
The **play/pause, next and previous keys** on your keyboard work even when the app is in the background. Title, artist and cover appear in the media controls of **Windows** and of **Linux** (MPRIS: the GNOME and KDE panels, `playerctl`).

### 🎨 Light or dark
A **dark** theme and a **light** theme with brushed-aluminium bars, or *Use System Setting* to switch along with your operating system.

<p align="center">
  <img src="docs/images/main-dark.png" alt="Dark theme" width="49%">
  <img src="docs/images/main-light.png" alt="Light theme" width="49%">
</p>

### 🌍 10 languages
English, Nederlands, Deutsch, Français, Español, Italiano, Português (Brasil), Português (Portugal), Svenska and Polski. The app follows your system language and can be switched any time under *View › Language*.

### 🔄 Automatic updates
Archiv Player checks for a new version at start-up, downloads it in the background and asks whether to restart. You can also check yourself under *Help › Check for Updates*.

## Download and install

Get the files from the [**latest release**](https://github.com/RonnyDi/Archiv-releases/releases/latest).

| System | File | Notes |
|---|---|---|
| **Windows 10/11** (most PCs) | `Archiv-Player-Setup-…-x64.exe` | Installer, updates itself |
| **Windows on ARM** (e.g. Snapdragon laptops) | `Archiv-Player-Setup-…-arm64.exe` | Installer, updates itself |
| **Windows**, no installation | `Archiv-Player-Portable-….exe` | Runs from any folder or USB stick, tells you when there is a new version |
| **Ubuntu, Debian, Linux Mint** … | `archiv-player_…_amd64.deb` | `sudo apt install ./archiv-player_…_amd64.deb` |
| **Any Linux** (64-bit) | `Archiv-Player-…-x86_64.AppImage` | Make it executable (`chmod +x`), then run it. Updates itself |

> [!NOTE]
> **Windows may warn you the first time** ("Windows protected your PC"), because the app is not signed with a paid certificate. Click **More info › Run anyway**. You only need to do this once.

**Supported formats:** MP3, FLAC, M4A/AAC, OGG Vorbis, Opus, WAV, WebM and WMA (Windows Media Audio, converted on the fly; DRM-protected files cannot be played).

## Privacy

- Your library stays **on your computer**. There is no account, no tracking and no analytics.
- Only two things go online, and only when you use them:
  - **Looking up details** sends the search words (artist, album or title) to musicbrainz.org and coverartarchive.org.
  - **The update check** asks GitHub whether there is a newer version.

## Questions and feedback

Found a bug or have an idea? Open an [issue](https://github.com/RonnyDi/Archiv-releases/issues).

---

<a id="nederlands"></a>

## Nederlands

**Archiv Player** is een snelle desktop-muziekspeler voor je eigen muziekbestanden (MP3, FLAC, M4A, OGG, WMA, …), voor Windows en Linux. Gratis, zonder account, reclame of cloud.

- **Kolombrowser** Genre › Artiest › Album, snel zoeken, sorteren en kolommen naar wens.
- **Afspeellijsten** (ook .m3u importeren en exporteren), **slimme lijsten** en **sterren**, die ook in de bestanden zelf worden bewaard.
- **Hierna afspelen**: zet nummers tussendoor, daarna speelt de muziek gewoon verder.
- **Tags en albumhoezen bewerken** en **gegevens opzoeken** via MusicBrainz, met eerst een voorbeeld en pas bij *Toepassen* een wijziging.
- **Bewaakte mappen**: nieuwe en gewijzigde bestanden verschijnen vanzelf.
- **Miniplayer** die boven andere programma's kan blijven, met volume via het muiswiel.
- **Mediatoetsen** en de mediabediening van Windows en Linux werken ook als de app op de achtergrond staat.
- **Donker of licht** thema, in **10 talen**, met **automatische updates**.

**Downloaden:** kies het juiste bestand bij de [nieuwste versie](https://github.com/RonnyDi/Archiv-releases/releases/latest). Gebruik voor de meeste Windows-pc's de `…-x64.exe`, zie ook de tabel hierboven.

Geeft Windows de eerste keer de melding "Windows heeft uw pc beschermd"? Klik dan op **Meer informatie › Toch uitvoeren**. Dat komt omdat de app niet met een betaald certificaat is ondertekend.

<sub>The screenshots show made-up demo music and artwork.</sub>
