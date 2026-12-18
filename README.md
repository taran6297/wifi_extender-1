# Wi-Fi Relay — turn a spare Android phone into a Wi-Fi extender

The spare phone joins your JioFiber Wi-Fi where the signal is still strong. It then creates its own
Wi-Fi network for devices in weak-signal rooms and relays their traffic back to the router.

- Works on Android 5.0 and newer, **without root**.
- No ads, no tracking, no third-party code. Every line of source code is in this folder.
- Traffic is relayed only over the phone's Wi-Fi, never over its mobile data.
- The relay listens only on the extender network, which is protected by your password.

## What to expect (please read)

- A phone has small antennas. It extends the reach of your Wi-Fi, but speed through it is usually
  about half of what the phone itself gets. A dedicated mesh extender will always do better.
- Android does not let normal apps run a regular hotspot that shares Wi-Fi. This app therefore uses
  **Wi-Fi Direct + a proxy**, so each device that joins needs a one-time **proxy setting**
  (the app shows exact steps and values).
- Browsing, YouTube/Netflix, WhatsApp messages, email and most apps work. Some online games and
  some voice/video calls ignore proxy settings and may not connect through the extender.
- **Check your phone's settings first.** Many phones (for example Samsung's "Wi-Fi sharing" option
  under Mobile Hotspot) can already re-share Wi-Fi through the hotspot. If yours has that, use it:
  it needs no proxy setup on other devices.

## 1. Build the app (get the APK file)

**Option A — Android Studio (free, Windows/Mac/Linux)**
1. Install Android Studio from developer.android.com/studio.
2. Unzip this folder, then in Android Studio choose **File › Open** and select the `WiFiRelay` folder.
3. Wait for "Gradle sync" to finish (it downloads the build tools the first time).
4. Choose **Build › Build App Bundle(s) / APK(s) › Build APK(s)**.
5. Click **locate** in the pop-up. The file is `app/build/outputs/apk/debug/app-debug.apk`.

You can also plug the spare phone in with USB debugging on and press the green ▶ Run button.

**Option B — free GitHub build in the cloud (no software to install)**
1. Create a free GitHub account and a new **private** repository.
2. Upload the contents of this folder, including the hidden `.github` folder.
3. Open the **Actions** tab. The "Build APK" job runs automatically (about 5 minutes).
4. Open the finished run and download **WiFiRelay-apk** from "Artifacts". Unzip it to get the APK.

## 2. Install it on the spare phone

Copy `app-debug.apk` to the phone and open it. If asked, allow "Install unknown apps" for your file
manager. Android may show a Play Protect notice because the app is not from the Play Store; choose
**Install anyway**.

## 3. Use it

1. On the spare phone, connect to your JioFiber Wi-Fi (the 5 GHz network if the signal is good there).
2. Place the phone about halfway between the router and the weak-signal area, on its charger.
3. Open **Wi-Fi Relay**, optionally change the network name and password, then tap **Start extender**.
   Allow the "Nearby devices" (Android 13+) or "Location" (older Android) permission. Android needs it to
   create a Wi-Fi Direct network. The app does not use your location.
4. Tap **Keep running with the screen off** and set the app to "Unrestricted" / "Don't optimise".
5. On each other device, join the `DIRECT-WR-…` network with the password shown. Then set its proxy:
   - Host **192.168.49.1**, Port **8282** (Manual), or
   - Auto-config URL **http://192.168.49.1:8282/proxy.pac**

   The app's screen shows where this setting is on Android, iPhone, Windows and Mac.

## Settings

- **Band:** *Auto* is the most reliable choice. Most phones have one Wi-Fi radio, so the extender network
  usually has to use the same band as the phone's link to the router. If 2.4 GHz or 5 GHz fails to
  start, switch back to Auto.
- **Proxy port:** 8282 by default. Change it only if the app reports that the port is busy.
- On Android 9 and older, the phone picks the network name and password itself, and the app shows them.

## Troubleshooting

| Message / problem | Fix |
|---|---|
| "Wi-Fi Direct is busy" | Turn off Mobile Hotspot, screen mirroring/Smart View and Nearby Share, then turn Wi-Fi off and on. |
| "Could not create the extender network" | Set Band to Auto. On Android 12 and older, also turn on Location. |
| Device joined but no internet | Check the proxy setting on that device (host 192.168.49.1, port shown in the app). |
| Stops after a while | Allow it to run in the background (step 3.4). Some brands (Xiaomi, Oppo, Vivo, Realme) also need "Autostart" enabled for the app. |
| A page says "Wi-Fi Relay: 502" | The spare phone lost its connection to the router, or that website is unreachable. |

## How it works (for the technically curious)

`RelayService` creates a Wi-Fi Direct group, in which the phone acts like an access point at 192.168.49.1.
It runs `ProxyServer`, a small HTTP/HTTPS proxy that supports CONNECT tunnels, on that address.
Outgoing connections and DNS lookups are bound to the phone's Wi-Fi `Network` object through
`ConnectivityManager`, so mobile data is never used. A foreground service, a wake lock and a Wi-Fi
high-performance lock keep it running.
