# Security policy

This policy covers every One Zero One repository that has no `SECURITY.md` of its own. Where a repository has one, that file applies.

## Supported versions
Only the latest release of each project gets security fixes.

## Reporting a vulnerability
Please report security problems privately, not in a public issue:

- **Preferred:** use GitHub's private vulnerability reporting: on the affected repository's **Security** tab, select **Report a vulnerability**.
- **Or by email:** security@onezeroone.dev.

Say which project and release you used, what you found and how to reproduce it. This is a one-person organization maintained in spare time: reports are read and answered as soon as possible, but there's no guaranteed response time, and fixes come with no warranty.

## The package signing key
Every package in the One Zero One package repositories (`https://repositories.onezeroone.dev`, RPM and Debian) is signed with this key. Check a downloaded key against this fingerprint, and against the copy on the One Zero One website, before you trust it.

| | |
|---|---|
| Owner | `ONEZEROONE` |
| Type | RSA 3072-bit, created 2025-08-02 |
| Fingerprint | `0567 3918 E2DD F6A4 0D5C  AA2F C723 1B32 8F47 E7CD` |
| Expires | 2028-08-01 |

Always compare the full fingerprint: a short key ID can be forged. A new key will replace this one before it expires, through an ordinary upgrade of `onezeroone-release` (Enterprise Linux) or `onezeroone-archive-keyring` (Debian), and this file will list it. Install steps: [Verify and Install the One Zero One Package Repositories](https://onezeroone.dev/verify-and-install-the-one-zero-one-package-repositories/).

If a key you downloaded shows a different fingerprint, don't trust it or install anything signed with it, and report it as above.
