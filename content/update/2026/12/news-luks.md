---
date: 2026-12-24T23:59:00+07:00
feat:
  file: "luks.png"
  desc: "luks radova"
meta:
  file: "luks.png"
  desc: "luks radova"
draft: false
title: "Radova Linux automatically enables LUKS2 disk encryption during installation"
terms: "Security"
issue:
  - "luks2"
  - "disk encryption"
  - "installer"
  - "data security"
owner:
  - "dimas-yoga-irtanto"
  - "muhammad-ridho-nur-islam"
modified: 2026-12-24T23:59:00+07:00
published: 2026-12-24T23:59:00+07:00
description: "Radova Linux adds LUKS2 support integrated into the installer, enabling automatic disk encryption right from installation."
---

# Radova Linux automatically enables LUKS2 disk encryption during installation

*Radova Linux introduces disk encryption support using LUKS2 integrated directly into the installer, allowing data protection to be applied during operating system installation without manual configuration afterward.*

Radova Linux has added support for LUKS2 (Linux Unified Key Setup 2) storage encryption technology as part of its ongoing operating system security development. This integration allows users to apply disk encryption directly during the installation process, meaning data protection no longer requires separate LUKS2 configuration after the system is installed.

Achmad Baihaqi explained that integrating LUKS2 into the installer aims to simplify the encryption setup process for users. Previously, applying disk encryption could require extra configuration steps performed manually. With support now available inside the Radova Linux installer, the process takes place as part of installing the operating system.

“Users no longer need to configure LUKS2 manually after installation finishes. The encryption process is already integrated with the installer,” said Baihaqi.

LUKS2 is the second generation of Linux Unified Key Setup, a disk encryption management standard widely used on Linux systems. This technology works by encrypting data on a storage device so that the contents of the disk cannot be read directly without proper authentication.

When encryption is enabled, data stored on the protected partition or device remains encrypted. Users must enter the correct credentials to unlock access to that storage. This mechanism adds an extra layer of protection, especially if a device is lost, stolen, or if its storage media is removed and accessed through another computer.

Unlike protection that relies solely on a user account password, disk encryption operates at the storage level. This means protection does not depend only on the desktop login mechanism, but also covers data stored on the drive while the device remains locked.

Using LUKS2 also provides flexibility in managing encryption. The technology supports multiple authentication key slots as well as configurable encryption algorithms tailored to different needs. This makes it one of the most widely adopted storage encryption solutions across the Linux ecosystem.

By integrating it with the installer, Radova Linux aims to reduce the complexity of setting up this security feature. Users do not have to finish installing the system first and then learn and run a series of commands to enable encryption on their own.

This approach also makes storage security part of the initial system setup. As a result, users can consider data protection right from the moment they decide how the operating system will be installed on their device.

According to Baihaqi, ease of use and security are two core aspects prioritized in the development of Radova Linux. Integrating LUKS2 is one step toward delivering both together.

“We want Radova Linux to be not only easy to install, but also mindful of data security from the very start,” he said.

Even so, using disk encryption still requires users to carefully manage their passwords or recovery keys. Lost or forgotten credentials can make encrypted data permanently inaccessible. Therefore, users need to ensure their credentials are stored safely and backed up with a proper recovery method.

In addition, disk encryption primarily protects data while storage is locked. Encryption does not automatically shield a device from all security threats, such as malware or unauthorized access once the system has already been unlocked.

Integrating LUKS2 into the installer reflects Radova Linux's effort to make security a core part of the installation experience, rather than an optional feature configured only after the system is in use. Through a more practical encryption process, Radova seeks to offer convenience for users while strengthening protection for data stored on their devices.
