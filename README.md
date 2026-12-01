# Alienware Laptop — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-9-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Alienware Laptop** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Alienware 15 R4** | - | - | macOS | [Download 7z](https://github.com/ocboot/Alienware-Laptop-Hackintosh-EFI/releases/download/latest/Alienware-15-R4-EFI.7z) · [Details](https://ocboot.com/alienware-15-r4-efi/) |
| **Alienware 17** | - | - | macOS | [Download 7z](https://github.com/ocboot/Alienware-Laptop-Hackintosh-EFI/releases/download/latest/Alienware-17-EFI.7z) · [Details](https://ocboot.com/alienware-17-efi/) |
| **Alienware 17 R2** | - | - | macOS | [Download 7z](https://github.com/ocboot/Alienware-Laptop-Hackintosh-EFI/releases/download/latest/Alienware-17-R2-EFI.7z) · [Details](https://ocboot.com/alienware-17-r2-efi/) |
| **Alienware 17 R4 4K** | - | - | macOS | [Download 7z](https://github.com/ocboot/Alienware-Laptop-Hackintosh-EFI/releases/download/latest/Alienware-17-R4-4K-EFI.7z) · [Details](https://ocboot.com/alienware-17-r4-4k-efi/) |
| **Alienware 17 R5** | - | - | macOS | [Download 7z](https://github.com/ocboot/Alienware-Laptop-Hackintosh-EFI/releases/download/latest/Alienware-17-R5-EFI.7z) · [Details](https://ocboot.com/alienware-17-r5-efi/) |
| **Alienware m15 R2** | - | - | macOS | [Download 7z](https://github.com/ocboot/Alienware-Laptop-Hackintosh-EFI/releases/download/latest/Alienware-m15-R2-EFI.7z) · [Details](https://ocboot.com/alienware-m15-r2-efi/) |
| **Alienware m17** | - | - | macOS | [Download 7z](https://github.com/ocboot/Alienware-Laptop-Hackintosh-EFI/releases/download/latest/Alienware-m17-EFI.7z) · [Details](https://ocboot.com/alienware-m17-efi/) |
| **Alienware m17 R2** | - | - | macOS | [Download 7z](https://github.com/ocboot/Alienware-Laptop-Hackintosh-EFI/releases/download/latest/Alienware-m17-R2-EFI.7z) · [Details](https://ocboot.com/alienware-m17-r2-efi/) |
| **Alienware m17x R4** | - | - | macOS | [Download 7z](https://github.com/ocboot/Alienware-Laptop-Hackintosh-EFI/releases/download/latest/Alienware-m17x-R4-EFI.7z) · [Details](https://ocboot.com/alienware-m17x-r4-efi/) |

## Model Notes & BIOS Settings

### Alienware 17

Alienware 17 (4th Gen Haswell platform, i7-4700MQ + GTX 765M) Hackintosh — runs great on Big Sur 11.7.1 with plenty of performance to spare.

The highlight is the internal BCM94352Z wireless card: native/OOB with Wi-Fi, Bluetooth, AirDrop, and Handoff all working seamlessly, which is rare on older models. The GTX 765M dGPU is disabled; it runs on the HD4600 iGPU.

### Alienware 17 R2

Alienware 17 R2 (4th Gen Haswell platform, top-spec i7-4980HQ + Iris Pro 5200 iGPU) Hackintosh — very well supported on Big Sur 11.6.7: iGPU, audio, Ethernet/Wi-Fi, Bluetooth, touchscreen, trackpad, battery, external display, and card reader all work properly.

Also, the Creative CA0132 audio codec is relatively uncommon, making it a neat quirk of this machine.

In BIOS under Boot, Legacy Option ROMs must be set to Enabled.

Working components include iGPU, audio, Ethernet, Wi-Fi (likely replaced), Bluetooth, touchscreen, trackpad, battery, external display, and card reader — overall fairly complete.

Relatively uncommon audio codec model.

Overall a solid configuration with a powerful CPU.

### Alienware 17 R4 4K

Alienware 17 R4 (7th Gen Kaby Lake-H platform, i7-7700HQ + GTX 1070) Hackintosh. Before installing, make sure to set the primary display GPU to the iGPU: press `Ctrl + F7` in stock Windows 10 to switch to Power Saver mode, otherwise you will not be able to enter the installer.

This configuration works across the entire 17 R4 lineup, including 1080p display variants. The audio codec is Realtek ALC3266 (per Dell official specs), driven by AppleALC.

The wireless card on this unit was replaced with a DW1820A.

Disable CFG Lock:

setup_var_3 0x500 0x0

Set DVMT Total Gfx Mem to Max:

setup_var_3 0x7A9 0x3

### Alienware m15 R2

Alienware m15 R2 (9th Gen Coffee Lake-H platform, i9-9980HK) Hackintosh. This model has two display variants (1080p / 4K). Both require adjusting DVMT video memory (instructions are included in the EFI package), and it is mandatory for the 4K variant.

Two EFIs are provided: Monterey and Ventura editions, differing only in the Intel Wi-Fi kext version.

Notes: Intel wireless cards may have trouble connecting to 5GHz Wi-Fi (2.4GHz is recommended); the trackpad may not always work; the 4K variant is tricky to install and requires technical experience — not recommended for beginners.

1. Be sure to modify DVMT video memory if you have the 4K variant.

2. If this laptop has an Intel wireless card, 5GHz connections may be unstable; 2.4GHz is recommended.

3. The trackpad may not work.

4. The 4K variant is difficult to install and requires technical skills; beginners should not attempt it on their own.

### Alienware m17

Alienware m17 (8th Gen Coffee Lake-H platform, i7-8750H + RTX 2060) Hackintosh. Updated in 2023-03 after swapping in a DW1560 wireless card — Wi-Fi, Bluetooth, AirDrop, and Handoff all work properly.

For the factory 4K display Alienware m17 (8th Gen Coffee Lake-H), no DVMT modification is needed — it installs directly with 4K support, making it one of the more hassle-free 4K Hackintosh laptops.

Audio codec ALC289 works cleanly without static. HDMI is wired directly to the dGPU so external display via HDMI is unavailable; Type-C external display is untested.

Legacy notes: CPU power management worked well, but CFG Lock could not be disabled and Bluetooth could not pair with all devices.

### Alienware m17 R2

Alienware m17 R2 (9th Gen Coffee Lake-H platform) Hackintosh. Two releases have been published for this model: Monterey 12.2.1 (2022-03) and Monterey 12.6.1 (2022-11), both verified, and Ventura can also be attempted in theory.

Notes: If your stock SSD is a Samsung PM981a, delete `SSDT-DPM981.aml` in `EFI/OC/ACPI`, otherwise the drive may not be detected.

The dGPU (RTX 2060 / 2070 Max-Q) is unsupported in Hackintosh; use the UHD630 iGPU for output. Verify whether HDMI/DP ports are wired to the iGPU before using an external display.

Commands:

1. Set DVMT to 64MB:

setup_var_3 0xA27 0x2

2. Set DVMT Total Mem to Max:

setup_var_3 0xA28 0x3

3. Disable CFG Lock:

setup_var_3 0x704 0x0

### Alienware m17x R4

Older Alienware M17x R4 (3rd Gen Ivy Bridge platform) Hackintosh. The HD4000 iGPU is well supported on Catalina and earlier, handling everyday office work and browsing without issues. The owner upgraded the storage (1TB) and GPU (GTX 1060), neither of which affects the iGPU setup.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Alienware-Laptop-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
