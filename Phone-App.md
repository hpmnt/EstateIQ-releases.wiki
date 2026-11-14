# Phone app

EstateIQ's **Android app** puts your inventory on your phone: browse and edit everything, take photos straight onto an item, scan barcodes, walk through a room for your insurance inventory, log a range trip and open reports.

It needs an **Android 11 or newer** phone and the PC on the **same home Wi-Fi** to pair and sync. There's no account and no cloud: the phone talks to your PC directly.

## Pairing a phone

1. On the PC, open **Settings › Phone** and turn on **Use EstateIQ on your phone**. If Windows asks whether EstateIQ may use the network, allow it on **private networks**.
2. Click **Pair a phone…** and choose **Android app**. EstateIQ shows a QR code.
3. Scan it with the phone's camera. The phone downloads `EstateIQ.apk` **from your PC** (not from a store) and installs it. Android asks once whether your browser may install apps; allow it.
4. Open the app and scan the second QR code to pair it, then enter your master password.

Each phone is paired once. Paired phones are listed in Settings, where you can rename or remove them. Removing a phone erases its copy the next time it reaches the PC.

> **Samsung phones:** **Auto Blocker** (Settings › Security and privacy) stops apps from being installed outside the Galaxy Store, including EstateIQ's updates. Turn it off while you install or update the app, then turn it back on. The app reminds you.

> **Had the app before EstateIQ 0.17?** That older app can't update to the new one, and its Overview says so. Pair the phone again as above, which installs the new app, then uninstall the old one. Nothing is lost: the phone only keeps a copy of what's on your PC.

## Working away from home

The app keeps its **own encrypted copy** of the whole inventory, photos and documents included, so it opens, unlocks and edits anywhere. Whenever it can reach the PC it **syncs** both ways:

- Its changes go to the PC, then it takes everything new from the PC.
- A field changed on both sides keeps the **newer** edit, and you're told which.
- Ammunition and supply counts changed on both sides **add up**.

The PC must be on, with EstateIQ running (it can be closed to the notification area), for the phone to sync.

To sync right away, **pull any page down** from its top and let go at **Release to sync**: a spinner shows while it syncs, then whether it worked. **Sync now** on the Overview does the same.

## Fingerprint unlock and private details

- Tick **Unlock with my fingerprint next time** when unlocking with your password, and a fingerprint unlocks it after that. The password always works too.
- A phone is easier to lose than a PC, so the app hides **serial and document numbers** (••••18), **where things are kept** and **what they're worth** (prices and values show as •••). Places, the walkthrough and safe checks stay locked too.
- Tap **Show** at the top of the page and use your fingerprint or the phone's screen lock: everything shows for 5 minutes, then hides again. Editing an item, copying a serial number and printing a report ask for it too. On the PC, at home, everything shows as it is.

## Help

Tap **?** at the top of any page or dialog, or **More › Help**, for the user guide at that topic. It opens full screen; **✕** goes back.

## Maps

Tap **Map** under the filters on the Possessions page to see where things are, or drop a pin for a place or a thing while you're standing there (**Edit › On the map**, then tap the map). Tap **Satellite** on a map for aerial photos. Maps need phone app 0.9.2 or newer, and satellite view 0.9.3; the PC offers the update by itself. Like other private details, maps stay hidden until you tap **Show**.

## Photos and barcodes

- Add photos to an item straight from the camera, or pick a batch from the photo library.
- **Scan a barcode** on a box or package. If you already have it, it opens. If not, the app can look the barcode up online (UPCitemdb.com) and fill in a new item with its details and product photo. **Only the barcode number is sent**, and only after you agree once. The PC never looks anything up.
- A barcode the live camera won't read can be read from a sharp **photo of the barcode** instead.

## AI on the phone

If AI is set up on the PC (**Settings › AI**), the phone can use it too (0.30+): **Suggest from photos** and **Read a receipt** when you add or edit something, **Ask** on the Overview, **List from photos** in a room, **Ask** by a manual, and prices from a screenshot. The phone sends the photos or the question to EstateIQ on your PC, the PC asks the AI with its own settings, and the answer comes back. The AI server's key never goes to the phone.

It works while the phone is on the same Wi-Fi as your PC and EstateIQ is open there. Away from it, the phone tells you the AI needs your PC. A request can take up to 2 minutes before the phone stops waiting. To turn it off for phones, untick **Phones can use it** in **Settings › AI** on the PC.

## Reports on the phone

Reports are made on the phone and shared as a PDF through Android's share sheet (email, messages, Drive…) or printed. Every report that leaves the phone is added to the **sharing log**.

## Updates

Each EstateIQ for Windows carries the matching phone app. When the app finds a newer one on the PC, it offers to update itself, downloading it from the PC and checking it before installing. It stays paired. Most new screens reach the phone from the PC without an app update at all.

## Using a phone's browser instead

Without the Android app, a phone or tablet on the same Wi-Fi can open EstateIQ in its browser at the address shown in **Settings › Phone**, after pairing with **Pair a phone… › Browser**. The browser works only at home, and nothing is kept on the device.
