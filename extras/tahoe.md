# macOS 26: Tahoe

## Table of Contents

[[toc]]

## Prerequisites

### Analog Audio

AppleHDA.kext is no longer present in macOS 26, resulting in AppleALC not working. This means that analog sound through Realtek, Conexant, and similar sound chips will not work through built-in speakers and headphone jacks.

If you were previously using audio through a digital source (like HDMI, DP, or a USB adapter), then they will continue to work. No changes need to be made to your configuration.

Getting analog audio working again requires the injection of kexts which rely on lowered SIP restrictions.
It is possible to modify the root volume to reinject AppleHDA, but it has the same caveats that OCLP use on Hackintoshes has. You can also use [VoodooHDA](https://github.com/CloverHackyColor/VoodooHDA/releases), which may have reduced audio quality compared to AppleHDA.

#### Installing VoodooHDA

Set `csr-active-config` in your config.plist to `03000000`. Then, copy VoodooHDA.kext to `/Library/Extensions` and VoodooHDA.prefpane to `$HOME/Library/PreferencePanes` using `cp -R` in Terminal. Make sure that VoodooHDA is allowed to load in System Settings < Security.

### Supported SMBIOS

* MacBook Pro 16-inch (2019)
* Mac Pro (2019)
* MacBook Pro 13-inch, Four Thunderbolt 3 Ports (2020)
* iMac (2020)

[Click here](./smbios-support.md) for more details on supported SMBIOS models to pick the best one for your machine.

### Broadcom WiFi

Support for some legacy Broadcom Wi-Fi cards was removed from macOS beginning with Sonoma. Several community-developed approaches can restore Wi-Fi support on selected hardware, but compatibility depends on the card, macOS version, and configuration.

#### AppleBCMWLANCompanion

[AppleBCMWLANCompanion](https://github.com/0xFireWolf/AppleBCMWLANCompanion) can restore Wi-Fi support for selected Broadcom cards without root patching. The project describes the driver as beta software and does not recommend it for daily use.

Its README lists macOS Tahoe 26.0, 26.0.1, and 26.1 as tested. Users have reported instability or loading and connection failures on some later Tahoe versions, although successful use on Tahoe 26.2 has also been reported. Compatibility may depend on the device, macOS build, and configuration. Consult the project's [issue tracker](https://github.com/0xFireWolf/AppleBCMWLANCompanion/issues) and documentation for current compatibility information and supported device IDs.

This approach requires appropriate firmware for the supported device. See the project's [Getting Started guide](https://github.com/0xFireWolf/AppleBCMWLANCompanion/blob/main/Documentation/GettingStarted.md) for firmware and configuration requirements, including VT-d and the available I/O mapper option.

#### SimpleBCM

[SimpleBCM](https://github.com/laobamac/SimpleBCM) is another community-developed option for supported Broadcom cards. Its documented installation process does not require the user to supply a separate firmware file.

The two projects do not necessarily support the same devices. Check your card's PCI device ID against the project's documentation and follow its installation instructions. Back up your working EFI before making changes, and do not combine settings from different approaches without checking for conflicts.

A user reported working Wi-Fi and Bluetooth with a Broadcom BCM4360 (`14e4:43a0`) and SimpleBCM 1.2.1 on macOS Tahoe 26.7.3. An attempted AirDrop transfer failed, while Handoff, sleep and wake, and long-term stability were not verified. This is a single-configuration result, not a guarantee of compatibility or Continuity support.

### Intel Bluetooth

On macOS 26, use the `-ibtcompatbeta` boot argument to use Intel Bluetooth.

### OTA Updates

On macOS 14.4 and above, OTA updates are only possible by using [RestrictEvents](https://github.com/acidanthera/RestrictEvents/releases) along with the boot argument `revpatch=sbvmm`. Additionally, `SecureBootModel` must be set to `Disabled` in your config.plist. If you want to keep secure boot enabled, add [iBridged](https://github.com/Carnations-Botanica/iBridged) to your kexts.

### WhateverGreen

WhateverGreen has AMD connector patching issues on macOS 26. If you have a kernel panic related to WhateverGreen or AMD GPU kexts, this is likely your problem. As there is no workaround available yet, your only option is to remove WhateverGreen.kext entirely. If you require `agdpmod=pikera` to boot, manually apply this [patch](https://pikeralpha.wordpress.com/2015/11/23/patching-applegraphicsdevicepolicy-kext/) to your configuration. Note that kext patches like this need to go under `Kernel -> Patch` in your config.plist.
