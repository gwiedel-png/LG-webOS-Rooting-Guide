# Recovery record — LG 43QNED74BUA (QNED70)

**Recorded:** 2026-12-11  
**Purpose:** Preserve the successful device-specific recovery steps and make a future re-root easier. This document does not claim that a factory reset can be survived or that the method works on other LG TVs.

## Device details

- Model: LG 43QNED74BUA
- Full model identifier: 43QNED74BUA.BUSFDKR
- Model family: QNED70
- Platform: `starfish`
- webOS: `11.2.0`
- Software version: `43.21.44`
- Homebrew Channel: version `0.8.0` displayed by webOS Dev Manager
- Root service: Homebrew Channel
- Root SSH server: HBC-bundled Dropbear, port `22`
- Recovery Telnet: port `23`
- Prisoner SSH: port `9922`

The firmware was not changed during the recovery. A factory reset had occurred beforehand.

## Back up before another reset

Keep these items somewhere other than the TV:

1. The complete local `lg-webos-root-main` project directory. Do not keep only the edited HTML page; preserve the manifests, scripts, package files and directory layout.
2. Your SSH private key and its passphrase in a secure backup. Never upload the private key to GitHub.
3. This recovery document and the repository README.
4. A note of the exact TV model, webOS version and software version.

The private key used in this setup was stored locally as `webos_rsa`. The Windows project directory used during this recovery was `C:\webos-root\lg-webos-root\lg-webos-root-main`. These are local examples, not paths that other users should assume.

## Factory reset limitation

A factory reset is not the same as rebooting. It removes downloaded apps and stored user data. This root configuration depends on Homebrew Channel and writable user-area configuration. Assume that a factory reset removes root access, HBC startup configuration, the SSH enable preference, and root's authorized key.

No tested or safe method is documented here for preserving root through a factory reset. Do not try to achieve this by modifying kernel, rootfs, TVSERVICE, or other protected system partitions.

After reset:
- Re-check the exact model and software version.
- Confirm the original rooting entry method is still compatible with that version.
- Repeat the initial-root recovery using the backed-up local project.
- Reinstall/restore Homebrew Channel.
- Reconfigure root SSH using your own key.
- Verify SSH after a normal reboot.

A changed firmware/build may prevent the same initial-root route from working.

## Initial root entry route used in this recovery

The successful route was the **Luna manifest-loader workflow** from the local `lg-webos-root-main` project. The SlopBro/jsserver method was not used for this recovery.

Payload files involved:

```text
payload/index.html
payload/manifests/install.manifest.json
payload/manifests/install.service
payload/scripts/probe.sh
payload/scripts/install-hbchannel.sh
payload/root/autoroot.sh
payload/root/hbchannel.ipk
```

Start the local HTTP server from the project directory.

**Windows PowerShell, server window:**

```powershell
python -m http.server 18080 --bind 0.0.0.0
```

**Windows PowerShell, launch window:**

```powershell
npx.cmd --yes --package @webos-tools/cli ares-launch -d LGTV -p "{'contentTarget':'http://<PC_IP>:18080/index.html'}" com.webos.app.tinybrowser
```

Replace `<PC_IP>` with the Windows PC's current LAN IP. The CLI device profile `LGTV` must already exist. Preserve the payload tree expected by `payload/index.html`.

These commands serve and launch the local page; the files in the project payload are required for the complete recovery workflow.

## Root access commands

Enable the Windows Telnet client from elevated PowerShell:

```powershell
dism /online /Enable-Feature /FeatureName:TelnetClient
```

Connect to the TV's root Telnet service:

```powershell
telnet <TV_IP> 23
```

At the TV shell, check identity:

```sh
id
```

Continue only when the result confirms `uid=0(root)`.

## Configure root SSH using your own key

On Windows PowerShell, print the public key corresponding to your private key:

```powershell
ssh-keygen -y -f C:\path\to\your_private_key
```

At the TV root shell, create the key directory:

```sh
mkdir -p /home/root/.ssh
chmod 700 /home/root/.ssh
```

Append your own public-key line (not the private key):

```sh
echo 'PASTE_YOUR_OWN_PUBLIC_KEY_LINE_HERE' >> /home/root/.ssh/authorized_keys
chmod 600 /home/root/.ssh/authorized_keys
```

Enable HBC's SSH startup option and start the bundled Dropbear server:

```sh
touch /var/luna/preferences/webosbrew_sshd_enabled
mkdir -p /var/lib/webosbrew/sshd
/media/developer/apps/usr/palm/services/org.webosbrew.hbchannel.service/bin/dropbear -R
```

The HBC startup script is:

```text
/media/developer/apps/usr/palm/services/org.webosbrew.hbchannel.service/startup.sh
```

Its SSH startup section checks `/var/luna/preferences/webosbrew_sshd_enabled`, creates `/var/lib/webosbrew/sshd`, and starts the service's bundled Dropbear binary.

## Windows SSH commands

Connect interactively as root:

```powershell
ssh -i C:\path\to\your_private_key root@<TV_IP>
```

Verify root in a one-shot command:

```powershell
ssh -i C:\path\to\your_private_key root@<TV_IP> id
```

Connect as the prisoner account on port 9922 if needed:

```powershell
ssh -o HostKeyAlgorithms=+ssh-rsa -o PubkeyAcceptedAlgorithms=+ssh-rsa -i C:\path\to\your_private_key -p 9922 prisoner@<TV_IP>
```

If the TV's SSH host key legitimately changes after a reset/reinstallation, remove the stale entry and carefully verify the new host before accepting it:

```powershell
ssh-keygen -R <TV_IP>
```

## Persistence check after a normal reboot

After reboot, create a new SSH connection:

```powershell
ssh -i C:\path\to\your_private_key root@<TV_IP> id
```

A successful result includes `uid=0(root)`. Do not disable Telnet until root SSH has been verified after reboot.

## Important safety notes

- Do not overwrite protected system partitions, including kernel, rootfs, or TVSERVICE.
- Do not upload private keys, public-key contents, passwords, tokens, cookies, serial numbers, MAC addresses, local network addresses, or personal account details.
- This record documents one tested device and software combination only.
