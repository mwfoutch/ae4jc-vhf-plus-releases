# AE4JC VHF+ Companion (sideload beta)

Beta builds of **AE4JC VHF+ Companion** for Android phones without Google Play. It turns an RTL-SDR dongle on a USB OTG cable into a VHF/UHF scanner.

> Official builds come only from this repository by Matthew Foutch, AE4JC. Check the signing certificate fingerprint against the one posted at [ae4jc.com/vhf-plus-signing](https://www.ae4jc.com/vhf-plus-signing/) before installing.
>
> Signing certificate SHA-256: `e91fddff2ce145440a8a5315538e78e24ba74a938f0aa47afdd04a60a5ed0a56`
>
> Where official builds come from, and how to report a fake: [OFFICIAL-SOURCE.md](OFFICIAL-SOURCE.md).

## What it does and doesn't do

- **It never transmits.** It only receives through the RTL-SDR, and it never keys a connected radio.
- **It can set up a connected radio over Bluetooth** after you opt in (see below): frequency, mode, offset and tone on an IC-705, or one memory channel on a BTECH UV-Pro.
- This is a **beta**. Expect bugs and report them (see below).

## Requirements

- Android **8.0 or newer** on an **arm64** phone (64-bit ARM; nearly all current phones). 32-bit and x86 devices are not supported.
- A phone that supports **USB OTG** (host mode), plus an OTG cable or adapter. A charge-only adapter won't work.
- An RTL-SDR dongle. Tested so far: RTL-SDR Blog V3, RTL-SDR Blog V4, NooElec NESDR Mini 2+ and NooElec NESDR Smart v5.
- No SIM or phone service needed. Scanning works offline. You need a connection only to download the app and updates, and for the optional county lookup and the links that open RepeaterBook or ae4jc.com in your browser.
- The **Rtl-sdr driver** app by Martin Marinov, from [F-Droid](https://f-droid.org/packages/marto.rtl_tcp_andro/) or [Google Play](https://play.google.com/store/apps/details?id=marto.rtl_tcp_andro).

## Install with Obtainium (recommended)

[Obtainium](https://github.com/ImranR98/Obtainium) installs apps straight from GitHub releases and tells you when there's an update. It has no accounts.

1. Install Obtainium from its [GitHub releases](https://github.com/ImranR98/Obtainium/releases) (use the `arm64-v8a` APK).
2. Allow Obtainium to install unknown apps when Android asks.
3. In Obtainium, tap **Add App**, paste this repository's URL, and tap **Add**.
4. Install VHF+ from Obtainium. Updates show up there when a new release is posted.

You can also download the APK from the Releases page and check its SHA-256 against the release notes.

## Before you transmit nearby: protect the SDR

RTL-SDR receivers are commonly rated for about +10 dBm (10 mW) at most; the maker doesn't publish a limit for the V4. Any transmitter is far above that. For example, 1 W is +30 dBm, 100 times more. 10 W is +40 dBm, about 1,000 times more. A 50 W mobile is about 5,000 times more. Even short of damage, that RF can knock out the USB connection and freeze the app.

Radio control stays locked until you opt in inside the app (from version 0.1.160) and confirm one of these:

- a **T/R switch or sequencer** that disconnects the SDR when you transmit,
- a **receiver guard or limiter** in front of the SDR, or
- a **separate, well-spaced antenna** for the SDR, accepting the risk.

The choice is never restored from a backup or an imported file; the app asks again after a reinstall.

More on this setup: [Cracking the VHF travel game](https://www.ae4jc.com/articles/cracking-the-vhf-travel-game/).

**Bias tee:** VHF+ has no bias-tee setting and never turns it on. If you use it with other software (for a powered LNA, say), make sure it is off before connecting gear that can't take DC power.

## About the signer

Sideload builds use their own app ID and signing key, separate from the Google Play version. The two install side by side as separate apps. Neither can update the other. Export All Data in one and Import All Data in the other copies your favorites, lockouts, repeaters and logbook across (import replaces what's there).

## Reporting bugs

In the app, open the ⋮ menu and tap **Share event log**. Email it with a short note about your phone, Android version, dongle and what happened to **AE4JC@ae4jc.com**, or send it through [ae4jc.com/contact](https://www.ae4jc.com/contact/).

## License

GPL-3.0-only. Each release includes the exact source for that build as a download.

73, Matthew AE4JC
