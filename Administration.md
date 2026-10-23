# 🛠️ Administration

> [!TIP]
> **TL;DR** All settings live under **Administration → Security → OATH (TOTP/HOTP/OCRA)**: the default secret length, managed or excluded groups, and the [[Bulk provisioning]] table.

## 🚀 Quickstart

1. Open **Administration → Security → OATH (TOTP/HOTP/OCRA)**.
2. Optionally set the default secret length and define **managed groups** (members are admin-provisioned and cannot self-service).
3. Under **Bulk provisioning**, load the managed users, set their tokens (or paste a CSV), and provision the selected rows. See [[Bulk provisioning]].
4. Migrating from `twofactor_totp`? With both apps enabled, click **Import … accounts from twofactor_totp**, then disable `twofactor_totp`. See [[Migrating from twofactor_totp]].

## 📏 Default secret length

New random secrets are generated at the length chosen here. The length is the amount of key material in bytes, shown together with its bit strength and Base32 character count:

| Preset | Key material | Strength | Base32 characters |
| --- | --- | --- | --- |
| Minimal | 16 byte | 128 bit (the [RFC 4226 minimum](https://www.rfc-editor.org/info/rfc4226/#section-4)) | 26 |
| Recommended | 20 byte | 160 bit (the [RFC 4226 recommendation](https://www.rfc-editor.org/info/rfc4226/#section-4)) | 32 |
| High | 40 byte | 320 bit | 64 |
| Extreme | 60 byte | 480 bit | 96 |
| Paranoia | 80 byte | 640 bit | 128 |

Only these presets can be selected, so a generated secret always decodes to a whole number of bytes and imports into every authenticator. A Base32 string with an arbitrary character count can end on a partial byte that no authenticator can decode; this is a property of Base32 itself, not a quirk of any app. See [Base32 and secret length](Security-model#-base32-and-secret-length) for the details.

## 👥 Managed and excluded groups

Members of a **managed group** cannot set up or disable OATH themselves; an administrator provisions and locks their token. Managed groups and excluded groups are mutually exclusive: you set one of them, or neither. The UI enforces this by disabling one selector while the other has entries.

- Set a **managed group**: only its members are managed, everyone else self-services.
- Set an **excluded group**: everyone except its members is managed.
- Set **neither**: every user may self-service.

Administrators are never managed, whatever groups they are in. They always set up their own token in their personal settings, a hardware token through the **Custom secret** field under **Advanced settings**.

Managed users see a note pointing them to their administrator instead of the self-service controls.

![A managed user's personal security settings: the OATH section shows a note that the token is administrator-managed](images/personal-managed.png)

## 🚫 Backup codes for managed users

Available from version 0.5.0.

Nextcloud backup codes are a second factor of their own. A user who generated them can sign in with their password and a backup code, without the token. Where tokens are handed out for a period and returned afterwards, as in a company or a school, returning the token then does not end the access. The backup codes app ships with Nextcloud and can be neither disabled nor restricted to groups.

Switch on **Managed users may not use backup codes** below the group selectors to close that gap. Since this deletes codes, switching it on asks for confirmation first. While it is on:

- The backup codes managed users already have are deleted, at once for the current members and at the next password login for anyone who becomes managed later, for example through a directory group.
- The backup code section disappears from the personal settings of managed users, and generating new codes is refused.
- The reminder to generate backup codes is withdrawn and not sent again.

Administrators are never managed, so their own backup codes stay. Switching the setting off deletes nothing further and restores nothing: managed users can generate new codes, and the reminder comes back only for a user who registers a second factor again.

A managed user who loses the token then has no way to sign in alone; the administrator provisions a new one (see [[Bulk provisioning]]).

## 🧳 Guest accounts

The [guests app](https://apps.nextcloud.com/apps/guests) restricts guests to a whitelist of apps, and `twofactor_oath` is not on it by default: a guest opening the OTP setup gets "Could not start OTP setup". Add `twofactor_oath` to the allowed apps under **Settings → Guests**, and guests enroll like any other user. If the guests app is set to use a hash of the email as user ID, the account label defaults to the email address instead of the hash.

## ➡️ Next

[[Bulk provisioning]]
