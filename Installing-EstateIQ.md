# Installing EstateIQ

## Requirements

- **Windows 10 or Windows 11, 64-bit**
- About **400 MB** of disk space, plus room for your photos and documents
- Optional: a webcam, to take photos and scan barcodes on the PC
- Optional: an **Android 11 or newer** phone on the same home Wi-Fi, for the [phone app](Phone-App)

## Download and install

1. Go to the **[latest release](https://github.com/hpmnt/EstateIQ-releases/releases/latest)** and, under **Assets**, download `EstateIQ-Setup-<version>.exe`.
   (You don't need `update.json`. It's used by EstateIQ's automatic updates.)
2. Run the installer and choose where to install EstateIQ. It installs for your Windows user only, so no administrator rights are needed.
3. Start EstateIQ from the desktop or Start-menu shortcut.

> **Windows SmartScreen:** if Windows shows *"Windows protected your PC"*, the installer is simply new and not yet widely downloaded. Click **More info → Run anyway** to continue, but only for an installer you downloaded from the official [Releases page](https://github.com/hpmnt/EstateIQ-releases/releases).

The first time EstateIQ starts, it asks you to choose a master password. See [Getting started](Getting-Started).

## Updates

EstateIQ updates itself:

- It checks this site for a new version **shortly after it starts**, then **every hour** while it runs (or every 4 hours, 12 hours or day: **Settings › App & updates › Check every**), and again after the PC wakes up. It asks only for the latest version number; nothing about your inventory is sent.
- A new version downloads in the background, and an **Update available** window shows the download. **Hide** puts it away until the update is ready. Before it's used, EstateIQ checks that it was **signed with EstateIQ's release key** and that the download is complete and unchanged. Anything else is thrown away.
- Once it's ready, the window counts down **10 seconds**, then EstateIQ closes, installs the update with no installer screens and opens again by itself. Click **Restart now** to skip the countdown. If a form is open (an item you're editing), the countdown waits until you close it, so nothing you typed is lost.
- **Later** leaves it for when you **quit** EstateIQ, or for when EstateIQ is **in the notification area by the clock and the PC hasn't been used for 10 minutes**. You can also install it any time with **Restart and update** in **Settings › App & updates**, on the Overview, or in the menu of EstateIQ's icon by the clock.
- After an update, a **What's new** window lists what changed since the version you had. **Settings › App & updates › What's new** shows it again.
- **Check now** in **Settings › App & updates** checks immediately. You can turn automatic updates off there too.
- Updating never touches your vault, your backups or your paired phones. Each new version also brings the matching phone app, which phones offer to install.

What changed in each version is on the [Release history](Release-History) page.

## Where EstateIQ keeps its data

Your encrypted vault (every item, photo and document), paired phones and window settings are kept in:

```
%APPDATA%\EstateIQ
```

**Settings › General › Open folder** opens it. Every file in the vault is encrypted.

To move EstateIQ to another PC, or to keep a copy safe, use backups. See [Reports and backups](Reports-and-Backups).

## Uninstalling

Open Windows **Settings › Apps › Installed apps**, find **EstateIQ**, and choose **Uninstall**.

Uninstalling removes the program but **keeps your vault** in `%APPDATA%\EstateIQ`, so a reinstall picks up where you left off. To remove everything, delete that folder after uninstalling. Make a backup first if you might want your inventory again.
