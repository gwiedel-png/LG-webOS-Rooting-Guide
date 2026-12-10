# Persistent Root SSH on the LG 43QNED74BUA (QNED70)

> **Status: successful on one device; not independently reproduced.** This document records a recovery and persistence test. It is not a universal rooting procedure, and compatibility with other models or firmware versions is unknown.

## Device and environment

| Item | Verified information |
|---|---|
| Manufacturer | LG |
| Model | 43QNED74BUA |
| Model family | QNED70 |
| Platform | LG webOS |
| Root service | webOS Homebrew Channel (HBC) service |
| SSH server | HBC-bundled Dropbear |
| Authentication | Root authorized SSH key |
| Persistent SSH port | 22 |

The exact firmware/build number was not recorded in the verified session and should be added only after checking the TV's software information.

## Outcome

Root SSH access was restored after it stopped working following a reboot. The HBC service was then used to verify root execution, restore its startup script, and start Dropbear. After confirming the SSH configuration, the TV was rebooted. A new SSH connection on port 22 returned a root shell.

The successful post-reboot prompt was:

`root@LGwebOSTV:~#`

This verified persistent root SSH access on this device.

## Recovery and verification record

The following actions and checks were completed:

1. Connected to the TV through the existing HBC service.
2. Registered the HBC startup activity.
3. Called the HBC service's autostart handler.
4. Used the HBC service's root execution facility to confirm `uid=0(root)`.
5. Confirmed the HBC startup script existed at `/var/lib/webosbrew/startup.sh` and was executable.
6. Confirmed the root authorized-key file existed at `/home/root/.ssh/authorized_keys`.
7. Confirmed the SSH autostart preference existed at `/var/luna/preferences/webosbrew_sshd_enabled`.
8. Started Dropbear manually on port 2222 as a temporary recovery path.
9. Inspected the HBC startup script and confirmed that it launches its bundled Dropbear when the SSH preference exists.
10. Confirmed listeners on ports 22 and 2222 before reboot.
11. Rebooted the TV and successfully reconnected as root over SSH on port 22.

## Relevant HBC startup behavior

The installed HBC startup script checks for this preference:

```text
/var/luna/preferences/webosbrew_sshd_enabled
```

When the preference exists, the script creates the HBC SSH state directory and launches the bundled Dropbear executable. The script also runs executable scripts from:

```text
/var/lib/webosbrew/init.d/
```

The root SSH public key is stored on the TV at:

```text
/home/root/.ssh/authorized_keys
```

**Do not copy private keys into a repository.** Each user should generate and keep their own private key locally.

## Troubleshooting lessons

- A successful Luna service response does not, by itself, prove that a method ran as root or that SSH is listening.
- Check the service's root identity separately; the verified root execution result was `uid=0(root) gid=0(root)`.
- Check that the startup script and preference file exist.
- Check the Dropbear process and listening port rather than assuming that a startup request succeeded.
- Port 2222 was used as a manually started recovery listener in this session. The persistent HBC startup configuration launched SSH on port 22.
- Test persistence by rebooting and making a fresh SSH connection. A successful connection before reboot is not proof of persistence.

## Safety warning

**Never overwrite protected system partitions, including kernel, rootfs, or TVSERVICE.** A mistake involving protected partitions can permanently brick the television.

Do not remount or modify protected system partitions as part of this recovery procedure. Keep backups of any files you change, and understand each command before running it.

## Scope and limitations

This record documents a successful root-access recovery and post-reboot SSH persistence test on one LG 43QNED74BUA. It does **not** document the complete initial exploit or establish a repeatable, clean-install rooting process. Exact firmware compatibility and independent reproduction remain unverified.

No private keys, public-key contents, IP addresses, local network details, personal computer paths, Windows usernames, or personal account details are included.
