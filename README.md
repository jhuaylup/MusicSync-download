# MusicSync

Sync your iTunes playlists from Windows to your Android phone over Wi-Fi.

MusicSync has two parts:
- **MusicSync for Windows**: download it here (below).
- **MusicSync for Android**: get it from **Google Play** (coming soon). The Android app also has a link to this page.

## Download the latest version

**[⬇ Download MusicSync for Windows](https://github.com/jhuaylup/MusicSync-download/releases/latest)**

Open the link and download **MusicSync-Setup-x.x.x.exe** under **Assets**.
One installer works on all Windows computers: it detects your processor and selects the right version for you.

| Your computer | Version to install |
|---|---|
| Snapdragon / ARM laptop (e.g. Surface Pro, Galaxy Book with Snapdragon) | **ARM64** |
| Intel or AMD computer | **x64** |

> The files called **Source code (zip)** and **Source code (tar.gz)** are added automatically by GitHub. They only contain this page and are not needed.

## How to install

1. Download and run **MusicSync-Setup-x.x.x.exe**.
2. If Windows shows *"Windows protected your PC"*, click **More info → Run anyway** (the installer is not digitally signed yet).
3. Keep the recommended version and leave **"Allow MusicSync through Windows Firewall"** ticked. It is needed for Wi-Fi sync.
4. Open MusicSync, click **Read iTunes**, tick your playlists and press **Start session**.
5. On your phone, install **MusicSync** from Google Play, open it, tap **Scan QR code** and follow the steps.

**Updating:** download the newest installer and run it. It updates MusicSync in place and keeps your settings.

## Requirements

- Windows 10 or 11 (64-bit) with iTunes
- Android 8.0 or later
- Phone and computer on the same Wi-Fi network

## What's new

### 1.0
**Windows**
- Works with the Google Play version of MusicSync, both free and Unlimited
- Closing MusicSync never freezes. If a session is open, it asks first.
- The installer closes a running MusicSync by itself before updating
- Clear message if another MusicSync window is still open and using the connection
- New diagnostic log for support: `%LOCALAPPDATA%\MusicSync\musicsync.log` (it contains no personal data)

**Android (Google Play)**
- Free: **Mirror Sync** of the first 20 songs of your playlists
- **MusicSync Unlimited**: one-time purchase of USD 2.99 that unlocks all songs and the **Add & Update** and **Playlists Only** modes
- Secure connection to your computer, locked to the session you scanned
- Link to the privacy policy in the app

### 0.9.5
- **Add & Update** and **Playlists Only**: playlists you untick on Windows are removed from the phone. Your songs are never removed in these modes (only Mirror Sync removes songs).
- Windows: switching between sync modes no longer moves the window layout

### 0.9.4
**Android**
- Updated for Android 16, the version Google Play requires since August 2026
- Updates now install over the previous version: no need to uninstall, and your folder and settings are kept
  *(If you have 0.9.3 or earlier, uninstall it once before installing 0.9.4. After that, updates install normally.)*
- Ready for a future Google Play release
- The progress notification always stays on one line (long song names end with "…")
- The app icon shows a **1** while syncing and when a sync has finished, instead of an empty dot
- Removing old songs (Mirror Sync) now shows its progress in the notification and in the app

**Windows**
- No changes besides the version number; the installer updates 0.9.2 or 0.9.3 in place

### 0.9.3
**Windows**
- The playlist list no longer jumps when you tick playlists, use Select all or Clear
- Smaller installer window; new versions install over the old one, keeping your settings

**Android**
- Songs already on the phone are never copied again; only new or changed songs are copied ("Copying 3 / 12")
- Folder and file names are matched regardless of upper/lower case, so they are not copied twice or deleted by mistake
- Coloured steps: the next step is highlighted and finished steps turn green with a ✓
- **Review & Sync** turns into **Stop** during a sync; all other buttons are locked until it finishes
- Review shows **Data to copy** and **Data to remove**
- Red **Close MusicSync** button (press Stop first during a sync)
- Fixed one-line progress notification and a larger notification icon
- No empty badge on the app icon

### 0.9.2
**Windows**
- New installer with both ARM64 and x64 versions, Start menu and desktop shortcuts, and an uninstaller
- Optional Windows Firewall exception for Wi-Fi sync
- Much faster iTunes loading, and faster session start for songs already checked
- Playlist checkboxes showing "N songs + playlist", with Select all / Clear
- Window adapts to any screen size; all buttons the same size
- "Sync complete on Android" message and a Close button

**Android**
- Progress notification while syncing (also with the screen off) and a notification when it finishes
- Summary at the end with copied, unchanged and deleted songs, data and time
- Clear messages when the phone cannot reach the computer
- "MusicSync for Windows" section with a link to this page

## Privacy

MusicSync does not collect or share any personal information. Read the [privacy policy](PRIVACY.md).

## Good to know

- Playlists are saved in the main folder you choose on the phone; songs are organised as Artist / Album.
- If the phone cannot connect: check that both devices are on the same Wi-Fi, the session is running on Windows, and your Wi-Fi is set to **Private** in Windows network settings. Also check that only one MusicSync window is open (Task Manager).
- Need help? Write to **zenit.equipment@gmail.com** and attach the file `%LOCALAPPDATA%\MusicSync\musicsync.log`.

---

MusicSync is made by **Zenit Labs**.
