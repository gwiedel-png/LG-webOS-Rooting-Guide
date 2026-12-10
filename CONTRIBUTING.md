# Contributing test reports

Thanks for helping document LG webOS compatibility. Reports should distinguish what was actually tested from what is assumed.

## Before submitting

- Record the exact TV model from the TV's information screen.
- Record the full webOS version and build identifier if shown.
- Record the platform or chipset only if you have verified it.
- Record the Homebrew Channel version if known.
- Do not attempt an exploit or modify protected partitions just to produce a report.
- Back up files before making changes.

## Test report template

Copy this template into an issue or pull request:

```text
TV manufacturer:
Exact model:
Model family (if known):
Region/model suffix (optional):
webOS version:
Build identifier (if shown):
Platform/chipset (only if verified):
Homebrew Channel version (if installed):

Root execution confirmed? (yes / no / not tested):
How was root identity verified? (describe briefly; redact sensitive details):
HBC startup behavior tested? (yes / no / not tested):
SSH server and port (if applicable):
Fresh root SSH connection after reboot? (yes / no / not tested):
Number of reboot tests:
Recovery or backup performed? (yes / no; describe without secrets):

What worked:
What failed:
Relevant error text (redacted):
Anything else:
```

## Evidence and privacy

Useful evidence includes redacted command output showing the effective user ID, whether the SSH service is listening, and whether a fresh connection succeeds after reboot.

**Never include:**

- Private SSH keys, public-key contents, passwords, tokens, or authentication cookies.
- TV serial numbers, MAC addresses, public IP addresses, or local network addresses.
- Wi-Fi credentials or account identifiers.
- Personal names, Windows usernames, or personal filesystem paths.
- Unredacted logs that may contain any of the above.

Screenshots should be reviewed and redacted before posting.

## How to describe results

Use precise labels:

- **Root confirmed:** a command or trusted service response verified effective UID 0.
- **Persistent SSH confirmed:** a new SSH connection authenticated as root after a reboot.
- **Partial:** root was available, but persistence or SSH was not verified.
- **Not tested:** no result is available.
- **Failed:** the test was attempted and did not work; include the exact model and software version.

A successful result on one model or firmware must not be generalized to another. Similar model names do not guarantee identical hardware, boot chains, or firmware behavior.
