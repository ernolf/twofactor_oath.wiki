# 📦 Installation

> [!TIP]
> **TL;DR** Apps → search for **Two-factor OATH (advanced)** → install, or `occ app:enable twofactor_oath`.

## 🛒 From the App Store

The app is published in the [App Store](https://apps.nextcloud.com/apps/twofactor_oath). Install it through [Nextcloud's app management](https://docs.nextcloud.com/server/latest/admin_manual/apps_management.html#managing-apps) (**Apps** → search for **Two-factor OATH (advanced)** → install), or enable it with occ:

```bash
occ app:enable twofactor_oath
```

## 🔨 From source

The app is built with [ncmake](https://github.com/ernolf/ncmake). Release tarball, build from source, `make rsync` and `make cp` are described in the ncmake [installation guide](https://github.com/ernolf/ncmake/wiki/Installation).

## 🔄 Updating

Update from the Apps page in the admin UI, no manual steps needed. For source-based installations see the ncmake guide, section [Updating](https://github.com/ernolf/ncmake/wiki/Installation#-updating).

## ➡️ Next

[[User guide]]
