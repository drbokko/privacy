---
title: Privacy Policy – DX Air Ranger
---

# Privacy Policy – DX Air Ranger

_Last updated: 28 December 2026_

DX Air Ranger ("the app") is an amateur-radio app for iPhone and iPad that shows live DX cluster spots. This policy explains what data the app handles. In short: **the developer does not collect, receive or store any personal data from the app.** There are no accounts, no analytics, no advertising and no tracking.

## 1. Who is responsible

HB9FSI
Vittorio Boccone
Pilgerweg 5C, 5413 Birmenstorf AG, Switzerland
Email: drbokko@gmail.com

## 2. What stays on your device

The following is stored only on your device and is never sent to the developer:

- your callsign and Maidenhead grid locator
- your list of DX cluster nodes, filters, sort order and display settings (km or miles)
- the optional `rigctld` host and port
- a cached copy of the public DXCC prefix list (`cty.dat`)

Deleting the app removes this data.

## 3. Connections the app makes

The app talks directly to the services below. The developer runs none of them and receives nothing from them.

**DX cluster nodes (telnet).** The app connects to the cluster nodes in your list. To log in, it sends your callsign, as the cluster protocol requires. The node operator also sees your IP address and the commands the app sends (for example a request for recent spots). DX spots are public by nature. These nodes are operated by third parties, and their own policies apply. You can edit or remove nodes in Settings. The default nodes are examples that you can replace.

**Country-files.com.** On first launch and about every 30 days, the app downloads the public `cty.dat` prefix list to work out the country and continent of each callsign. Like any web request, this exposes your IP address to that server. No callsign or personal data is sent.

**Apple Maps (MapKit).** The Map tab uses Apple MapKit. Apple receives the map requests needed to display tiles, under Apple's privacy policy (https://www.apple.com/legal/privacy/).

**Your own radio setup (optional).** If you turn on radio control, the app connects to a Hamlib `rigctld` server at the host and port you enter, normally on your home network. It reads and sets frequency and mode. This traffic does not go to the developer.

## 4. Location

The app asks for location permission only when you tap "Find my locator". It reads your position once, converts it on the device to a grid locator, and stores only the locator. The coordinates are not stored, not sent over the network by the app, and not shared. You can also type your locator by hand and decline the permission. You can withdraw the permission at any time in iOS Settings.

## 5. Local network

iOS asks for local-network permission because the app can connect to a `rigctld` server on your network. It is used only for that purpose.

## 6. Data collected by Apple

Apple may give the developer aggregated, anonymous statistics (for example downloads, and crash reports if you have opted in to share them in iOS). These contain no information that identifies you to the developer.

## 7. Children

The app is not directed at children and collects no personal data from anyone.

## 8. Your rights

Because the developer holds no personal data about you, there is nothing to access, correct or delete on the developer's side. If you are in Switzerland, the EU or the UK, you have rights under the Swiss Federal Act on Data Protection and the GDPR, including access, correction, deletion and objection. You can contact the developer at the address above about any of them. For data held by cluster node operators, country-files.com or Apple, please contact those parties.

## 9. Changes

If the app's data handling changes, this policy will be updated and the date at the top changed. Changes that matter will also be noted in the app's release notes.

## 10. Contact

Questions about this policy: drbokko@gmail.com
