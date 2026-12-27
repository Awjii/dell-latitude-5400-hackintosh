# Dell Latitude 5400 — OpenCore / macOS Sequoia

A public, sanitized reference configuration from my Dell Latitude 5400 Hackintosh, running macOS Sequoia 15.8.3 as of December 28, 2026. This is a configuration reference, not a bootable EFI release; please build your own EFI and keep a verified recovery option.

## Verified hardware and setup

| Component | Observed configuration |
| --- | --- |
| Laptop | Dell Latitude 5400 |
| CPU | Intel Core i5-8265U (Whiskey Lake) |
| GPU | Intel UHD Graphics 620 |
| RAM | 32 GB DDR4, 2400 MHz (reported by macOS; channel layout not verified) |
| macOS | Sequoia 15.8.3 (24H241) |
| SMBIOS | MacBookPro15,2 |
| Graphics | Metal supported; 1536 MB dynamic VRAM reported |

The original machine was running Sequoia with this EFI mounted read-only during the audit. This is not a claim of universal compatibility. Windows performance is better on this particular unit; no controlled GPU benchmark has yet been performed.

## Repository contents

- `EFI/OC/config.plist` — sanitized reference configuration (machine identity deliberately blanked).
- `manifest.json` — enabled kexts, versions, kernel ranges, drivers and required ACPI filenames.

No original SMBIOS serial, MLB, ROM, system UUID, personal login data, Bluetooth controller metadata, passwords, old config backups, boot logs, Windows/Fedora files, or proprietary / unverified-license binaries are included. No serial generation or external login is performed. Restore your own identity and source dependencies locally. Do not copy this partial folder directly onto a live ESP.

## Build your own EFI

1. Back up your **existing working EFI** and important files. Keep a bootable recovery USB.
2. Read the [Dortania OpenCore guide](https://dortania.github.io/OpenCore-Install-Guide/) and its [Whiskey Lake / Coffee Lake Plus laptop configuration](https://dortania.github.io/OpenCore-Install-Guide/config-laptop.plist/coffee-lake-plus.html).
3. Obtain the matching official [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg/releases), kext versions and drivers from their maintainers. The manifest records observed files; it does not certify every third-party binary or its provenance.
4. Generate the ACPI tables and USB map for your own unit using the guides. The compiled tables from this laptop are intentionally not distributed; configuration entries indicate what must be recreated. Ensure that each enabled file exists.
5. Generate your own SMBIOS values using the guidance for your hardware, adjust this configuration to the installed OpenCore version, then run matching `ocvalidate`. Use an external drive for initial boot and verify graphics, sleep, USB, network, audio and Windows fallback before changing your internal EFI.

## Graphics settings

`AAPL,ig-platform-id`: `00009b3e` — `device-id`: `9b3e0000`. Framebuffer patches are enabled. `igfxfw=2` is not explicitly set. These are observations, not guaranteed optimization values.

## Enabled kext inventory

| Kext | Observed version | Kernel range |
| --- | --- | --- |
| `Lilu.kext` | 1.7.3 | Any – Any |
| `AppleALC.kext` | 1.9.9 | Any – Any |
| `BTLEAdvFixup.kext` | 0.9.12 | 24.0.0 – 24.99.99 |
| `BlueToolFixup.kext` | 2.7.3 | 21.0.0 – Any |
| `BrightnessKeys.kext` | 1.0.4 | Any – Any |
| `ForbiddenItlwm.kext` | 0.7.0 | 24.0.0 – 24.99.99 |
| `IntelBluetoothFirmware.kext` | 2.5.4 | Any – Any |
| `IntelMausiEthernet.kext` | 3.0.3 | Any – Any |
| `RestrictEvents.kext` | 1.1.7 | Any – Any |
| `VirtualSMC.kext` | 1.3.9 | Any – Any |
| `SMCBatteryManager.kext` | 1.3.9 | Any – Any |
| `SMCDellSensors.kext` | 1.3.9 | Any – Any |
| `SMCLightSensor.kext` | 1.3.9 | Any – Any |
| `SMCProcessor.kext` | 1.3.9 | Any – Any |
| `SMCSuperIO.kext` | 1.3.9 | Any – Any |
| `Sinetek-rtsx.kext` | 9.0.0 | Any – Any |
| `USBToolBox.kext` | 1.2.0 | Any – Any |
| `UTBDefault.kext` | 1.0 | Any – Any |
| `VoodooI2C.kext/Contents/PlugIns/VoodooI2CServices.kext` | 1.0 | Any – Any |
| `VoodooI2C.kext/Contents/PlugIns/VoodooGPIO.kext` | 1.1 | Any – Any |
| `VoodooI2C.kext` | 2.9.1 | Any – Any |
| `VoodooI2C.kext/Contents/PlugIns/VoodooInput.kext` | 1.1.7 | Any – Any |
| `VoodooI2CHID.kext` | 1.0 | Any – Any |
| `VoodooPS2Controller.kext` | 2.3.8 | Any – Any |
| `VoodooPS2Controller.kext/Contents/PlugIns/VoodooPS2Keyboard.kext` | 2.3.8 | Any – Any |
| `VoodooPS2Controller.kext/Contents/PlugIns/VoodooPS2Mouse.kext` | 2.3.8 | Any – Any |
| `VoodooPS2Controller.kext/Contents/PlugIns/VoodooPS2Trackpad.kext` | 2.3.8 | Any – Any |
| `WhateverGreen.kext` | 1.7.2 | Any – Any |
| `XHCI-unsupported.kext` | 0.9.2 | Any – Any |

See upstream [Lilu](https://github.com/acidanthera/Lilu), [WhateverGreen](https://github.com/acidanthera/WhateverGreen), [AppleALC](https://github.com/acidanthera/AppleALC), [VirtualSMC](https://github.com/acidanthera/VirtualSMC), [OpenIntelWireless](https://github.com/OpenIntelWireless), [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) and [USBToolBox](https://github.com/USBToolBox/kext) guidance. Third-party components belong to their respective maintainers; download only from trusted, appropriate sources and follow their licenses. The configured Wi-Fi kext is recorded by name/version only; inspect its provenance yourself.

## Tahoe status

Not tested on this machine. Current MacBookPro15,2 SMBIOS is outside the official Tahoe supported Mac model list. Tahoe also changes audio and wireless requirements. See the [Dortania Tahoe notes](https://dortania.github.io/OpenCore-Install-Guide/extras/tahoe.html). Do not upgrade blindly.

## Disclaimer

This is an educational reference for this specific hardware. It is not endorsed by Apple or Dell and comes without guarantees. Read the official software licenses and use applicable terms. No claim of a fully functional or boot-tested release is made for this sanitized template.
