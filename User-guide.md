# 👤 User guide

> [!TIP]
> **TL;DR** **Settings → Security** → **OATH (TOTP/HOTP/OCRA)** → turn it on, scan the QR code, enter a code.

## 📲 Setting up a token

1. Open **Settings → Security**, find **OATH (TOTP/HOTP/OCRA)** and turn it on.
2. Optionally edit the **account label** shown next to the secret; it only changes the name your authenticator app displays.
3. Scan the QR code with your authenticator app, or copy the secret.
4. Enter a generated code to confirm and activate.

![Personal OATH setup with secret and QR code](images/personal-setup.png)

Which authenticator apps support which settings is listed under [[Compatibility]].

## ⚙️ Advanced settings

Need HOTP, OCRA, another hash algorithm, more digits or a different period? Open **Advanced settings** during setup. The **Strict RFC compliance** switch greys out what the relevant RFC does not cover.

![Advanced OATH settings: type, algorithm, digits, period and the Strict RFC switch](images/personal-advanced.png)

For challenge-response see [[OCRA]].

![OCRA setup showing the challenge and the resulting suite](images/personal-ocra.png)

## 🔐 Signing in

At login, pick the OATH token from the list of second factors and enter the current code.

![Second-factor provider chooser showing the OATH token](images/2fa-chooser.png)

A counter-based (HOTP) token that has drifted too far is re-synchronised with two consecutive codes, right at the login prompt or later in the personal settings.

## 🚪 Setting up at login (enforced two-factor)

When two-factor authentication is enforced, a user without a token sets one up during login: pick the provider, then enroll (TOTP by default, or any type under **Advanced settings**).

![Provider chooser shown during enforced login setup](images/login-setup-chooser.png)

![OATH enrollment during login with secret and QR code](images/login-setup.png)

![OATH login enrollment with Advanced settings open on OCRA](images/login-setup-ocra.png)

## 🔎 Reviewing your token

Use **Show configuration** at any time to review your settings, or reveal the secret and QR again, for example for a second device. Revealing asks for your password every time and hides the secret again after 60 seconds; [[Security model]] explains why.

## 🧑‍💼 Managed accounts

If your administrator manages your token, the OATH section shows a note instead of the setup controls. Ask your administrator for a new token if you lose yours.

![A managed user's personal security settings: the OATH section shows a note that the token is administrator-managed](images/personal-managed.png)

## ➡️ Next

[[Administration]]
