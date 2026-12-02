# Installing apps on Sealion 7 and DiLink 5 (APK)

The installation method depends on the model, market and full multimedia build number. One owner installing an app does not establish that the same method works on every version of that model. Compare the long number in System information, as well as the OTA version, with the walkthrough you are following.

Last updated: December 2, 2026

## Is your car DiLink 5?

Look at the multimedia software version in the system information section of the car settings:

- **If it starts with 51** (for example 51.1.2.2411280.1): DiLink 5. The Sealion 7 and Tang 2025 are in this group.
- **If it starts with 23:** the DiLink 5 group seen on some Seal and Seal U cars built in 2025.
- **If it starts with 13:** DiLink 3; see the [APK not installing guide](https://yoldas.io/en/guides/byd-apk-not-installing).

Depending on the model, DiLink 5 cars use Android 11 or 12. Yoldaş works in both groups; it chooses the DiLink 5 path by itself from the version number ([DiLink 3, 4 and 5 guide](https://yoldas.io/en/guides/byd-dilink-3-4-5)).

## Sealion 7 / 3.3.0 example

An owner walkthrough dated 21 September 2026 reports wireless ADB installation on a Sealion 7 running 3.3.0. It uses a MacBook, an iPhone hotspot and Buddy-Load; Buddy-Load also has a Windows version. The full build number is not shown, so this is not a vehicle test or a confirmed USB method for 51.1.4.2606030.1.

## USB: opening a file and using a special folder

Opening an APK in the file manager and using the special installer triggered by a USB stick are separate methods. For the latter, the folder belongs in the root of the stick. Its name includes the words and spaces, for example `Third Party Apps 90`, not just the country number. This is the naming example for Türkiye, not a guarantee for your software. No prompt or an allow-list error may mean this route is unavailable on that version.

## Wireless ADB on the Sealion 7

In the linked Sealion 7 example, the owner repeatedly taps the factory-reset **label** in Settings → Version, turns the display to portrait and enables ADB on the developer page. **Do not press the actual reset button or confirm a factory reset.** The car and computer join the same Wi-Fi, then the APK is installed from the computer. Labels can differ; do not assume other BYD models use this entry method. ADB may need enabling again after sleep or a restart.

1. **Connect from your computer to the car**

Find the car's address on the network and type `adb connect CAR-ADDRESS:5555` on your computer. If the car screen asks "Allow debugging?", confirm.
2. **Install the APK**

Run `adb install -r your-downloaded-file.apk`. When you see "Success", installation is complete.

[Download Yoldaş](https://yoldas.io/en/download) · [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)

## What is the QR code asking you to approve?

A QR code shown by BYD for APK installation or service access is different from Yoldaş phone pairing. An IMEI-based service password is not QR approval either. For owners who prefer not to downgrade, communities also share paid QR approval / ADB activation services from independent providers based in China. Search the web or Telegram for `BYD QR unlock` or `BYD ADB QR`, adding your model and full version. Yoldaş does not provide this service, collect payment or partner with these providers. Confirm compatibility, scope and price with the provider; we do not guarantee the outcome. This is separate from the community's free downgrade walkthrough.

## Downgrade walkthrough and installation help

Our Telegram community shares a Turkish PDF covering installation by downgrading. It covers the 13.1.32 / 13.1.33 software families, not Sealion 7 or DiLink 5. Before choosing files, compare your model, region and full software version with current information in the Installation topic. Version and update details in older documents may have changed.

[Installation guide (Turkish PDF, Telegram)](https://t.me/yoldas_io_community/3/145)

If you get stuck during installation, you can post in our Telegram community's Installation topic. [Installation help on Telegram](https://t.me/yoldas_io_community/3)

## After installing Yoldaş

The Yoldaş helper is set up after the app is installed. It cannot remove the initial APK installation block or approve a BYD QR code. If cluster projection or a theme does not work, check the helper connection first; if the problem continues, tell us what Yoldaş displays.

Yoldaş downloads new versions; the car's permissions determine whether they can be installed. If the car blocks the update, you may need to install the latest APK through your working USB or ADB route.

Recording and phone connectivity with the car off depend on the multimedia unit staying awake and the network connection. There is no single sleep timeout that applies to every DiLink 5 car.

[Yoldaş](https://yoldas.io/en/install#yardimci) · [Download Yoldaş](https://yoldas.io/en/download)

## Sources and illustrated walkthroughs

- [BYD Forum — Sealion 7](https://byd.forum/topic/8-sealion-7-installing-apps/)
- [BYD Club Italia — Sealion 7](https://byd-club-italia.github.io/byd-club-italia-guides/sealion7.html)
- [SmartHomeAssistent — Sealion 7 / 3.3.0 (21.09.2026)](https://www.smarthomeassistent.de/apps-auf-dem-byd-sealion-7-installieren-so-gehts/)
- [Buddy-Load 0.1.0 — Windows / macOS](https://github.com/charleschowsg/buddy-load/releases/tag/v0.1.0)
- [Sealion 7 — jasoisjaso](https://github.com/jasoisjaso/byd-sealion7)

## Frequently asked questions

### Can apps be installed on a Sealion 7?

The installation method depends on the model, market and full multimedia build number. One owner installing an app does not establish that the same method works on every version of that model. Compare the long number in System information, as well as the OTA version, with the walkthrough you are following.

### Do I need ADB on DiLink 5?

Opening an APK in the file manager and using the special installer triggered by a USB stick are separate methods. For the latter, the folder belongs in the root of the stick. Its name includes the words and spaces, for example `Third Party Apps 90`, not just the country number. This is the naming example for Türkiye, not a guarantee for your software. No prompt or an allow-list error may mean this route is unavailable on that version.

### How does Yoldaş get updates on DiLink 5?

Yoldaş downloads new versions; the car's permissions determine whether they can be installed. If the car blocks the update, you may need to install the latest APK through your working USB or ADB route.

### Can apps be installed on a Sealion 7 with European software?

An owner walkthrough dated 21 September 2026 reports wireless ADB installation on a Sealion 7 running 3.3.0. It uses a MacBook, an iPhone hotspot and Buddy-Load; Buddy-Load also has a Windows version. The full build number is not shown, so this is not a vehicle test or a confirmed USB method for 51.1.4.2606030.1.

## Other guides

### [Do BYD cameras record?](https://yoldas.io/en/guides/does-byd-record-dashcam)

Which models have BYD's own recorder, why the 360° cameras don't record, and recording with all four cameras without buying a dashcam.

### [Best apps for BYD](https://yoldas.io/en/guides/best-apps-for-byd)

Apps that are useful on the BYD screen for maps, music, video, dashcam and control from your phone.

### [YouTube, Netflix, Google Maps on a BYD](https://yoldas.io/en/guides/byd-youtube-netflix-google-maps)

Which apps are built into the BYD screen and which you install; Google Maps on the instrument cluster, YouTube while charging.

### [BYD CarPlay and Android Auto](https://yoldas.io/en/guides/byd-carplay-android-auto)

Which BYDs connect wired or wireless, how to connect, and putting the CarPlay map on the cluster behind the steering wheel.

### [Does BYD have sentry mode?](https://yoldas.io/en/guides/does-byd-have-sentry-mode)

Which markets have BYD's own sentry mode and which don't; watching your parked car with Yoldaş.

### [APK not installing on a BYD](https://yoldas.io/en/guides/byd-apk-not-installing)

USB: opening a file and using a special folder. What is the QR code asking you to approve?

### [Before and after a BYD update](https://yoldas.io/en/guides/byd-software-update)

What a BYD update can do to installed apps, what to save before you install it and how to bring Yoldaş back afterwards.

### [BYD 360 camera](https://yoldas.io/en/guides/byd-360-camera)

Ways to open the 360° camera, the transparent chassis view, and watching and recording all four cameras from your phone.

### [BYD 12 V battery dead](https://yoldas.io/en/guides/byd-12v-battery)

What happens when the 12 V battery dies, how to get in, when BYD charges it on its own, and keeping an eye on the voltage.

### [BYD tyre pressure](https://yoldas.io/en/guides/byd-tyre-pressure)

Recommended cold tyre pressures model by model (bar, kPa, psi) and how to see the pressure on the screen or on your phone.

### [BYD app not connecting](https://yoldas.io/en/guides/byd-app-not-connecting)

What to try against car-adding, connection and service errors in the official BYD app; a phone app independent of BYD.

### [What are BYD DiLink 3, 4 and 5?](https://yoldas.io/en/guides/byd-dilink-3-4-5)

How to find your DiLink generation and software version, and what the first digits of the version decide in Yoldaş.

### [BYD screen rotation](https://yoldas.io/en/guides/byd-screen-rotation)

Ways to turn the rotating screen to landscape and portrait, which models have a rotating screen, and a shortcut for cars with no steering wheel button.

### [Installing an APK on a BYD from a USB stick](https://yoldas.io/en/guides/install-apk-byd-usb)

Copy the APK to a USB stick on your computer and open it on the car screen. Step by step, with the permission prompt and common problems.

### [How to verify an APK's SHA-256 hash](https://yoldas.io/en/guides/verify-apk-sha256)

Calculate the hash of the APK you downloaded on your computer and compare it with the value on the download page.

### [How to choose a car app for your BYD](https://yoldas.io/en/guides/choose-car-app-byd)

A checklist for recording reliability, where data stays, language, installation and update signing.

### [Automations: what they do and how to use them](https://yoldas.io/en/guides/how-to-use-automations)

Learn what triggers, conditions and steps mean, how to set up your first automation and how to import one from a file.

### [Charging price and trip cost](https://yoldas.io/en/guides/charging-price-and-trip-cost)

Enter a price for each charge and see trip cost based on what you actually paid.
