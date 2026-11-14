# Privacy and security

EstateIQ holds some of the most private things you have: serial numbers, documents, valuables, where they're kept and firearms. It's built so that only you can read them.

## What leaves your PC

- **Nothing about your inventory**, ever, unless you share a report yourself.
- **Update checks**: the PC asks this site for the latest version number every few hours, and downloads a new installer when there is one. You can turn this off in **Settings › App & updates**.
- **Maps**: while a map is open, its pictures load from OpenStreetMap (satellite pictures from Mapbox, only if you've added your own Mapbox token), and an address search sends what you type there. They see the area you look at, never your inventory.
- **Barcode lookups** (phone app only, after you agree once): when you scan a barcode EstateIQ doesn't know, or check ammunition prices, the phone sends **only the barcode number** to UPCitemdb.com.
- **Find prices** (Ammunition › Prices, only when you click it): opens AmmoSeek on that caliber, or the site you go to, in a window like a web browser's, kept apart from your vault. The site sees the caliber in the address and what you click, never your inventory.
- **AI** (off unless you set it up under **Settings › AI**): only what each button needs goes to *your own* AI server, when you click it: **Read a receipt** sends that receipt; **Suggest from photos** and **List from photos** send those photos; **Ask** (about your inventory) sends only your question, and EstateIQ runs the search itself; **Ask the manual** sends the few manual pages that fit your question; upkeep matching sends the item's name and kind; **Read prices from a page** sends the price-page screenshot you pick (it isn't kept); **Draft with AI** on a claim sends what happened and the names of the things there. With LM Studio or Ollama on the same PC, nothing leaves it. A server on another computer can usually see and keep what you send; a plain `http://` address to another computer has to be allowed first, since photos would cross the network unencrypted. The server's key stays on the PC, encrypted with your Windows account, and isn't in backups or on phones. A paired phone can use the AI **through the PC** (0.30+): it sends its photos or question to EstateIQ on the PC over the paired, encrypted Wi-Fi link, and the PC makes the request; untick **Phones can use it** in **Settings › AI** to stop that. Each request is noted in the security log, with the phone's name when it came from one.
- **Your phone** talks only to your own PC, over your home network. There is no EstateIQ server, no account and no cloud.

## Encryption

- Every item, photo, document and backup is encrypted with **AES-256-GCM**.
- A random key does the encrypting. That key is itself locked with your master password using **PBKDF2-HMAC-SHA256** (600,000 rounds, a NIST-approved method), which makes guessing passwords slow. Vaults made before 0.18 use scrypt until the password is next changed.
- The master password must be at least **15 characters**. Common passphrases, repeated or in-order characters and the app's own name are turned down (NIST SP 800-63B-4). If yours is older and shorter, the Overview suggests changing it.
- The **Security log** (Reports & backup) lists unlocks, wrong passwords, pairing and removing phones, password changes and restored backups.
- Phone connections use only NIST-approved AES-GCM encryption (TLS 1.2 or 1.3). The PC's phone certificate keys are stored encrypted with your Windows account.
- The phone app blocks screenshots and recent-apps previews.
- Your password is never stored, and **a forgotten password can't be recovered**, by anyone.
- Changing the password is instant. Older backups still open with the password they were made with.
- Documents you open in another program are decrypted to a temporary file that's deleted when EstateIQ locks or quits. The only other unencrypted files EstateIQ writes are ones you ask for: PDFs, CSV exports and "save a copy".

## Locking

EstateIQ locks after the PC has been idle for the time you choose (10 minutes unless you change it), when Windows locks and when the PC sleeps. It can also lock when the window is minimized. The PC and each phone lock separately.

## Phones

- **Phone access is off** until you turn it on. Then EstateIQ answers home-network addresses only; nothing is opened on your router.
- Only phones **paired with a one-time QR code** on the PC get in, and each needs your master password. Repeated wrong passwords are slowed down.
- The connection is encrypted with a certificate from a private authority EstateIQ makes on your PC. It's limited to home-network addresses, so it can't vouch for any website. The Android app is told about it at pairing, so nothing needs installing in the phone's settings.
- **The phone's own copy** is the PC's encrypted vault, encrypted once more with a key held in the phone's secure hardware (Android Keystore). A copied file is useless anywhere else.
- **Fingerprint unlock** never stores your password on the phone. It uses a random secret protected by a Keystore key that needs a fresh fingerprint for every use, and that Android deletes when the phone's fingerprints change.
- **Location** is used only when you tap **Here** or **My location** to drop a map pin where you're standing. It becomes that pin and nothing else; EstateIQ never follows your location in the background.
- Serial and document numbers, where things are kept, and values are hidden on the phone until a fingerprint or the phone's screen lock shows them, for 5 minutes at a time.
- Removing a phone, changing the master password or restoring a backup turns fingerprint unlock off for every phone.

## Updates

Updates are accepted only if they're **signed with EstateIQ's own release key**, which never leaves the maintainer's PC, and the downloaded installer matches the signed checksum. An installer that's been changed, even one posted on this site, is not installed.

## Reporting a security problem

Please report security problems **privately**: see [Feedback and security reports](Feedback-and-Security) and the [Security Policy](https://github.com/hpmnt/EstateIQ-releases/security/policy).
