# 💻 Hackintosh – Dell Latitude E6440

This repository contains a working **EFI configuration** for running macOS on the Dell Latitude E6440. The system has been tested and successfully boots **macOS Monterey**, **macOS Sonoma**, and **macOS Sequoia**.

## 🖥️ Laptop Specifications

| Component | Specification |
| :--- | :--- |
| **Model** | Dell Latitude E6440 |
| **CPU** | Intel Core i5-4300M |
| **GPU** | Intel HD Graphics 4000 (iGPU) |
| **RAM** | 8 GB |
| **Bootloader** | OpenCore |

## 🍎 macOS Compatibility

The following macOS versions boot successfully with this configuration:

* ✅ **macOS Monterey**
* ✅ **macOS Sonoma**
* ✅ **macOS Sequoia**

> [!NOTE]
> **SMBIOS Settings:** This configuration uses **`MacPro 7,1`** to ensure support for macOS Sonoma and macOS Sequoia.

## 📁 Repository Contents

This repository includes the complete EFI folder structure required to boot the system:
* **OpenCore configuration** (`config.plist`)
* **ACPI Patches** (SSDTs)
* **Essential Kexts** and Drivers

## ✅ System Status

### What Works
* **Graphics:** Intel HD 4000 acceleration (Full CI/QE)
* **Input:** Keyboard
* **Connectivity:** USB Ports, Wi-Fi (Hardware dependent)
* **Power:** Battery status, Sleep/Wake functionality
* **Multimedia:** Audio

### ⚠️ Known Issues / Quirks
* **Trackpad:** Functional but behavior is imperfect.
    * *Detail:* Gestures and smoothness are inconsistent. While usable, it requires further tuning for a native feel.

## 🛠️ Installation Guide

> [!WARNING]
> **Backup Required:** Always back up your existing EFI partition before making any changes.

1.  **Create Installer:** Create a valid macOS installer USB (Monterey, Sonoma, or Sequoia).
2.  **Mount EFI:** Mount the EFI partition of your USB drive.
3.  **Copy EFI:** Replace the existing EFI folder on the USB with the one from this repository.
4.  **Boot:** Boot the laptop using the USB via OpenCore.
5.  **Install:** Proceed with the macOS installation.
6.  **Post-Install:** Once booted into macOS, mount the internal drive's EFI partition and copy this EFI folder over to make the drive bootable without the USB.

## ⚙️ BIOS Settings (Recommended)

Ensure your BIOS is configured with the following settings for stability:

* **Secure Boot:** `Disabled`
* **Fast Boot:** `Disabled`
* **SATA Mode:** `AHCI`
* **Boot Mode:** `UEFI`

## ❗ Important Notes

* **Hardware Variations:** This EFI is tuned specifically for the specifications listed above. Variations in hardware (e.g., different Wi-Fi cards or screen resolutions) may require configuration adjustments.
* **Disclaimer:** Hackintosh setups are never 100% identical across machines. **Use at your own risk.**