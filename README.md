# LG webOS Rooting and Recovery Guide

This repository records a device-specific LG webOS root recovery and post-root SSH configuration. It is **not a universal rooting method** and does not claim compatibility with other TVs or firmware.

## Verified device

| Item | Value |
|---|---|
| Model | LG 43QNED74BUA |
| Model family | QNED70 |
| Full model identifier | 43QNED74BUA.BUSFDKR |
| Platform | `starfish` |
| webOS version | `11.2.0` |
| Software version | `43.21.44` |
| Homebrew Channel | Version `0.8.0` shown by webOS Dev Manager |
| Root SSH | HBC-bundled Dropbear on port `22` |
| Root Telnet | Port `23` during recovery |
| Prisoner SSH | Port `9922` |

This device was recovered after a factory reset without changing the firmware. The recovery used the project's **Luna manifest-loader route**. SlopBro/jsserver was not the method used for this recovery.

## Factory reset: important limitation

**Do not expect root to survive a factory reset.** A factory reset removes downloaded apps and other stored data. RootMyTV's project documentation also says a factory reset should remove root-related configuration. The persistent SSH setup documented here depends on Homebrew Channel and files/preferences stored in writable user areas.

For this TV, assume a factory reset will remove the HBC service and/or its startup configuration, including the SSH enable preference and root's authorized SSH key. There is no tested, safe procedure in this repository that makes the root setup survive a factory reset.

Before resetting, back up:
- The entire local rooting project folder, including every payload, manifest and script.
- Your SSH private key, stored securely and **never uploaded to GitHub**.
- This model/firmware record and the exact commands that worked.

After a reset, check the TV's exact model and software version again. If the same initial-root method is still compatible, repeat the documented Luna manifest-loader recovery, reinstall/restore HBC, and configure root SSH again. A firmware update or changed build may make the old entry method unusable.

## Initial root recovery route

The local project used in the tested recovery was `lg-webos-root-main`. The relevant payload files included:

- `payload/index.html`
- `payload/manifests/install.manifest.json`
- `payload/manifests/install.service`
- `payload/scripts/probe.sh`
- `payload/scripts/install-hbchannel.sh`
- `payload/root/autoroot.sh`
- `payload/root/hbchannel.ipk`

Run the local server from the project directory.

**Windows PowerShell — server window:**

```powershell
python -m http.server 18080 --bind 0.0.0.0
```

**Windows PowerShell — launch window:**

```powershell
npx.cmd --yes --package @webos-tools/cli ares-launch -d LGTV -p "{'contentTarget':'http://<PC_IP>:18080/index.html'}" com.webos.app.tinybrowser
```

Replace `<PC_IP>` with the current LAN IP of the Windows PC. The webOS CLI device profile `LGTV` must already be configured. Keep the project folder layout intact; the helper page requests files from its expected payload subfolders.

These commands start the local server and launch Tiny Browser; they are not a standalone exploit. The project payload and matching TV/firmware compatibility are required.

## Root SSH setup after root execution is available

The HBC startup script used on this TV is:

```text
/media/developer/apps/usr/palm/services/org.webosbrew.hbchannel.service/startup.sh
```

Its SSH section checks for:

```text
/var/luna/preferences/webosbrew_sshd_enabled
```

When that preference exists, the HBC startup script creates `/var/lib/webosbrew/sshd` and starts its bundled Dropbear binary.

### 1. Enable Windows Telnet Client

Run in elevated Windows PowerShell:

```powershell
dism /online /Enable-Feature /FeatureName:TelnetClient
```

### 2. Connect to root Telnet

Windows PowerShell:

```powershell
telnet <TV_IP> 23
```

At the TV shell, verify root before making changes:

```sh
id
```

Continue only if the output confirms `uid=0(root)`.

### 3. Add your own SSH public key

On Windows, derive the public key from your own private key:

```powershell
ssh-keygen -y -f C:\path\to\your_private_key
```

At the TV root shell:

```sh
mkdir -p /home/root/.ssh
chmod 700 /home/root/.ssh
echo 'PASTE_YOUR_OWN_PUBLIC_KEY_LINE_HERE' >> /home/root/.ssh/authorized_keys
chmod 600 /home/root/.ssh/authorized_keys
```

Do not share or commit your private key. Do not commit the public-key line either; each owner should configure their own key locally.

### 4. Enable HBC Dropbear at startup

TV root shell:

```sh
touch /var/luna/preferences/webosbrew_sshd_enabled
mkdir -p /var/lib/webosbrew/sshd
/media/developer/apps/usr/palm/services/org.webosbrew.hbchannel.service/bin/dropbear -R
```

The final command starts Dropbear immediately. HBC startup uses the enable preference on subsequent startup.

### 5. Connect and verify root SSH

Windows PowerShell:

```powershell
ssh -i C:\path\to\your_private_key root@<TV_IP> id
```

The command should report `uid=0(root)`. To obtain an interactive root shell, omit `id`:

```powershell
ssh -i C:\path\to\your_private_key root@<TV_IP>
```

Verify again after a normal reboot using a new SSH connection. Do not disable Telnet until SSH access has been confirmed after reboot.

## Safety and compatibility

- The successful result documented here is for one LG 43QNED74BUA running webOS 11.2.0 / software 43.21.44.
- A result on this TV does not prove compatibility with another model, region suffix, platform, or firmware build.
- Do not overwrite or modify protected system partitions such as kernel, rootfs, or TVSERVICE. The RootMyTV warning explains the brick risk.
- Keep backups outside the TV. A factory reset and a normal reboot are different operations.
- Never publish private SSH keys, passwords, tokens, serial numbers, MAC addresses, local IP addresses, or personal filesystem paths.

See [DEVICE-RECOVERY-43QNED74BUA.md](DEVICE-RECOVERY-43QNED74BUA.md) for the concise tested-device record and recovery checklist. See [CONTRIBUTING.md](CONTRIBUTING.md) for reporting other model/firmware test results.
