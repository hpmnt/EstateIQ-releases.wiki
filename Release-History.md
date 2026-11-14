Everything that changed in each version, newest first. EstateIQ is in **open beta**. EstateIQ began as a firearm inventory called **Ironroll**, became **Armory Desk**, and became **EstateIQ** in 0.14.0 when it grew to cover the whole household. Dates are when each version was built (2026).

Releases from 0.15.0 on are published at [EstateIQ-releases](https://github.com/hpmnt/EstateIQ-releases/releases). Earlier versions were private builds.

---

## November 14 — AI on the phone

### 0.30.0
- **AI on the phone, through your PC.** If AI is set up on the PC, paired phones get Suggest from photos, Read a receipt, Ask, List from photos, Ask the manual, upkeep matching and prices from a screenshot. The phone sends the photos or question to EstateIQ on the PC; the PC asks the AI with its own settings and key and sends the answer back. The key never goes to the phone.
- Works while the phone is on the same Wi-Fi as the PC with EstateIQ open there; otherwise the phone says the AI needs your PC.
- Photos from a phone are checked and made again on the PC before they go to the AI. Each request is in the security log with the phone's name.
- New in **Settings › AI**: **Phones can use it** (on unless you untick it).
- Phones get this with their next sync; the phone app itself doesn't need an update.

## November 14 — sort by clicking a column

### 0.29.1
- In the table view of Possessions, Firearms, Ammunition and Gear, click a column heading (Item, Category, Kind, Serial, Status, Location, Qty, Value…) to sort by it; click again to reverse it. An arrow shows the column and the direction, blanks always go last, and the choice is remembered.

## November 13 — maintenance checklists for non-US firearms

### 0.29.0
- **34 new maintenance checklists** for firearms from outside the US, each summarized from its manual (linked): the AK family, SKS, Mosin-Nagant, Mauser 98 (Kar98k, M48, vz. 24…), Lee-Enfield, Swiss K31, FN FAL, HK91/G3/PTR-91, vz. 58, Makarov, Tokarev (and Zastava M57), Nagant revolver, Walther P38/P1, Browning Hi-Power, CZ 52, CZ 82/83, Luger P08, Webley/Enfield revolvers, Steyr pistols, Grand Power, Sako, Blaser R8, Steyr Mannlicher and AUG, CZ 600, Bren 2 and Scorpion EVO 3, HK SP5 and MR556/MR762, Beretta 80X, Walther P99 and Q series, Baikal IZH and Merkel break-actions.
- Surplus designs include the water-flush steps for corrosive ammunition.
- Military rifles are recognized by name even without an action filled in (Mosin, Mauser, Enfield, K31…), AK variants such as the M74 Sporter, ZPAP and SAM7 are recognized as AKs, and a Zastava M48 is no longer taken for an AK.
- A pistol's checklist is never suggested for a rifle (the Mosin-Nagant no longer gets the Nagant revolver's).

## November 13 — Find prices

### 0.28.1
- **Fixed: AI photos.** Since 0.27.0, Read a receipt, Suggest from photos and List from photos sent an empty picture, and the AI server answered "cannot identify image file". Photos are sent properly again.
- Photos are now turned the right way up (by the camera's tag) before the AI sees them, and WebP photos work too.
- A photo that can't be read as a picture is named ("The photo IMG_2041.jpg can't be read…") instead of the AI server's riddle.

### 0.28.0
- **Find prices**: in Ammunition › Prices, pick a caliber and click **Find prices…**. EstateIQ opens AmmoSeek on it in its own window; click **Use these prices** in the bar at the top and your AI reads the listings. Check them and use the middle price or the average. You can sort or filter the page first, or go to a store's page in the address box.
- The window is kept apart from EstateIQ: its own browsing session, no downloads, no pop-ups, nothing from your vault. It closes when EstateIQ locks.
- Pages are cut down to their listings before the AI reads them, so price sites with long menus work.

## November 13 — ammunition prices from a page

### 0.27.0
- **Read prices from a page**: in Ammunition › Prices, pick a caliber, then give the AI a screenshot (or PDF) of a price-comparison site or a store's search. It reads each listing's store, rounds, price and price per round; other calibers and out-of-stock listings start unticked, far-off prices are left out, and you can limit it to one bullet weight. Use the middle price or the average as the caliber's market price. The AI reads prices, it never makes them up; the screenshot isn't kept.

## November 13 — more AI: rooms, questions, manuals, upkeep and claims

### 0.26.1
- **Ask** answers "how many" questions with the number: "How many rounds of 5.45 do I have?" shows 4,280 rounds, with each lot's rounds beside it. Things kept several alike count their pieces, and "what is it all worth" questions lead with the total.
- Ask's search matches whole words from their start, so "9mm" no longer finds 5.45×39mm.

### 0.26.0
- **List a room from its photos**: on a place, **List from photos** has the AI list what it sees, to add as drafts (tagged "ai draft") with counts and categories you can fix first. Things already recorded there start unticked.
- **Ask about your inventory**: **Ask** on the Overview takes plain questions ("What's in the garage worth over $500?", "Which warranties end this year?"). Only the question goes to the AI; EstateIQ runs the search itself and shows how it searched.
- **Ask the manual**: on an item with a PDF manual, **Ask** finds the pages that fit and answers from them, naming the page.
- **Upkeep for unknown things**: when the library has nothing that matches, **Ask AI for the closest match**.
- **Claim description**: **Draft with AI** in the claim inventory drafts the description of the loss, printed at the top of the claim.
- **PDF receipts** can now be read by **Read a receipt**.

## November 13 — AI reads receipts and photos

### 0.25.1
- Settings are centered, in tabs: General, Security, Categories, Estate, Phone, Maps, AI, and App & updates. EstateIQ opens the tab you used last.

### 0.25.0
- **AI, with your own server.** Under Settings › AI, point EstateIQ at LM Studio or Ollama on your PC, or a vLLM or other OpenAI-compatible server, and pick a model that can read pictures. Off until you set it up.
- **Read a receipt**: when adding or editing an item, reads the store, date, receipt number and each thing bought (make, model, serial, how many, price of one). Pick which line is this item, check what it found, and click Fill in.
- **Suggest from photos**: looks at up to 4 photos and suggests a name, category, kind, and the make, model and serial when they can be read on a label or plate.
- It only suggests: nothing is saved until you save the item. Only the receipt or photos you choose are sent, never your inventory; each request is noted in the security log. The server's key stays on the PC, encrypted with your Windows account, and isn't in backups or on phones. A plain http:// server on another computer has to be allowed first.
- A brand-new vault no longer opens with "EstateIQ was updated".

## November 11 — several alike add up

### 0.24.3
- Supplies (Consumables) count all of them too: their prices are for one, multiplied by what's on hand, so their value follows as you use them up and restock. None left: worth nothing.

### 0.24.2
- An item with a quantity (8 lights) counts all of them: its prices are for one, and its page shows the total and the price of one ("$463.92 · $57.99 each × 8") for price paid, replacement cost and current value.
- Totals, lists, sorting by value, the overview, insurance coverage, trends and every report (inventory, claim, item record, estate packet) count all of them too.
- In the form, under each price: "For one. All 8: $463.92". Value history and appraisals are for one, with the total shown.
- Supplies counted on hand (Consumables) and land are not multiplied (supplies are, from 0.24.3).

## November 11 — the loading screen on phones too

### 0.24.1 (phone app 1.0.3)
- The phone app shows the same EstateIQ loading screen as the PC while it starts, then fades into the app.

## November 11 — a loading screen, and updates like FabKeep's

### 0.24.0
- **Loading screen**: EstateIQ shows a splash with its logo while it starts, then opens on a finished window.
- **Update window**: a new version shows an **Update available** window with the download, then a 10-second countdown before EstateIQ restarts to install it (**Restart now**, or **Later** to install it when you quit). It waits while a form is open.
- **What's new** after an update: the changes since the version you had (also in Settings › Updates).
- Checks for updates every hour by default (Settings › Updates › Check every: hour, 4 hours, 12 hours or day), and after the PC wakes up.

## November 8 — phone edits stick

### 0.23.2
- Phone app: a new **value** saved on the phone (the current value of a house, a car, anything) is kept. Before, the PC never took it, so the next sync put the old value back.
- Details edited on the phone and on the PC are merged one by one: changing the assessed value on the phone and the tax due date on the PC keeps both.
- Places edited on the phone (a house's upkeep, its note, its name) are merged field by field too, so they aren't skipped when the PC saved the place later.

## November 8 — phone: Possessions shows your items again

### 0.23.1
- Phone app: **Possessions** always opens on your items. Before, if the map had been turned on, it stayed on and filled the screen, and the only way back was a small **Cards** button.
- On a phone, the map view now lists the items under a shorter map.

## November 8 — sets and their parts

### 0.23.0
- **Sets**: a drum kit, dining set or sectional can have **parts**, each with its own serial number, value and photos (**Add a part** on the set's page, or **Part of a set** in a piece's Edit).
- The set's page shows its parts and the set total; values count once everywhere.
- **Replace the whole set**: a claim and the insurance inventory list the set as one line, with every part and serial named under it.
- Parts are kept where the set is.

## November 8 — more categories, and your own

### 0.22.0
- Nine new categories: **Musical instruments**, **Music & media** (records, CDs, tapes, 8-tracks, movies, games), **Books & papers**, **Clothing & accessories**, **Sports & fitness**, **Kitchen & dining**, **Baby & kids** (car seat expiration dates in Coming up), **Medical & mobility** and **Animals**.
- **Make your own categories** with their own kinds and details: **+ Category** on the Possessions page or **Settings › Your categories**.
- The category chips show only categories you have something in.

## November 8 — Household is now Possessions

### 0.21.1
- The **Household** page is now called **Possessions**, since it holds trailers, sheds, vehicles and land as well as what's in the house. Nothing else changed; your items and places are the same.
- Reports say **Personal Property** (the insurance term) instead of Household Property. Documents not tied to one person are listed under **Whole family**.

## November 8 — campers, trailers and sheds

### 0.21.0
- New categories **Campers & trailers** (towed: VIN, plate, length, GVWR, hitch, axles and tires, registration, inspection) and **Sheds & outbuildings** (movable buildings: size, what it sits on, anchoring, permit, insurer).
- Each of Vehicles, Campers & trailers, Sheds & outbuildings and Real estate shows a one-line definition under **Kind**; the guide has a **Which category?** table.
- Real estate gains **Buildings on it** for a shop or barn built on a foundation.
- A place can be added as a camper or trailer or a shed (**Edit › Also something you own?**).
- Trailers show their registration and inspection on their page, in Coming up and with vehicles under Documents.

## November 8 — real estate

### 0.20.0
- New household category **Real estate**: parcel number, address, acres, how title is held, deed, assessed value, property tax due date, mortgage and loan balance, insurer.
- Link a property place to it (**Edit › Also something you own? › Add it as real estate…**). Its page shows value, owed and equity; the place shows the property's value and equity.
- Property tax due dates show in Coming up and Documents, with **Paid…**. Documents lists your real estate.
- Real estate is kept out of contents claims, the insurance inventory and the claim-readiness score; it's in the estate packet and the Overview's estimated value.

## November 8 — places that are also things you own

### 0.19.0
- A place can be linked to the item it is (a food trailer, a camper, a shed, a gun safe): **Edit › Also something you own?** The item keeps the value, VIN, receipt and upkeep; the place shows it with its value beside the contents', the item shows what's inside, and totals count it once.
- Moving the item moves the place and everything in it. A place's claim list includes the place itself.

## November 8 — add items from a place

### 0.18.3
- **Add item** on each place in Places adds a household item, firearm, ammunition or gear already kept there, and stays on the place so you can add the next one.
- Fixed: the place map drew on top of dialogs opened from the Places page.

## November 8 — your own satellite map token

### 0.18.2
- No map token is built in any more. Satellite pictures need your own free Mapbox public token (**Settings › Satellite maps**); without one, maps show street maps only. Secret tokens are refused.
- The USGS satellite fallback is removed.

## November 6 — maps on Places

### 0.18.1
- Each place on the Places page shows its map above what's kept there: its own pin, or the pin of the place it's in (a garage shows the house), plus things with pins of their own. A place with no pin offers **Drop a pin…**.

## November 5 — security update

### 0.18.0
- Reviewed against NIST guidance (SP 800-63B-4, 800-52r2, 800-53, 800-218).
- **Master passwords**: at least 15 characters, checked against a blocklist; a shorter existing password gets a suggestion on the Overview.
- **PBKDF2-HMAC-SHA256** (NIST-approved) locks the vault key from now on; older vaults move over at the next password change.
- **Security log** under Reports & backup: unlocks, failed unlocks, pairing, password changes, restores.
- Restoring over an existing vault asks for its current password (or logs that it's forgotten).
- Phone connections use AES-GCM only; the PC's certificate keys are encrypted with Windows (DPAPI).
- Reports are made in memory, never in a temporary file. Backup restore refuses crafted zip files.
- Phone app 1.0.2: no screenshots or recent-apps previews; pairing secret kept in secure hardware.
- Electron 44.10.2 (security fixes).

## November 5 — newer satellite view

### 0.17.1
- **Newer, sharper satellite view** from Mapbox, with street names. If Mapbox's pictures don't load, the map falls back to the USGS photos.
- Phone app 1.0.1 updates itself from your PC to show them.

## November 4 — new phone app

### 0.17.0
- **New phone app, registered with Google** (com.hpmnt.estateiq), as Android will require for apps installed outside an app store. It still installs from your PC and updates itself from it.
- The older phone app can't update to the new one; its Overview says how to switch: pair the phone again (which installs the new app), then uninstall the old one.
- **Pin things with the phone's GPS**: **Here** next to *On the map*, or **My location** in the pin map.
- The phone app targets Android 16.

## November 3 — maps

### 0.16.4
- The **Beta** label also shows on the lock screen, in the window's title, and on the phone app's Overview.

### 0.16.3
- **EstateIQ is now an open beta.** A **Beta** label sits next to the name, and Settings shows the version as "beta". Please report anything odd, and keep automatic backups on.

### 0.16.2
- **Pull down to sync** in the phone app: pull any page down from its top and let go at **Release to sync**. A spinner shows while it syncs, then whether it worked. (Pulling on a map still moves the map.)

### 0.16.1
- **Satellite view**: **Satellite** at the top right of any map shows aerial photos, with town and road names when zoomed out and sharp enough close up to pick out a single house. **Map** goes back, and each PC and phone remembers the choice. The pictures come from the U.S. Geological Survey (United States only).
- **Phone app 0.9.3** shows satellite view too.

### 0.16.0
- **Maps**: give a place a pin on the map, such as your house, a cabin, a storage unit or the bank with your safe deposit box. Search for an address or click the spot, and drag the pin to fine-tune it. Everything kept there shows at that pin, and a thing kept elsewhere (a boat at the marina) can have its own pin. See [Household and places](Household-and-Places#maps).
- **The Household map**: every pin with what's there and what it's worth, following the filters you've chosen.
- **Filter by where it's kept** on the Household, Firearms, Ammunition and Gear pages: one place and the places inside it, or what has no place yet.
- **Phone app 0.9.2** shows maps too, and drops pins with a tap. Like other private details, they stay hidden until you tap **Show**.
- The map pictures come from OpenStreetMap while a map is open, and an address search sends what you type there. Nothing about your inventory is sent.

## November 1 — EstateIQ

### 0.15.2
- **A built-in user guide.** Press **F1** anywhere, or click **?** on a page or dialog, and the guide opens at that topic: in its own window on the PC, full screen in the phone app (**More › Help**). Contents, search and screenshots.
- **The phone app hides where things are kept and what they're worth**, as it already did serial numbers. Tap **Show** and use your fingerprint or screen lock to see them for 5 minutes. Places, the walkthrough and safe checks stay locked until then.

### 0.15.1
- **Accessories follow their firearm**: gear mounted on a firearm is kept wherever that firearm is stored, and moves with it. Its edit form says where, instead of asking. Taken off the firearm, an accessory can be kept anywhere again.
- **Saving is more reliable** when an antivirus or backup program holds the data file for a moment.

### 0.15.0
- **EstateIQ updates itself.** It checks this site for a new version every 4 hours, downloads it in the background, and installs it while it's in the notification area and the PC isn't being used, or when you quit it. Then it starts again by itself. See [Installing EstateIQ](Installing-EstateIQ#updates).
  - Only updates **signed with EstateIQ's release key** are installed, and the download must match its signed checksum.
  - **Settings › Updates** shows your version, has **Check now** and **Restart and update**, and turns automatic updates off. Nothing about your inventory is sent.
- The first version published on GitHub.

### 0.14.3
- **Schedule upkeep from the Upkeep page**: **Schedule** asks what it's for (a household thing or the house itself), then suggests its tasks from the library. In the **Library**, every entry has **Schedule…** too.
- **Last done**: when adding tasks, enter when they were last done, and the next one is counted from then.
- **Next due**: set a task's next due date under **Edit**. It holds until the task is logged as done. An *As needed* task with a date is a one-time job.

### 0.14.2
- Tall photos now show whole in an item's photo frame, instead of only their top part.

### 0.14.1
- The phone app now loads new screens from the PC right after a sync. Before, a window left open during the sync kept the old screens until the app was restarted.

### 0.14.0
- **Armory Desk is now EstateIQ**, with a new icon: a house over a ledger. Your vault, paired phones, settings and backups carry over by themselves on the first start, and the same password opens it. Backups are now `.estateiq` files; `.armorydesk` and `.ironroll` backups still restore.

## November 1 — the whole household

### 0.13.0
- **Vehicles**: mileage (or engine hours for a boat or riding mower) with its history, upkeep by months or miles, whichever comes first, and registration and inspection dates with **Renewed…** and **Passed…**.
- **Documents** page: documents grouped by whose they are, what to renew soon, and a printable list for an emergency binder.
- **Supplies and the Shopping list**: counts with a reorder point; low supplies go on the shopping list by themselves, grouped by store.

### 0.12.0
- **Upkeep**: schedules for household things and the house itself, from a library of what makers' manuals and safety agencies say each needs, with sources; service entries with who did it and what it cost.
- **Walkthrough**: claim readiness room by room, and a walkthrough on the phone to tick off, photograph and add what's in each room.
- **Room photos** on places, **replacement cost** on items, and the **claim inventory** report.

### 0.11.0
- **The whole household**: items in categories with fields of their own (appliances, electronics, furniture, valuables, tools, vehicles, documents, consumables).
- **Places**: where things are kept, as a tree of rooms and storage spots.
- **Warranties and owner's manuals** on every item.
- **Hide the Armory** behind the master password.

## November 1 — maintenance and records

### 0.10.1
- The phone app fits the screen on large phones and with larger text: five tabs at the bottom, with the rest under **More**.

### 0.10.0
- **Maintenance**: each firearm gets a cleaning checklist summarized from its maker's owner's manual, plus **parts that wear** tracked by rounds and days.
- **Who has it**: firearms and gear lent out, at the gunsmith or in a vehicle.
- **Safe check**, **insurance coverage**, **accuracy groups** on range trips, **12-month charts**, the **estate packet**, the **acquisition & disposition record**, **import from a spreadsheet**, and **automatic backups**.

## October 31 — the phone app grows up

### 0.9.2
- **Runs in the notification area**: closing the window keeps EstateIQ running so phones can sync; it can also start with Windows.

### 0.9.1
- **Swipe between photos** on an item's page. Photos and documents are removed only under Edit.

### 0.9.0
- **Ammunition market prices**: per-caliber prices you set, and online price checks from the phone by barcode.

### 0.8.0 – 0.8.2
- **Share reports** by email or any app, with a **sharing log** of every report that leaves.
- Reports restyled as formal documents.
- The barcode scanner reads more barcodes, with a light, zoom and **photo of the barcode**.

### 0.7.0 – 0.7.1
- **Barcode scanning**, with online lookup from the phone (only the barcode number is sent).
- **Coming up**, **value history**, **find anything**, the ammunition **shopping list** and the **quick range log**.
- **Serial numbers masked** in the phone app until a fingerprint shows them.

### 0.6.0 – 0.6.1
- **The phone app works away from home**, with its own encrypted copy of the inventory that syncs with the PC.
- The **Heritage** look: walnut, parchment and aged brass.

## October 27–30 — the beginning

### 0.5.x
- **Fingerprint unlock** in the phone app, and the phone app **updates itself** from the PC.

### 0.4.0
- The **Android app**, paired with a QR code and pinned to your PC.

### 0.1 – 0.3
- **Ironroll**, then **Armory Desk**: an encrypted inventory of firearms, ammunition and gear, with photos, documents, a range logbook, insurance reports, encrypted backups and phone access over the home Wi-Fi.
