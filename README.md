💻 Hackintosh – Dell Latitude E6440

This repository contains a working EFI configuration for running macOS on a Dell Latitude E6440.

The system successfully boots macOS Monterey, macOS Sonoma, and macOS Sequoia.

🖥️ Laptop Specifications

Model: Dell Latitude E6440

CPU: Intel Core i5-4300M

GPU: Intel HD Graphics 4000 (iGPU)

RAM: 8 GB

Bootloader: OpenCore

🍎 macOS Compatibility

The following macOS versions boot successfully:

✅ macOS Monterey

✅ macOS Sonoma

✅ macOS Sequoia

SMBIOS

MacPro 7,1

Used for Sonoma and Sequoia

📁 Repository Contents

EFI folder configured for Dell Latitude E6440

OpenCore configuration

Required ACPI patches

Essential kexts and drivers

✅ What Works

macOS boots successfully

Intel HD 4000 graphics acceleration

Keyboard

Trackpad works (slightly wonky but usable)

USB ports

Wi-Fi (hardware dependent)

Audio

Sleep / wake

Battery works correctly

⚠️ Minor Quirks

Trackpad behavior is not perfect

Works, but gestures and smoothness are inconsistent

Can be improved with further tuning

🛠️ Installation Overview

⚠️ Always back up your existing EFI before making changes.

Create a macOS installer USB (Monterey / Sonoma / Sequoia)

Mount the USB’s EFI partition

Replace the existing EFI with the one from this repository

Boot using OpenCore

Install macOS

After installation, copy the same EFI to the internal drive’s EFI partition

⚙️ BIOS Settings (Recommended)

Secure Boot: Disabled

Fast Boot: Disabled

SATA Mode: AHCI

Boot Mode: UEFI

❗ Notes

This EFI is specifically for Dell Latitude E6440

Hardware variations may require adjustments

Hackintosh setups are never 100% identical across machines

Use at your own risk.
