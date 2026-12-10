# LG webOS Rooting and Post-Root Research Guide

> **Verified result:** Persistent root SSH was tested successfully across a reboot on one LG 43QNED74BUA (QNED70) running webOS 11.2.0. This is a device-specific post-root setup and recovery record—not a universal rooting guide. No compatibility with other models or firmware versions is claimed.

## Purpose

This repository records a reproducible post-root configuration, explains how persistence was verified, and provides a cautious way for owners of other LG TVs to report compatibility results.

The work documented here begins **after root execution is already available**. It does not provide or claim a complete initial rooting exploit. Initial root access remains dependent on the exact TV model, platform, firmware/build, and available vulnerability or entry method.

## Verified device and environment

| Item | Verified information |
|---|---|
| Manufacturer | LG |
| Model | 43QNED74BUA |
| Model family | QNED70 |
| Platform | `starfish` |
| webOS version | `11.2.0` |
| Root service | webOS Homebrew Channel (HBC) service |
| SSH server | HBC-bundled Dropbear |
| Authentication | Root authorized SSH key |
| Persistent SSH port | 22 |
| Persistence test | Fresh root SSH connection succeeded after reboot |

The exact build identifier and HBC package version were not captured in the verified session. They are intentionally left unspecified rather than guessed.

## Compatibility status

| Model / platform | webOS version | Post-root persistent SSH | Status |
|---|---:|---|---|
| LG 43QNED74BUA (QNED70), starfish | 11.2.0 | Verified on port 22 after reboot | **Tested successfully on one device** |
| Other LG models | Not recorded | Not tested | Unknown |
| Other firmware/builds | Not recorded | Not tested | Unknown |

A successful result on one TV does not establish compatibility with another TV, even if the model family or webOS version appears similar. Do not treat an untested entry as supported.

## What was demonstrated

- Root execution was confirmed through the installed HBC service.
- HBC startup configuration was inspected.
- The HBC startup script and SSH preference were confirmed.
- HBC-bundled Dropbear was configured to start through HBC startup behavior.
- A fresh SSH connection as root on port 22 succeeded after a TV reboot.

The successful post-reboot shell prompt was:

`root@LGwebOSTV:~#`

This demonstrates persistent root **SSH access on this device**. It does not prove that every firmware update, factory reset, or recovery operation will preserve root.

## HBC startup and SSH behavior

The installed HBC startup script checks for this preference:

```text
/var/luna/preferences/webosbrew_sshd_enabled
```

When the preference exists, the script launches the HBC-bundled Dropbear SSH server. The script also runs executable scripts from:

```text
/var/lib/webosbrew/init.d/
```

The root SSH public key is stored on the TV at:

```text
/home/root/.ssh/authorized_keys
```

The startup script used in this setup is located at:

```text
/var/lib/webosbrew/startup.sh
```

**Never publish private keys or authorized-key contents.** Each owner should generate and retain their own private key locally.

## Recovery and verification record

The following actions and checks were completed on the tested TV:

1. Connected to the TV through the existing HBC service.
2. Registered the HBC startup activity.
3. Called the HBC service's autostart handler.
4. Used the HBC service's root execution facility to confirm `uid=0(root)`.
5. Confirmed that `/var/lib/webosbrew/startup.sh` existed and was executable.
6. Confirmed that `/home/root/.ssh/authorized_keys` existed.
7. Confirmed that `/var/luna/preferences/webosbrew_sshd_enabled` existed.
8. Started Dropbear manually on port 2222 as a temporary recovery listener.
9. Inspected the HBC startup script and confirmed that it launches its bundled Dropbear when the SSH preference exists.
10. Confirmed listeners on ports 22 and 2222 before reboot.
11. Rebooted the TV and successfully reconnected as root over SSH on port 22.

## Troubleshooting lessons

- A successful Luna service response alone does not prove that a method ran as root or that SSH is listening.
- Verify root identity separately. The confirmed result was `uid=0(root) gid=0(root)`.
- Check that the startup script and preference file exist.
- Check the Dropbear process and listening port instead of assuming a startup request succeeded.
- Port 2222 was a manually started recovery listener in this session. The persistent HBC startup configuration launched SSH on port 22.
- Test persistence with a reboot and a **new** SSH connection. A connection that works before reboot does not prove persistence.

## Safety and recovery precautions

- **Do not overwrite protected system partitions**, including kernel, rootfs, or TVSERVICE.
- Do not remount or modify protected system partitions as part of this post-root procedure.
- Back up files before changing them and understand each command before running it.
- Keep a copy of recovery files and SSH credentials somewhere other than the TV.
- A firmware update or factory reset may remove root access or change compatibility. This repository does not establish update or reset safety.

## Reporting results from another TV

If you test another model, please submit a report using the template in [CONTRIBUTING.md](CONTRIBUTING.md). Clearly distinguish:

- **Root obtained:** whether root execution was confirmed.
- **Persistence tested:** whether a fresh root SSH connection worked after reboot.
- **Not tested:** anything not personally verified.

Please include exact model and software information when available. Do not publish IP addresses, serial numbers, MAC addresses, Wi-Fi details, SSH keys, account details, or personal computer paths.

## Scope and limitations

This repository documents one successful post-root recovery and persistent SSH test on one LG 43QNED74BUA running webOS 11.2.0. It does **not** document a complete initial exploit, establish a clean-install rooting process, or claim support for other LG TVs. Additional model and firmware reports are needed before broader compatibility can be stated.

No private keys, public-key contents, IP addresses, local network details, personal computer paths, Windows usernames, or personal account details are included.
