## Linux Permissions & Investigation Commands

A practical reference of Linux commands for checking file ownership, inspecting active sessions and sockets, reviewing logs, and verifying basic system health during an investigation.

---

## 1. File Permissions & Ownership

| Command | Purpose | Example |
| :--- | :--- | :--- |
| `ls -la` | List files with hidden entries, permissions, owners, and timestamps | `ls -la /var/www/html` |
| `chmod` | Change read (`4`), write (`2`), and execute (`1`) permissions | `chmod 640 config.env` |
| `chown` | Change file owner and/or group | `chown root:adm /var/log/auth.log` |
| `find` | Locate recently modified or world-writable files | `find /tmp -type f -mmin -60` |

- **Least privilege tip:** Keep sensitive config files at `600` or `640` and avoid `777` unless strictly tested and temporary.

---

## 2. Users, Sessions & Processes

- `whoami` / `id` — Confirm the active user, UID/GID, and supplementary groups.
- `who` / `last -n 10` — Check currently logged-in users and recent login history.
- `ps aux --sort=-%mem | head -n 15` — Spot unusual background processes or high resource usage.
- `sudo -l` — Review what elevated commands the current user is allowed to run.

---

## 3. Network & Socket Inspection

- `ip a` — View interfaces, IP addresses, and link state.
- `ip r` — Check the routing table and default gateway.
- `ss -tulnp` — List listening TCP/UDP ports and the processes bound to them.

---

## 4. Log & Persistence Checks

- `journalctl -u ssh -n 50 --no-pager` — Inspect recent SSH service logs.
- `grep -i "failed" /var/log/auth.log` — Search authentication logs for failed sign-in attempts *(path varies by distro)*.
- `crontab -l` and `ls -la /etc/cron*` — Check scheduled tasks for unexpected persistence entries.
