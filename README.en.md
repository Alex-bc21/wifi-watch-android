# Wi-Fi Watch 0.2.0

Android Wi-Fi connection diagnostics, baseline comparison and local change history. **[Українська](README.md)**

## Downloads

- [wifi-watch-0.2.0-debug.apk](https://github.com/Alex-bc21/wifi-watch-android/releases/download/v0.2.0/wifi-watch-0.2.0-debug.apk)
- [wifi-watch-0.2.0-source.zip](https://github.com/Alex-bc21/wifi-watch-android/releases/download/v0.2.0/wifi-watch-0.2.0-source.zip)

[SHA-256](https://github.com/Alex-bc21/wifi-watch-android/releases/download/v0.2.0/SHA256SUMS.txt) · [All releases](https://github.com/Alex-bc21/wifi-watch-android/releases)

Share the [project page](https://github.com/Alex-bc21/wifi-watch-android). [Report an issue](https://github.com/Alex-bc21/wifi-watch-android/issues). Public downloads do not require a GitHub account.

**Android 12+ / API 31. Russian interface. Experimental debug APK.** The app does not guarantee network safety and is not antivirus software.

## What it checks

Android-exposed properties of the current Wi-Fi network: security type, VALIDATED/CAPTIVE_PORTAL, DNS, gateway, system HTTP proxy, Private DNS and SSID/BSSID when available. Save a user-selected baseline and compare changes. WPA/WPA2 PSK is not presented as an invented exact cipher; Enterprise certificates are not checked. Missing fields and incomplete signals do not mean success.

History distinguishes real changes from SSID/BSSID disappearing and returning without unnecessary duplicates. Comparison cache is for history only, never a current observation or proof of trust. Roaming, mesh, MLO, DHCP and faults may explain changes without an attack. No detected risk signs does not mean a safe network.

There is no device scanning, interception of others' traffic, VPN, root, certificate installation or automatic Wi-Fi disconnection. A button opens the system panel for the user to decide. Samsung's internal detector and other app pages are not read.

## External and background checks

External checking is off by default. After explanation and opt-in, one HTTPS GET to `https://connectivitycheck.gstatic.com/generate_204` runs for a new Wi-Fi path while the app is open, at most once per minute. Manual checking and an off switch are available. Google receives the IP address and request metadata, not SSID/BSSID, history, passwords, cookies or other apps' data.

The request is bound to the chosen Network through the system resolver/Network.openConnection, without mobile fallback, raw DNS or changing Private DNS. Standard TLS/hostname validation remains enabled; redirects are not followed. VPN, unknown routing or a different primary connection cause a skip. Path changes, disabling the feature or leaving the app cancel/discard the result. Results expire after 5 minutes. One HTTP 204 does not establish authentic DNS, absence of MITM or availability of all websites.

Background observation is opt-in, using a PendingIntent network callback and short one-off JobScheduler snapshot. There is no periodic polling, external background request, coordinate reading, continuous-location permission or foreground service. At most one event per minute; events for a vanished network are skipped. Doze/Samsung restrictions can prevent delivery, and changes within an existing connection can be missed. Reopen the app after reboot or force-stop. Notifications are at least 15 minutes apart; identical states are suppressed.

## Data and permissions

ACCESS_NETWORK_STATE, ACCESS_WIFI_STATE and INTERNET are normal permissions. A button requests COARSE/FINE_LOCATION only for SSID/BSSID; precise while-in-use permission and enabled system location affect availability. Coordinates are not read. NEARBY_WIFI_DEVICES is not requested. POST_NOTIFICATIONS is optional on Android 13+.

Up to 100 events and 20 baselines remain in internal SharedPreferences. No cloud, analytics or export; cloud backup/device transfer are excluded. History and baselines can be deleted. No additional file encryption is implemented; protection relies on Android's application sandbox. Notifications omit network identifiers.

## Install, build and verify

Open the APK on Android 12+. Allow installation from the selected source if Android requests it. VersionCode increased from 1 to 2; applicationId and `local_observations` are preserved. The previous local debug certificate is retained. Update over 0.1 without uninstalling; in-place data preservation has not been tested on a phone. The key is excluded from sources.

Java 17, minSdk 31, compileSdk/targetSdk 35, Build Tools 36.0.0, AGP 9.3.1, Gradle 9.5.0. Compatibility with a particular S25 One UI version needs device testing. This is a prototype, not a Google Play release.

```powershell
./scripts/build.ps1 -SdkRoot 'C:\path\Android\Sdk' -JavaHome 'C:\path\jdk' -Offline
```

The script uses the installed SDK/wrapper, does not download SDK components, automatically accept new licenses or install the APK. Missing Maven dependencies stop an offline build. If gradlew.bat is absent, pass `-GradleBat` pointing to Gradle 9.5.0.

75 JVM tests, build and lint passed (0 errors, 2 warnings); the existing APK signature/SHA-256 and ZIP integrity were checked. The APK was not rebuilt for its initial publication. These tests do not establish on-device UI, callbacks, permissions, TLS transport or background execution.

Historical reports and API references are in `docs/VERIFICATION-0.2.0.md`, `docs/VERIFICATION.md` and `docs/ANDROID-SOURCES.md` inside the full archive. No separate license for the author's code has been selected.
