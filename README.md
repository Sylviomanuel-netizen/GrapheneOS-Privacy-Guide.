![BLACKARCH OPS | GrapheneOS Privacy Guide](file_00000000293c81fbab9c8b4f7cf5459b.png)

<h1 align="center">GrapheneOS Privacy Guide</h1>

<p align="center"><strong>BLACKARCH OPS | Research &amp; Investigation</strong></p>

<p align="center">
  <img alt="GrapheneOS" src="https://img.shields.io/badge/GrapheneOS-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=grapheneos">
  <img alt="Android" src="https://img.shields.io/badge/Android-101015?style=for-the-badge&amp;logo=android&amp;logoColor=E82127">
  <img alt="Google Pixel" src="https://img.shields.io/badge/Google_Pixel-101015?style=for-the-badge&amp;logo=google&amp;logoColor=E82127">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-101015?style=for-the-badge&amp;logo=linux&amp;logoColor=E82127">
  <img alt="Privacy" src="https://img.shields.io/badge/Privacy-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMTIgMmw5IDR2NmMwIDUtNCA4LTkgMTAtNS0yLTktNS05LTEwVjZ6TTggMTJsMyAzIDUtNiIvPjwvc3ZnPg%3D%3D">
  <img alt="Security" src="https://img.shields.io/badge/Security-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMTIgMmw5IDR2NmMwIDUtNCA4LTkgMTAtNS0yLTktNS05LTEwVjZ6TTggMTJsMyAzIDUtNiIvPjwvc3ZnPg%3D%3D">
  <img alt="Sandboxing" src="https://img.shields.io/badge/Sandboxing-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJtMTIgMiAxMCA2djlsLTEwIDUtMTAtNVY4em0wIDExdjlNMiA4bDEwIDUgMTAtNSIvPjwvc3ZnPg%3D%3D">
  <img alt="Verified Boot" src="https://img.shields.io/badge/Verified_Boot-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cmVjdCB4PSI0IiB5PSIzIiB3aWR0aD0iMTYiIGhlaWdodD0iMTgiIHJ4PSIyIi8%2BPHBhdGggZD0ibTggMTIgMyAzIDUtNk04IDZoOCIvPjwvc3ZnPg%3D%3D">
  <img alt="Open Source" src="https://img.shields.io/badge/Open_Source-101015?style=for-the-badge&amp;logo=github&amp;logoColor=E82127">
</p>

[Español](README.es.md) · [Official usage guide](https://grapheneos.org/usage) · [Installation guide](https://github.com/Sylviomanuel-netizen/GrapheneOS-Installation-Guide)

An independent educational guide to mobile privacy and security on supported Google Pixel devices. The Pixel 9 is the reference model; this documentation revision has not been newly device-tested.

## Security architecture

GrapheneOS builds on Android's application isolation and verified boot with additional exploit defenses and privacy controls. Security is layered: updates, device integrity, app permissions, account protection and user decisions all matter.

## Configuration roadmap

| Level | Recommended starting point |
|:---| --- |
| Essential | Updates, locked bootloader, strong screen lock, backups and permission review |
| Intermediate | Profile separation, scoped data access, optional sandboxed Google Play and network permission review |
| Advanced | USB restrictions, auto-reboot, attestation and threat-model-based hardening |

## Research and practical guides

| Module | Documentation |
|:---| --- |
| Privacy configuration | [Initial setup and permissions](docs/privacy-configuration.md) |
| Application isolation | [Profiles, Google Play and scoped access](docs/application-isolation.md) |
| Network security | [Vanadium, network permissions, VPN and DNS](docs/network-security.md) |
| Security hardening | [USB and exploit protection](docs/security-hardening.md) |
| Device verification | [Verified Boot and Auditor](docs/device-verification.md) |
| Security checklist | [Review your configuration](docs/security-checklist.md) |

## Important limitations

No OS, VPN or browser guarantees anonymity or immunity from attacks. Avoid unnecessary root access, keep operating system protections enabled and test changes before depending on them. Settings and available options may vary by device and release.

## Official references

- [GrapheneOS features](https://grapheneos.org/features)
- [Usage guide](https://grapheneos.org/usage)
- [Frequently asked questions](https://grapheneos.org/faq)
- [Auditor tutorial](https://attestation.app/tutorial)
- [Security policy](SECURITY.md)

## Independence

BLACKARCH OPS is an independent educational initiative, not affiliated with or endorsed by GrapheneOS or Google. Credit for GrapheneOS and its security features belongs to the upstream developers.


## BLACKARCH OPS portfolio

[Main profile](https://github.com/Sylviomanuel-netizen) · [BlackArch-Android](https://github.com/Sylviomanuel-netizen/BlackArch-Android) · [RestlessOS-Moto-G-2025](https://github.com/Sylviomanuel-netizen/RestlessOS-Moto-G-2025) · [BlackArch-OPS-Dotfiles](https://github.com/Sylviomanuel-netizen/BlackArch-OPS-Dotfiles) · [GrapheneOS-Installation-Guide](https://github.com/Sylviomanuel-netizen/GrapheneOS-Installation-Guide) · [Whonix-Installation-Guide](https://github.com/Sylviomanuel-netizen/Whonix-Installation-Guide) · [BlackArch-Installation-Guide](https://github.com/Sylviomanuel-netizen/BlackArch-Installation-Guide) · [BlackArch-LUKS-Encryption](https://github.com/Sylviomanuel-netizen/BlackArch-LUKS-Encryption)
