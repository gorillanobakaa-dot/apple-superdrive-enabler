# Apple USB SuperDrive Linux Enabler

<!-- WHO-THIS-IS-FOR: managed block, do not edit by hand -->

**Make the Apple USB SuperDrive work on a machine Apple did not sell you.**

Built for the people every other tool prices out: kids with no credit
card, 15-year-old laptops, data sold by the megabyte. Free forever, by
design, not as a trial.
Why, with the numbers: [PHILOSOPHY.md](https://github.com/gorillanobakaa-dot/Gorilla.Opencode/blob/main/PHILOSOPHY.md)

<!-- /WHO-THIS-IS-FOR -->

A guide and automation helper to enable the Apple USB SuperDrive (Model A1379) on non-Apple Linux machines.

---

## The Problem

When you plug an Apple USB SuperDrive into a non-Apple computer running Linux, it appears in the device list (`lsusb` and `lspci`) and is recognized by the kernel's SCSI CD-ROM driver (`sr`), but **it will not accept or suck in any discs**. 

This happens because the SuperDrive is designed to start in a suspended, low-power state. It waits for a proprietary "magic initialization command" from macOS/Apple hardware before waking up its slot-loading motor. On standard Linux distributions, this command is not sent by default.

---

## Device Compatibility & Versions

### Supported Devices
* **Official External Apple USB SuperDrive (Model A1379)**: This is the specific device that requires this workaround. It has USB Vendor ID `05ac` and Product ID `1500`. It was sold as a standalone retail accessory (e.g., part numbers `MD564LL/A` or `MC684ZM/A`) for MacBook Air, Mac mini, and other Macs without built-in optical drives.

### Devices That Do NOT Need This Fix:
* **Internal Apple SuperDrives in USB Enclosures**: If you salvaged an internal slot-loading SuperDrive (usually manufactured by Panasonic, Pioneer, or Sony) from an older MacBook/iMac and placed it in a generic third-party USB enclosure, it will initialize and accept discs plug-and-play without any command.
* **Standard USB Optical Drives**: External drives from other manufacturers (LG, ASUS, Pioneer, etc.) do not implement Apple's proprietary power-lock firmware and will work out of the box.

---

## The Solution

To wake the drive up, we send the raw magic command directly to the device using `sg_raw`.

### Waking the drive manually
```bash
sudo sg_raw /dev/sr1 EA 00 00 00 00 00 01
```
*(Note: Replace `/dev/sr1` with the path to your drive, which could be `/dev/sr0` depending on your system configuration.)*

---

## What is `sg_raw`? (Or "sg raw" / "sg rw")

If you see references to `sg_raw` or misread it as `sg rw`, here is a breakdown of what this tool actually is:

### 🧸 Layman's Terms (For Non-Technical People)
Imagine your Apple SuperDrive is a sleepy security guard who only opens the gate if you give him the secret Apple handshake. 

Normally, when you plug a USB device in, your computer tries to speak to it using a standard language (like shouting "Hello!"). But the SuperDrive ignores this and stays asleep. 

`sg_raw` is like a special megaphone that bypasses all the usual politeness. It lets you walk right up to the guard and whisper the exact secret handshake code (**`EA 00 00 00 00 00 01`**) directly into his ear. Once he hears it, he wakes up, starts the motor, and accepts your disc.

### 💻 GitHub-Style Developer Explanation
`sg_raw` is a command-line utility provided by the `sg3-utils` package in Linux. It allows user-space applications to send arbitrary SCSI Command Descriptor Blocks (CDBs) directly to SCSI generic (`sg`) devices or associated subsystem endpoints (like `sr` for CD-ROMs or `sd` for disks) via the SCSI pass-through interface. 

It is a low-level tool that bypasses the high-level filesystem and block layers, letting developers and system administrators interface directly with the device's firmware controllers using raw hex command payloads.

---

## Command Breakdown (Character-by-Character, Parameter-by-Parameter)

Let's dissect the command: `sudo sg_raw /dev/sr1 EA 00 00 00 00 00 01`

* **`sudo`** (Superuser Do)
  * **What it does:** Runs the command with root (administrator) privileges.
  * **Why it's needed:** Accessing raw hardware controllers and sending custom command blocks poses security risks, so Linux restricts these operations to root.
* **`sg_raw`** (SCSI Generic Raw Command Sender)
  * **What it does:** The name of the utility being executed.
  * **Why it's needed:** It is the tool that formats and transmits our raw SCSI payload to the drive.
* **`/dev/sr1`** (Device Path)
  * **What it does:** Specifies the target device file in the `/dev` (devices) directory.
  * **Why it's needed:** `sr1` represents the SCSI CD-ROM drive. This tells the tool exactly which USB/SATA port to send the instructions to.
* **`EA`** (SCSI Opcode)
  * **What it does:** The hexadecimal operation code (`0xEA`).
  * **Why it's needed:** This is Apple's proprietary vendor-specific SCSI opcode for the SuperDrive, instructing the drive's firmware to perform a power/state transition.
* **`00 00 00 00 00`** (SCSI Command Arguments/Padding)
  * **What it does:** Five bytes of zero padding (`0x00`).
  * **Why it's needed:** SCSI Command Descriptor Blocks (CDBs) have strict standard size structures (typically 6, 10, 12, or 16 bytes). These zeros pad the instruction out to satisfy the command length requirement.
* **`01`** (Control Parameter / State Indicator)
  * **What it does:** The final parameter byte (`0x01`).
  * **Why it's needed:** This tells the firmware to transition the drive to the active state (initiating the physical slot-loading mechanics).

---

## Automating the Solution (Udev Rule)

To prevent having to run the manual command every time you plug the drive in, you can create a rule that automatically triggers it:

1. Create a configuration file:
   ```bash
   sudo nano /etc/udev/rules.d/90-mac-superdrive.rules
   ```
2. Paste the following configuration:
   ```udev
   ACTION=="add", ATTRS{idProduct}=="1500", ATTRS{idVendor}=="05ac", DRIVERS=="usb", RUN+="/usr/bin/sg_raw %r/sr%n EA 00 00 00 00 00 01"
   ```

### How the automation rule works:
* **`ACTION=="add"`**: Triggers only when a device is plugged in.
* **`ATTRS{idProduct}=="1500"`**: Filters for the SuperDrive product ID (`1500`).
* **`ATTRS{idVendor}=="05ac"`**: Filters for the Apple vendor ID (`05ac`).
* **`DRIVERS=="usb"`**: Verifies the device is connected via USB.
* **`RUN+="/usr/bin/..."`**: Runs the command as root when all the above match.
* **`%r/sr%n`**: A dynamic placeholder that resolves to the correct path (e.g., `/dev/sr1` or `/dev/sr0`).
