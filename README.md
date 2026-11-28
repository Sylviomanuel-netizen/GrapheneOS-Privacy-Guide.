![BLACKARCH OPS | GrapheneOS Privacy Guide](file_00000000293c81fbab9c8b4f7cf5459b.png)

# BLACKARCH OPS | GrapheneOS Privacy Guide

![GrapheneOS](https://img.shields.io/badge/GrapheneOS-Privacy-black?style=for-the-badge)
![Android](https://img.shields.io/badge/Android-Mobile-darkred?style=for-the-badge&logo=android)
![Google Pixel](https://img.shields.io/badge/Google%20Pixel-Reference-black?style=for-the-badge&logo=google)
![Linux](https://img.shields.io/badge/Linux-AOSP%20kernel-darkred?style=for-the-badge&logo=linux)
![Privacy](https://img.shields.io/badge/Privacy-Least%20privilege-black?style=for-the-badge)
![Security](https://img.shields.io/badge/Security-Defense%20in%20depth-darkred?style=for-the-badge)
![Sandboxing](https://img.shields.io/badge/Sandboxing-App%20isolation-black?style=for-the-badge)
![Verified Boot](https://img.shields.io/badge/Verified%20Boot-Integrity-darkred?style=for-the-badge)
![Open Source](https://img.shields.io/badge/Open%20Source-GrapheneOS-black?style=for-the-badge)

**RESEARCH & INVESTIGATION | MOBILE SECURITY**

[Español](README.es.md) · [Official usage guide](https://grapheneos.org/usage) · [Installation guide](https://github.com/Sylviomanuel-netizen/GrapheneOS-Installation-Guide)

An independent educational guide to mobile privacy and security on supported Google Pixel devices. The Pixel 9 is the reference model; this documentation revision has not been newly device-tested.

## Security architecture

GrapheneOS builds on Android's application isolation and verified boot with additional exploit defenses and privacy controls. Security is layered: updates, device integrity, app permissions, account protection and user decisions all matter.

## Configuration roadmap

| Level | Recommended starting point |
| --- | --- |
| Essential | Updates, locked bootloader, strong screen lock, backups and permission review |
| Intermediate | Profile separation, scoped data access, optional sandboxed Google Play and network permission review |
| Advanced | USB restrictions, auto-reboot, attestation and threat-model-based hardening |

## Research and practical guides

| Module | Documentation |
| --- | --- |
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
