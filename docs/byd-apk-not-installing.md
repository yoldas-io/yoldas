# APK not installing on a BYD: causes and fixes

Did you get a message like "install blocked" when installing an app on your BYD screen? This guide explains what the messages mean, what changed in which software version and the ways BYD owners install apps on a locked screen.

Last updated: December 2, 2026

## First identify what is being blocked

The installation method depends on the model, market and full multimedia build number. One owner installing an app does not establish that the same method works on every version of that model. Compare the long number in System information, as well as the OTA version, with the walkthrough you are following.

## Depending on the message you see

### "For your driving safety and system stability, please do not install third party apps"

BYD's installer may be blocking installation. Check the USB, ADB and QR sections below for the screen you see.

### "App not installed"

The file may not have downloaded completely, or an app with the same name but a different signature is already installed. Download the APK again from the [download page](https://yoldas.io/en/download), [verify its SHA-256 hash](https://yoldas.io/en/guides/verify-apk-sha256), and if there is an old copy installed from another source, uninstall it first.

### "No app in the allow list" when trying the USB folder

The password was accepted, but your country's allow list does not include this app. According to BYD owners, on newer DiLink 3 versions the USB folder path mostly gets stuck here. In that case, switch to the service menu path.

### The download does not start in the car's browser

On some versions (reported example: the 2507 group), files downloaded in the car's browser are silently blocked. Copy the APK to a USB stick on a computer.

### No "Install" button, or it is greyed out

BYD's installer may be blocking installation. Check the USB, ADB and QR sections below for the screen you see.

## USB: opening a file and using a special folder

Opening an APK in the file manager and using the special installer triggered by a USB stick are separate methods. For the latter, the folder belongs in the root of the stick. Its name includes the words and spaces, for example `Third Party Apps 90`, not just the country number. This is the naming example for Türkiye, not a guarantee for your software. No prompt or an allow-list error may mean this route is unavailable on that version.

## Wireless debugging (ADB) from the service menu

First enable debugging access in the car. The service-menu entry and required approval vary by software; there is no single service code for every BYD.

USB and ADB methods that use the existing software are available on some cars.

[Install apps on BYD](https://yoldas.io/en/install) · [Sealion 7 and DiLink 5 guide](https://yoldas.io/en/guides/sealion-7-dilink-5-install-apps)

## What is the QR code asking you to approve?

A QR code shown by BYD for APK installation or service access is different from Yoldaş phone pairing. An IMEI-based service password is not QR approval either. For owners who prefer not to downgrade, communities also share paid QR approval / ADB activation services from independent providers based in China. Search the web or Telegram for `BYD QR unlock` or `BYD ADB QR`, adding your model and full version. Yoldaş does not provide this service, collect payment or partner with these providers. Confirm compatibility, scope and price with the provider; we do not guarantee the outcome. This is separate from the community's free downgrade walkthrough.

## Downgrade walkthrough and installation help

Our Telegram community shares a Turkish PDF covering installation by downgrading. It covers the 13.1.32 / 13.1.33 software families, not Sealion 7 or DiLink 5. Before choosing files, compare your model, region and full software version with current information in the Installation topic. Version and update details in older documents may have changed.

[Installation guide (Turkish PDF, Telegram)](https://t.me/yoldas_io_community/3/145)

If you get stuck during installation, you can post in our Telegram community's Installation topic. [Installation help on Telegram](https://t.me/yoldas_io_community/3)

## After installing Yoldaş

The Yoldaş helper is set up after the app is installed. It cannot remove the initial APK installation block or approve a BYD QR code. If cluster projection or a theme does not work, check the helper connection first; if the problem continues, tell us what Yoldaş displays.

Yoldaş downloads new versions; the car's permissions determine whether they can be installed. If the car blocks the update, you may need to install the latest APK through your working USB or ADB route.

[Yoldaş](https://yoldas.io/en/install#yardimci) · [Download Yoldaş](https://yoldas.io/en/download)

## Sources and illustrated walkthroughs

- [BYD Forum — Sealion 7](https://byd.forum/topic/8-sealion-7-installing-apps/)
- [BYD Club Italia — Sealion 7](https://byd-club-italia.github.io/byd-club-italia-guides/sealion7.html)
- [SmartHomeAssistent — Sealion 7 / 3.3.0 (21.09.2026)](https://www.smarthomeassistent.de/apps-auf-dem-byd-sealion-7-installieren-so-gehts/)
- [Buddy-Load 0.1.0 — Windows / macOS](https://github.com/charleschowsg/buddy-load/releases/tag/v0.1.0)
- [BYD Club Italia — DiLink](https://byd-club-italia.github.io/byd-club-italia-guides/generale.html)
- [BYD Dolphin — wheregoes](https://github.com/wheregoes/byd-dolphin-hacking)

## Frequently asked questions

### Why won't an APK install on my BYD?

The installation method depends on the model, market and full multimedia build number. One owner installing an app does not establish that the same method works on every version of that model. Compare the long number in System information, as well as the OTA version, with the walkthrough you are following.

### Is "sha256 is invalid" a BYD error?

No such message has been reported from BYD's installer; the phrase appears online in the install tools of other devices. To make sure the Yoldaş file you downloaded is not corrupted, verify its hash as shown in the SHA-256 guide.

### Do I need to downgrade the car's software to install?

USB and ADB methods that use the existing software are available on some cars. [Installation guide (Turkish PDF, Telegram)](https://t.me/yoldas_io_community/3/145)

### Do the apps I installed stay after a BYD update?

According to BYD owners, installed apps mostly stay after regular updates; they can be removed in major version changes and in updates done at the dealer. The install path can also close. Details are in the BYD software update guide.

### What is the QR code asking you to approve?

A QR code shown by BYD for APK installation or service access is different from Yoldaş phone pairing. An IMEI-based service password is not QR approval either. For owners who prefer not to downgrade, communities also share paid QR approval / ADB activation services from independent providers based in China. Search the web or Telegram for `BYD QR unlock` or `BYD ADB QR`, adding your model and full version. Yoldaş does not provide this service, collect payment or partner with these providers. Confirm compatibility, scope and price with the provider; we do not guarantee the outcome. This is separate from the community's free downgrade walkthrough.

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

### [Installing on Sealion 7 and DiLink 5](https://yoldas.io/en/guides/sealion-7-dilink-5-install-apps)

How to recognize DiLink 5, the two install paths BYD owners use and the settings to turn on after installing.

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
