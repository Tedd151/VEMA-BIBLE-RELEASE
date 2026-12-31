<div align="center">

# Vema Bible

**An offline-first, distraction-free Bible study workspace for desktop and Android.**

*Formerly known as Memra* · Built with Flutter, Dart & SQLite FTS5

<p>
  <a href="https://github.com/Tedd151/VEMA-BIBLE-RELEASE/releases/tag/v1.2.5">
    <img src="https://img.shields.io/badge/release-v1.2.5-6D28D9?style=for-the-badge" alt="Release v1.2.5" />
  </a>
  <a href="https://apps.microsoft.com/detail/9ppblxb5wzzr?ocid=webpdpshare">
    <img src="https://img.shields.io/badge/Windows-Microsoft_Store-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows on Microsoft Store" />
  </a>
  <a href="https://snapcraft.io/vema-bible">
    <img src="https://img.shields.io/badge/Linux-Snap_Store-82BEA0?style=for-the-badge&logo=snapcraft&logoColor=white" alt="Linux on Snap Store" />
  </a>
  <a href="#linux-installation">
    <img src="https://img.shields.io/badge/Linux-x86__64-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux x86_64" />
  </a>
  <a href="#android-installation-public-beta">
    <img src="https://img.shields.io/badge/Android-Public_Beta-3DDC84?style=for-the-badge&logo=android&logoColor=black" alt="Android Public Beta" />
  </a>
  <img src="https://img.shields.io/badge/Offline--First-SQLite_FTS5-2E7D32?style=for-the-badge" alt="Offline-First" />
</p>

<p>
  <a href="#downloads">Downloads</a> ·
  <a href="#linux-installation">Linux Install</a> ·
  <a href="#android-installation-public-beta">Android Install</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#key-features">Features</a> ·
  <a href="#keyboard-shortcuts">Shortcuts</a> ·
  <a href="#support-and-feedback">Support</a>
</p>

</div>

---

> [!NOTE]
> **Official Binaries Only (Closed-Source):** Vema Bible is closed-source software. This repository distributes official compiled release binaries, download links, and installation instructions only.

## Downloads

| Platform | Package / Store | Architecture | Download |
| :--- | :--- | :--- | :--- |
| **Windows** | Microsoft Store | Windows 10/11 | [Get on Microsoft Store](https://apps.microsoft.com/detail/9ppblxb5wzzr?ocid=webpdpshare) |
| **Linux (Snap Store)** | Snap package (`stable`, Rev 6) | `x86_64` | [Get on Snap Store](https://snapcraft.io/vema-bible) |
| **Linux (AppImage)** | Portable executable | `x86_64` | [vema-1.2.5-linux-x86_64.AppImage](https://github.com/Tedd151/VEMA-BIBLE-RELEASE/releases/download/v1.2.5/vema-1.2.5-linux-x86_64.AppImage) *(21.2 MiB)* |
| **Linux (Debian / Ubuntu)** | `.deb` package | `x86_64` | [vema-1.2.5-linux-x86_64.deb](https://github.com/Tedd151/VEMA-BIBLE-RELEASE/releases/download/v1.2.5/vema-1.2.5-linux-x86_64.deb) *(18.1 MiB)* |
| **Linux (Fedora / RHEL)** | `.rpm` package | `x86_64` | [vema-1.2.5-linux-x86_64.rpm](https://github.com/Tedd151/VEMA-BIBLE-RELEASE/releases/download/v1.2.5/vema-1.2.5-linux-x86_64.rpm) *(22.7 MiB)* |
| **Android (Recommended)** | Signed APK *(Public Beta)* | `arm64-v8a` | [vema-1.2.0-android-arm64-v8a.apk](https://github.com/Tedd151/VEMA-BIBLE-RELEASE/releases/download/v1.2.0-android-beta/vema-1.2.0-android-arm64-v8a.apk) *(61.3 MB)* |
| **Android (32-bit)** | Signed APK *(Public Beta)* | `armeabi-v7a` | [vema-1.2.0-android-armeabi-v7a.apk](https://github.com/Tedd151/VEMA-BIBLE-RELEASE/releases/download/v1.2.0-android-beta/vema-1.2.0-android-armeabi-v7a.apk) *(59.1 MB)* |
| **Android (x86_64)** | Signed APK *(Public Beta)* | `x86_64` | [vema-1.2.0-android-x86_64.apk](https://github.com/Tedd151/VEMA-BIBLE-RELEASE/releases/download/v1.2.0-android-beta/vema-1.2.0-android-x86_64.apk) *(62.6 MB)* |
| **Android (Universal)** | Signed APK *(Public Beta)* | All ABIs | [vema-1.2.0-android-universal.apk](https://github.com/Tedd151/VEMA-BIBLE-RELEASE/releases/download/v1.2.0-android-beta/vema-1.2.0-android-universal.apk) *(116.2 MB)* |
| **macOS** | — | — | *Planned* |

## Linux Installation

Download the package for your distribution from the table above, then run the matching commands in the folder where it was saved:

**Snap Store**

```bash
sudo snap install vema-bible
```

**Debian / Ubuntu (`.deb`)**

```bash
sudo apt install ./vema-1.2.5-linux-x86_64.deb
```

**Fedora / RHEL (`.rpm`)**

```bash
sudo dnf install ./vema-1.2.5-linux-x86_64.rpm
```

**Any Linux distribution (`.AppImage`)**

```bash
chmod +x vema-1.2.5-linux-x86_64.AppImage
./vema-1.2.5-linux-x86_64.AppImage
```

> [!TIP]
> **AppImage FUSE fallback:** If the `.AppImage` fails to launch with a `libfuse.so.2` or FUSE error (common on newer Ubuntu/Debian releases or minimal systems), run it directly without FUSE:
>
> ```bash
> ./vema-1.2.5-linux-x86_64.AppImage --appimage-extract-and-run
> ```
>
> Alternatively, install FUSE 2 (`sudo apt install libfuse2t64` on Ubuntu 24.04+, or `sudo apt install libfuse2` on older Debian/Ubuntu releases).

## Android Installation (Public Beta)

Requires **Android 7.0 (API 24) or newer**.

1. Download **`vema-1.2.0-android-arm64-v8a.apk`** *(recommended for modern phones such as Samsung Galaxy, Pixel, and OnePlus; use `armeabi-v7a` for older 32-bit devices or `universal` if unsure)*.
2. Open the downloaded `.apk` file on your phone. If prompted, allow **Install unknown apps** for your browser or file manager.
3. Optional checksum verification: download [SHA256SUMS-android.txt](https://github.com/Tedd151/VEMA-BIBLE-RELEASE/releases/download/v1.2.0-android-beta/SHA256SUMS-android.txt) and run `sha256sum -c SHA256SUMS-android.txt`.

> [!NOTE]
> **Release Signing:** All Android APKs are signed with the official Vema release key (`SHA-256: f8b7455071472812efcb080e6bbbc05532a9ee97916a9278ac66d1fd3d4e36b9`) so future updates install in place without losing local notes, highlights, or ropes. If you previously installed a debug test build, uninstall it once before installing the public beta.

## Screenshots

### Desktop

<p align="center">
  <img width="1873" height="1067" alt="Pasted image" src="https://github.com/user-attachments/assets/e3eb9a47-6afb-4d41-8239-9b779ffc11bd" />
</p>
<p align="center">
  <img width="1871" height="1069" alt="Pasted image (4)" src="https://github.com/user-attachments/assets/ce2f5f03-fd10-408e-a7fb-f9dfa9368d40" />
</p>
<p align="center">
  <img width="1877" height="1071" alt="Pasted image (2)" src="https://github.com/user-attachments/assets/7964e496-7bd1-4e42-94d3-187665360a48" />
</p>

### Android (Public Beta)

<p align="center">
  <img width="260" alt="Vema Android Bible reader showing Romans 8" src="https://raw.githubusercontent.com/Tedd151/VEMA-BIBLE-RELEASE/main/assets/screenshots/android/android-reader-romans8.jpg" />
  &nbsp;&nbsp;
  <img width="260" alt="Vema Android Network Rope map view for scapegoat" src="https://raw.githubusercontent.com/Tedd151/VEMA-BIBLE-RELEASE/main/assets/screenshots/android/android-network-rope-map.png" />
  &nbsp;&nbsp;
  <img width="260" alt="Vema Android Search showing Leviticus 16:2" src="https://raw.githubusercontent.com/Tedd151/VEMA-BIBLE-RELEASE/main/assets/screenshots/android/android-search-leviticus.png" />
</p>

## Key Features

- **Offline-First & Distraction-Free:** Ships with **KJV** (plus **KJV+** & **Strong's** on Android) ready offline—zero ads and zero trackers. Download additional translations (`KJV+`, `Webster`, `YLT`, `Swahili Toleo Wazi Neno`), lexicons, and cross-references inside **Settings → Modules / Downloads management**.
- **Multi-Pane Reading Modes (Desktop) & Go Deeper (Android):** Switch seamlessly between **Read**, **Split**, **Parallel**, and **Compare** (with optional word-level diff highlighting) on desktop, or open the **Go Deeper** workspace, live **`Aa`** display sheet, and inline Strong's (`S`) mode on Android.
- **Strong's Concordance & Lexicons:** Click any tagged word in `KJV+` to inspect **Strong's**, **Thayer's**, **Brown-Driver-Briggs (BDB)**, **Mounce**, or **Hitchcock's Bible Names**, including ranked concordance renderings.
- **Cross-References:** Vote-ranked **OpenBible.info** cross-references filterable by testament and minimum votes, plus ephemeral cross-reference playback on Android.
- **Ropes (Passage Mapping):** Build named, color-coded **Sequence** (step-by-step reading order) and **Network** (visual canvas with draggable cards and labeled arrows) verse collections.
- **Notes & 8-Color Word-Level Highlights:** Write verse- or chapter-level notes, highlight individual words or verses across **8 color slots** (Cyan, Green, Blue, Purple, Yellow, Orange, Red, Pink), filter/sort/search your notes, and export to **Markdown**, **JSON**, or full **`.vema` backups**.
- **100% Free Local App + Optional Cloud Sync:** Every Bible module, Ropes, Search, **all themes** (**Light**, **Dark**, **Evergreen**, **Obsidian**, **Night Watch**, and the **Custom Theme Editor** with live WCAG contrast checks), and manual `.vema` backups are free forever. Optional automatic **Cloud Sync** is **$4/month** or **$36/year (save 25%)** to cover live server and hosting costs.

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl` + `K` | Open **Command Palette** |
| `N` / `P` | Step to next / previous passage in a **Sequence** rope |
| `Ctrl` + `T` | Switch translation |
| `Ctrl` + `R` | Revisit reading history |
| `Ctrl` + `F` | Search notes |
| `1`–`8` | Apply highlight color slot `1`–`8` *(Cyan, Green, Blue, Purple, Yellow, Orange, Red, Pink)* |
| `Ctrl` + `Z` / `Ctrl` + `Shift` + `Z` / `Ctrl` + `Y` | Undo / Redo *(Ropes, Highlights, Notes)* |
| `Esc` / `Ctrl` + `Enter` | Close / Save in New Note dialog |

## Support and Feedback

- **Vema Cloud Sync:** [Subscribe on Gumroad ($4/month or $36/year)](https://vemabible.gumroad.com/l/jllxh)
- **Video Tutorials:** [Watch walkthroughs on YouTube (@VemaBible)](https://www.youtube.com/@VemaBible)
- **Email:** [vemasupport@gmail.com](mailto:vemasupport@gmail.com) *(or inside the app via `Ctrl` + `K` → Report a bug / Contact developer)*
- **Issue Tracker:** [Open an issue on GitHub](https://github.com/Tedd151/VEMA-BIBLE-RELEASE/issues) for installation or runtime problems

---

<sub>**Attribution & Data Notice:** Scripture and reference modules are public domain or open-licensed works (including OpenBible.info cross-references under CC BY 4.0). Full credits and license details are available inside the app under **Settings → About**.</sub>

<div align="center">
  <sub><a href="#vema-bible">⬆ Back to top</a></sub>
</div>
