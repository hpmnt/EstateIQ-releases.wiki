# FAQ and troubleshooting

## Questions

**Is EstateIQ finished?**
It's in open beta: almost everything works, but you may meet rough edges. Keep automatic backups on, and please report anything odd. See [Feedback and security reports](Feedback-and-Security).

**I forgot my master password. Can you reset it?**
No. Your data is encrypted with it, and nobody, including EstateIQ's makers, can open the vault or a backup without it. That's what keeps a stolen PC or backup drive useless to a thief. Keep the password written down somewhere safe; the estate packet can say where.

**Does EstateIQ upload my inventory anywhere?**
No. There's no account, no cloud and no server. The PC only checks this site for updates and loads map pictures from OpenStreetMap while a map is open, and the phone app sends a barcode number to UPCitemdb.com only when you look one up. See [Privacy and security](Privacy-and-Security).

**Do I need an internet connection?**
No. Everything works offline. Updates, maps and online barcode lookups need it.

**Can I use it without the firearms part?**
Yes. Just don't add any firearms, or turn on **Hide the Armory** in **Settings › Security** to keep that part out of sight until you show it with your password.

**Is there a Mac, Linux or iPhone version?**
Not at the moment. EstateIQ is for Windows 10 and 11 (64-bit), and the phone app is for Android 11 or newer. An iPhone can use EstateIQ in its browser at home; see [Phone app](Phone-App).

**Can several people in the household use it?**
EstateIQ has one master password for the household. Anyone who knows it can use it on the PC or on their own paired phone.

**How do I move EstateIQ to a new PC?**
Make a backup on the old PC, install EstateIQ on the new one, and click **Restore a backup** on the first screen. Then pair your phones again. See [Reports and backups](Reports-and-Backups).

**Where do I see what changed in an update?**
EstateIQ shows a **What's new** window after it updates, and **Settings › Updates › What's new** shows it again. Every version is also on the [Release history](Release-History) page and in the notes of each [release](https://github.com/hpmnt/EstateIQ-releases/releases).

**EstateIQ used to be called Armory Desk (or Ironroll).**
Yes, same app. Its data is copied over to the new name the first time EstateIQ starts, paired phones included, and old backups still restore.

## Troubleshooting

**Windows says "Windows protected your PC" when I run the installer.**
The installer is new and not yet widely downloaded. Click **More info → Run anyway**, but only for an installer from the official [Releases page](https://github.com/hpmnt/EstateIQ-releases/releases).

**An update hasn't installed.**
If you chose **Later** in the update window, it installs when you quit EstateIQ, or while EstateIQ is in the notification area and the PC hasn't been used for 10 minutes. To install it now, click **Restart and update** in **Settings › Updates**. If Settings shows *Couldn't check for updates*, check the PC's internet connection and try **Check now**.

**My phone can't reach the PC.**
- The PC must be on with EstateIQ running (in the notification area is fine), and phone access turned on in **Settings › Phone & tablet access**.
- The phone and PC must be on the **same network**. A guest Wi-Fi network usually keeps devices apart.
- If you clicked **Cancel** when Windows asked whether EstateIQ may use the network, allow it in **Windows Security › Firewall & network protection › Allow an app through firewall** (Private).
- If a phone browser can't connect but another browser can, check that the browser is allowed to see devices on the local network in Android's settings.

**The phone app won't install or update.**
Allow the browser (for the first install) or EstateIQ (for updates) to **install unknown apps** when Android asks. On a Samsung phone, turn off **Auto Blocker** first, then turn it back on afterwards.

**The phone doesn't show something I changed on the PC.**
The phone takes changes from the PC each time it syncs. Open the app at home with the PC running; it syncs when it opens and every few minutes while in use.

**Automatic backup couldn't run.**
The backup drive or folder wasn't there. Plug the drive in, or pick another folder in **Reports & backup**. EstateIQ tries again every hour.
