# Longblock Beta

Beta builds of **Longblock** for Android and Windows, a shop book for your vehicles: specs, service schedule, fuel, parts on the shelf, step-by-step jobs, datalogs and a diagnostics assistant.

## Install (Android)

1. On your phone, tap **[Download Longblock Beta 1.0.0-beta.11](https://github.com/SENTIENTRP/revworks2025-longblock-beta/raw/main/builds/Longblock-Beta-1.0.0-beta.11.apk)**.
2. Open the downloaded file and allow the install when Android asks.

Older builds are in the [builds](builds) folder.

To update, install the new APK over the old one. Your garage carries over. **Don't uninstall first**, or your garage on the phone is deleted.

## Install (Windows)

1. Download **[Longblock Beta Setup 1.0.0-beta.11](https://github.com/SENTIENTRP/revworks2025-longblock-beta/raw/main/builds/Longblock-Beta-Setup-1.0.0-beta.11.exe)** (about 95 MB). Windows 10 or 11, 64-bit.
2. Run it. The beta isn't code-signed yet, so Windows shows **"Windows protected your PC"**: click **More info → Run anyway**.
3. To update, run the newer setup over the old one. Your garage carries over.

**Phone and PC together:** in both apps tap the **gear** at the top → **Phone sync**. Turn it on on the PC, then scan its QR code with the phone. Both need to be on the same home Wi-Fi. Allow Longblock through the Windows firewall when it asks.

## Feedback

In the app: tap the **gear** at the top → **Setup and about** → **Tell us what you found**.

Each beta build works for 30 days, and the app tells you when a newer one is out.

## What's new

**1.0.0-beta.11** (Dec 8, 2026): Settings → AI now has the built-in AI: once accounts go live, sign in and the AI features work with no key (5 uses a month free, 150 with Pro). Your own Groq or Claude key still works and moved under **Use your own AI key**. Every other feature is free for everyone, with no vehicle limit.

**1.0.0-beta.10** (Dec 8, 2026): Groundwork for Longblock accounts. Settings now has an **Account** section; sign-in turns on once the account service goes live, and then your garage will sync between phone and PC anywhere, not just on home Wi-Fi.

**1.0.0-beta.10** (Dec 8, 2026): fixes the phone's + Log sheet always showing the mileage box, and labels jobs made from recall documents as such.

**1.0.0-beta.8** (Dec 8, 2026, Android and Windows): **Recall documents.** In Trouble spots, each recall has a **Recall documents** button with NHTSA's repair procedure / TSB, the owner letter and the defect report. Open them, **Save** them to read offline (on Windows they go into Manuals), or tap **Make a job** to have the AI turn the repair procedure into a step-by-step job.

**1.0.0-beta.7** (Dec 8, 2026, Android): the real fix for the scan tool not loading. Also fixes phone reminders, keep-the-screen-on, and sharing files into Longblock from COBB Accesslink, which had the same problem.

**1.0.0-beta.6** (Dec 8, 2026, Android): fixes the scan tool saying its Bluetooth part was missing, and phone reminders not being sent.

**1.0.0-beta.5** (Dec 8, 2026):

- **Settings** behind the gear at the top: your AI key (add, test, switch, remove), phone options, phone sync, backups, the setup guide and About, all in one place.
- **Scan tool on Windows**: a USB OBD-II cable, or a classic Bluetooth adapter paired in Windows (it shows up as a COM port). Work → Scan tool.
- **Scan tool on the phone** now always shows under Everything → Work, and says so if the app needs updating.

**1.0.0-beta.4** (Dec 8, 2026):

- **Windows beta**: the same beta for your PC, with sync to the phone app over home Wi-Fi.
- **Scan tool** (Everything → Scan tool): connect a Bluetooth OBD-II adapter (ELM327, OBDLink, Vgate, Veepeak; classic or BLE). Read and clear codes and send them to Diagnose, check emissions readiness, read the odometer on newer cars, watch live data and record a log into Datalogs. Classic adapters need pairing in Android's Bluetooth settings first.
- **Reminders**: phone notifications for service coming due and a heads-up a week before. Mileage between your updates is estimated from how much you drive.
- **Recall watch**: checks NHTSA once a day and tells you about new recalls.
- **Scan a receipt** (+ Log → Scan a receipt, or on Spend): take a photo and the AI fills in the store, parts and prices. Tick Bin to put parts on the shelf.

**1.0.0-beta.3** (Dec 7, 2026): Simpler to use. A setup guide on first launch walks you through adding your vehicle, the mileage, what you want to track and the free AI key. The phone now opens in simple mode: four buttons at the bottom (Home, + Log, Jobs, Everything), a quick Log sheet for fill-ups, services, mileage and receipts, and one Everything page with every section. Untick what you don't track to hide it, or turn simple mode off on the Everything page to get the full menus back.

**1.0.0-beta.2** (Dec 7, 2026): Diagnose, Specs lookup and Find intervals no longer fail when the AI's answer has small formatting mistakes ("Expected ',' or ']'…"). Failed AI lookups are now reported automatically.

**1.0.0-beta.1** (Dec 7, 2026): first beta. Add vehicles by VIN with NHTSA and EPA data, AI specs lookup and diagnostics with your own free Groq key, an editable service schedule, fuel log, parts bin, step-by-step jobs with shop-floor mode, and COBB Accessport datalogs. Every Pro feature is unlocked.
