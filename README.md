# Lenovo Y — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-3-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Lenovo Y** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Lenovo Y40p-80** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Y-Hackintosh-EFI/releases/download/latest/Lenovo-Y40p-80-EFI.7z) · [Details](https://ocboot.com/lenovo-y40p-80-efi/) |
| **Lenovo Y410P Y430P Y510P** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Y-Hackintosh-EFI/releases/download/latest/Lenovo-Y410P-Y430P-Y510P-EFI.7z) · [Details](https://ocboot.com/lenovo-y410p-y430p-y510p-efi/) |
| **Lenovo Y700-ISK** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Y-Hackintosh-EFI/releases/download/latest/Lenovo-Y700-ISK-EFI.7z) · [Details](https://ocboot.com/lenovo-y700-isk-efi/) |

## Model Notes & BIOS Settings

### Lenovo Y40p-80

Compatible with: Xiaoxin Chuse Edition I2000_V4000.

### Lenovo Y410P Y430P Y510P

The stock Wi-Fi card is likely unsupported; you can swap it for a Broadcom BCM94352HMB card. Recommended maximum macOS version is Big Sur 11.

### Lenovo Y700-ISK

Everything else is basically working except the dGPU.

Same as IdeaPad Y700-14ISK / 15ISK.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Lenovo-Y-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
