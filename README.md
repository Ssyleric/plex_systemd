### 📄 Plex Media Server (protection of the systemd service)

#### 🎯 Objective

Keep **the automatic updates** of the `plexmediaserver` package **while guaranteeing that the service remains functional** even if its `systemd` file is deleted or reset during an update.

---

#### ⚠️ Problem encountered

- After an `apt update && apt full-upgrade`, Plex does not start anymore.
- The file `/etc/systemd/system/plexmediaserver.service` had been deleted or was not valid anymore.
- Result: `systemctl status plexmediaserver` returned a configuration error (`bad-setting`).

---

#### ✅ Solution applied: systemd override

Systemd allows creating an `override.conf` file to **customize and make permanent the configuration of a service** without modifying the files of the package.

---

#### 🔧 Steps performed

1. **Creation of a persistent override:**

```bash
systemctl edit plexmediaserver
```

Then content added in `override.conf`:

```ini
[Service]
ExecStart=
ExecStart=/usr/lib/plexmediaserver/Plex Media Server
Environment="PLEX_MEDIA_SERVER_APPLICATION_SUPPORT_DIR=/var/lib/plexmediaserver/Library/Application Support"
User=plex
Group=plex
Restart=on-failure
TimeoutStopSec=20
```

> ✅ The empty `ExecStart=` directive cancels the one of the original file, then the real command is redefined just after.

---

2. **Reload of systemd:**

```bash
systemctl daemon-reexec
systemctl daemon-reload
systemctl restart plexmediaserver
```

---

#### ✅ Result

- Plex works normally ✅
- The `plexmediaserver` service is now **protected against any modification of the `apt` package** ✅
- The future updates of the `plexmediaserver` package **are kept** (no `apt-mark hold`) ✅

---

#### 📌 Override file created here:

```
/etc/systemd/system/plexmediaserver.service.d/override.conf
```
