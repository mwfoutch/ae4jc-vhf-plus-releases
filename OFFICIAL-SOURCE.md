# Official source

AE4JC VHF+ Companion (short name AE4JC VHF+) is an Android VHF/UHF scanner by Matthew Foutch, AE4JC. Not affiliated with Airspy.

## Where official builds come from

I publish official sideload builds only on this repository's [Releases page](https://github.com/mwfoutch/ae4jc-vhf-plus-releases/releases). [ae4jc.com](https://www.ae4jc.com/) links here; it doesn't host the files. The other official source is the Google Play version, package `com.ae4jc.vhfscanner.classic` from my developer account AE4JC, which ae4jc.com will link once it's public. Download only from these places. A file signed with any other certificate isn't mine, and an app store listing under this name from any other developer isn't mine.

## How to check a file

| Item | Value |
|------|-------|
| Package ID | `com.ae4jc.vhfscanner.sideload` |
| Signing certificate SHA-256 | `e91fddff2ce145440a8a5315538e78e24ba74a938f0aa47afdd04a60a5ed0a56` |

Each release lists its file hashes in `SHA256SUMS`. Check the file with `sha256sum`, then check the certificate with `apksigner verify --print-certs`. The certificate stays the same across releases unless a key change is announced at [VHF+ signing](https://www.ae4jc.com/vhf-plus-signing/). If either value doesn't match, don't install it. If you've already installed it, uninstall it without opening it.

## License and names

The source is GPL-3.0-only and included with each release. The license covers the code and its files. It gives no rights to the AE4JC name or callsign. If you build from this source, please give your build its own name and package ID. A build someone else makes from this source is not an official AE4JC build, and I don't give permission to use the AE4JC name in a way that suggests it's mine.

## Report a fake

Report a copy or fake listing through [ae4jc.com/contact](https://www.ae4jc.com/contact/) or @AE4JC on X.
