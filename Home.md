<!-- Project header -->
<p>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/ernolf/twofactor_oath@main/img/app.svg"><img src="https://cdn.jsdelivr.net/gh/ernolf/twofactor_oath@main/img/app-dark.svg" alt="Two-Factor OATH logo" width="128" height="128" align="left"></picture>
  <h3>Two-Factor OATH (TOTP / HOTP / OCRA)</h3>
  <p>Advanced OATH two-factor provider: TOTP, HOTP and OCRA</p>
  <p>
    <a href="https://api.reuse.software/info/github.com/ernolf/twofactor_oath"><img alt="REUSE status" src="https://api.reuse.software/badge/github.com/ernolf/twofactor_oath"></a>
    <a href="https://apps.nextcloud.com/apps/twofactor_oath"><img alt="Nextcloud App Store" src="https://img.shields.io/badge/Nextcloud-App_Store-0082c9?logo=nextcloud&logoColor=white"></a>
    <a href="https://github.com/ernolf/twofactor_oath/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/ernolf/twofactor_oath?sort=semver&color=0082c9"></a>
    <a href="https://explore.transifex.com/nextcloud/nextcloud/"><img alt="Localization on Transifex" src="https://img.shields.io/badge/l10n-Transifex-0082c9"></a>
    <a href="https://github.com/ernolf/ncmake"><img alt="built with ncmake" src="https://cdn.jsdelivr.net/gh/ernolf/ncmake@main/img/ncmake-badge.svg"></a>
  </p>
</p>
<hr>
<br clear="left">

`twofactor_oath` is a second-factor provider for the Nextcloud login. It is built for everything the bundled `twofactor_totp` cannot do: hardware OATH tokens, configurable algorithm and length, predetermined (custom) secrets, challenge-response, admin enrollment for whole groups, and mass provisioning. The simple cases stay simple, the advanced cases become possible.

> [!TIP]
> **TL;DR** Install **Two-factor OATH (advanced)** from the App Store, then turn on **OATH (TOTP/HOTP/OCRA)** under **Settings → Security** and scan the QR code.

## 🎯 Design goals

- **All of OATH:** TOTP, HOTP and OCRA in one provider, configurable per token.
- **Simple by default:** TOTP with SHA-1, 6 digits and 30 seconds works with virtually every authenticator; everything else waits under **Advanced settings**.
- **Interoperable:** a Strict RFC switch and whole-byte secrets, so a QR code imports into every authenticator and every OATH-compliant hardware token.
- **Secure:** secrets encrypted at rest, a fresh password for revealing a secret or disabling the provider, replay protection for all three algorithms.
- **Centrally manageable:** managed groups, bulk provisioning, CSV and a lossless import from `twofactor_totp`.

## 📖 What is OATH?

OATH (the [Initiative for Open Authentication](https://openauthentication.org)) is the family of open one-time-password standards. This app implements all three:

| Standard | RFC | Mechanism |
| --- | --- | --- |
| HOTP | [RFC 4226](https://www.rfc-editor.org/info/rfc4226/) | Counter-based one-time password |
| TOTP | [RFC 6238](https://www.rfc-editor.org/info/rfc6238/) | Time-based one-time password |
| OCRA | [RFC 6287](https://www.rfc-editor.org/info/rfc6287/) | Challenge-response |

The full specifications are listed at [openauthentication.org/specifications](https://www.openauthentication.org/specifications.html).

OATH is not the same as FIDO2/WebAuthn. OATH uses a shared secret and a code you read and type; FIDO2 uses public-key cryptography bound to the website. [[Compatibility]] explains the difference and when to use which.

## ✨ Features

- **All three OATH algorithms**: TOTP, HOTP and OCRA, selectable per token.
- **Configurable per token**: hash algorithm (SHA-1 / 224 / 256 / 384 / 512), number of digits (4 to 10), TOTP period or HOTP counter, OCRA suite and challenge length.
- **Custom or random secrets**: enter a predetermined Base32 secret (for hardware seeds) or let the app generate one. Length is chosen from clear strength presets (128 to 640 bit) and is always a whole number of bytes, so the QR code imports into every authenticator.
- **Encrypted at rest**: secrets are stored encrypted with the Nextcloud instance key, the same mechanism the bundled `twofactor_totp` uses.
- **Strict RFC mode**: an optional switch that greys out anything the relevant RFC does not cover, so an admin gets safe, interoperable defaults without losing the freedom to deviate.
- **Issuer icon in the QR code**: the instance favicon is embedded via the `otpauth://` `image=` parameter, shown by authenticators that support it (for example FreeOTP).
- **Readable, editable account label**: the account name carried in the QR code (what an authenticator app shows for the token) is prefilled and can be edited before scanning. When the user ID is opaque, such as a guests-app hash or an LDAP UUID, the email is used so the label stays readable instead of a hash. The label goes only into the QR code and is not stored on the server.
- **HOTP resynchronisation**: a drifted counter recovers with two consecutive codes ([RFC 4226 section 7.4](https://www.rfc-editor.org/info/rfc4226/#section-7.4)), both at the login prompt and in the personal settings, so users never get locked out.
- **Admin enrollment**: define managed groups whose members cannot self-service; provision, enable and lock their tokens for them.
- **Bulk provisioning**: an inline table with sorting and filtering, per-row editing, custom secrets, live validation, QR and secret reveal, and a replace guard.
- **CSV export and paste import**, plus a one-click **import from `twofactor_totp`** so existing users switch over without being locked out.
- **Software OCRA token** for testing: [`tools/ocra_device`](https://github.com/ernolf/twofactor_oath/blob/main/tools/ocra_device), verified against the [RFC 6287 test vectors](https://www.rfc-editor.org/info/rfc6287/#appendix-C).

## 🚀 Next steps

**Getting started**

- **[[Installation]]**: App Store, `occ`, building from source
- **[[User guide]]**: setting up a token in the personal settings or at login, reviewing it later

**Administration**

- **[[Administration]]**: default secret length, managed and excluded groups, guest accounts
- **[[Bulk provisioning]]**: the provisioning table, CSV export and paste import, pre-seeding hardware secrets
- **[[Migrating from twofactor_totp]]**: the lossless import and retiring `twofactor_totp`

**Tokens**

- **[[OCRA]]**: challenge-response, suites and the software test token
- **[[Compatibility]]**: OATH vs FIDO, authenticator apps and hardware tokens

**Security**

- **[[Security model]]**: encryption at rest, forced password confirmation, replay protection, threat model
- **[[Comparison with other providers]]**: `twofactor_totp` and the other Nextcloud second factors

**Development**

- **[[Design and specification]]**: architecture, the OCRA implementation, data model, state machine
- **[[Development]]**: build, quality gates, tests and deploying to a test instance

## 🤝 Getting help

Something broken, something unclear, or an idea? Open an [issue](https://github.com/ernolf/twofactor_oath/issues).
