# SigmaOS-pacman-keyring

SigmaOS keyring management for GPG keys.

## Description

SigmaOS component for managing SigmaOS GPG keys used for package signing. Provides CLI commands to add, remove, list, and filter keys by status.

## Features

- GPG key management with ID, fingerprint, name, email
- Key status tracking (Unknown, Revoked, Expired, Valid)
- Filter valid and revoked keys
- JSON persistence at `$XDG_STATE_HOME/sigmaos/pacman-keyring.json`

## Usage

```bash
# Add a key
sigmaos-pacman-keyring add 12345678 ABCD1234EFGH5678 "SigmaOS Developer" dev@sigmaos.org valid

# List all keys
sigmaos-pacman-keyring list

# List valid keys only
sigmaos-pacman-keyring list-valid

# List revoked keys
sigmaos-pacman-keyring list-revoked

# Remove a key
sigmaos-pacman-keyring remove 12345678
```

## What's next

- Harden edge cases, extend differential tests against the reference behavior, and wire the component into the ISO image / dependent suites.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS-pacman](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman) — Universal Pacman wrapper for SigmaOS. Delegates to the system's pacman while tracking installs in the SigmaOS solver DB. Supports install, remove, and search actions. Generates /etc/pacman.d/sigmaos.conf with core/extra mirrors if needed.
- [SigmaOS-repo-add](https://github.com/AaryanSinghChauhan09/SigmaOS-repo-add) — Add packages to a local pacman repository. Build repository database and manage local packages. Inspired by Arch Linux repo-add.
- [SigmaOS-reflector](https://github.com/AaryanSinghChauhan09/SigmaOS-reflector) — Mirror reflector service for SigmaOS with latency-based mirror ranking
