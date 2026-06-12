# acer-mic-led-conf
config for Acer aspire mic or micmute led

completely revertible method. revert step is mentioned at the end.

# Native Mic-Mute LED Configuration for Acer Aspire (ALC256) on arch Linux

This guide documents the native solution to configure the physical `F4` microphone-mute LED on the Realtek ALC256 codec. By aliasing your system to the Acer Swift SFG16 configuration.

---

## Part 1: Implementation Steps

### Step 1: Create the Modprobe Configuration File
To bypass legacy HDA limitations and configure the active Sound Open Firmware (SOF) driver, target both modules with the SSID alias of the patched Acer Swift (`1025:169a`).

Create and open the configuration file:
```bash
sudo nano /etc/modprobe.d/audio-mute-led.conf
```

use [this step](https://github.com/fakebhai/acer-mic-led-conf/edit/main/README.md#2-codec-and-kernel-model-parameters-checking) to confirm hardware for below (#part-3-step2)  
Paste the following configurations:
```text
# Configuration for legacy HDA driver (if active)
options snd-hda-intel model=1025:169a

# Configuration for modern Intel Sound Open Firmware driver (active)
options snd_sof_intel_hda_generic hda_model=1025:169a
```

### Step 2: Dry-Run and Verify Configuration Inclusion
Before writing the configuration to your boot partition, perform a dry-run with the verbose flag to ensure your new configuration file is successfully picked up:
```bash
mkinitcpio -v | grep -i "audio-mute-led"
```
*Expected output:* You should see a line indicating that `/etc/modprobe.d/audio-mute-led.conf` is being added to the build environment.

### Step 3: Rebuild the Initramfs Image
Because the audio modules load in the earliest stages of booting, you must pack your custom configuration file into the early-boot RAM disk (initramfs):
```bash
sudo mkinitcpio -P
```

### Step 4: Reboot Your System
Reboot your machine to force the bootloader to read the new initramfs archive and apply the `1025:169a` model parameter on startup:
```bash
reboot
```
---
Congrats. you're done, everything below is just config, confirmation/troubleshooting and tips.
---

## Part 2: Verification and Troubleshooting

Once the system boots up, verify the override using the following commands.

### 1. Check Driver Log Output
Verify if the audio driver successfully bypassed the default pin-matching algorithm and loaded your SSID override:
```bash
sudo dmesg | grep -i -E "picked fixup"
```
*Expected output:*
```text
... ALC256: picked fixup for alias SSID 1025:169a
```

### 2. Verify LED Node Registration
Verify that the kernel successfully registered a physical LED interface class device for your mic-mute light:
```bash
ls -l /sys/class/leds/
```
*Expected output:* You should see an active node named: **`hda::micmute`** (or similar).

### 3. Check the System Trigger
Verify that the new LED node is bound to the system's default microphone mute events:
```bash
cat /sys/class/leds/hda::micmute/trigger
```
*Expected output:* The word `[audio-micmute]` must be highlighted in brackets.

---

## Part 3: Useful System and Diagnostic Commands

Below are the diagnostic, testing, and recovery commands compiled throughout the setup process.

### 1. Testing and Controlling the LED Manually
Use these commands to bypass the automatic system trigger and force the physical LED to turn ON or OFF for testing.

```bash
# Disable the system trigger (temporarily)
echo none | sudo tee /sys/class/leds/hda::micmute/trigger

# Turn the physical LED ON
echo 1 | sudo tee /sys/class/leds/hda::micmute/brightness

# Turn the physical LED OFF
echo 0 | sudo tee /sys/class/leds/hda::micmute/brightness

# Restore the automatic audio trigger
echo audio-micmute | sudo tee /sys/class/leds/hda::micmute/trigger
```

### 2. Codec and Kernel Model Parameters checking
To find out exactly which driver modules are currently managing your hardware in memory:
```bash
# Check sound card codec?
cat /proc/asound/card*/codec* | grep Codec

# Locate all active "model" parameter files in /sys/
find /sys/module/ -name "*model" -o -name "*model*" 2>/dev/null

# Read the active values currently applied to those parameters
cat $(find /sys/module/ -name "*model" -o -name "*model*" 2>/dev/null)
```

### 3. Reverting the Entire Override
To completely remove the override and return the system to its original default state:
```bash
# 1. Delete the configuration file
sudo rm /etc/modprobe.d/audio-mute-led.conf

# 2. Rebuild the initramfs
sudo mkinitcpio -P

# 3. Reboot the computer
reboot
```

## to-do
- re-format markdown properly later
- add q&a
- issue template for questions
