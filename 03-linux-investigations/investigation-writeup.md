## Linux Investigation Writeup: Suspicious SSH & File Activity

A simulated triage report documenting how an anomalous login burst and an overly permissive script in `/tmp` were investigated, contained, and remediated.

---

## 1. Incident Summary

- **Severity:** Medium
- **Affected Host:** `linux-lab-01` (internal lab server)
- **Trigger:** Repeated failed SSH authentication attempts followed by an unfamiliar shell script appearing in `/tmp`.

---

## 2. Timeline (UTC)

- **09:12** — Spike in failed SSH logins observed against `admin` and `ubuntu` accounts.
- **09:18** — One successful public-key/password check warranted review; active sessions checked with `who` and `last -n 10`.
- **09:24** — World-writable script `sync_check.sh` (`777`) spotted via `find /tmp -type f -mmin -60`.
- **09:35** — Process and socket checks (`ps aux`, `ss -tulnp`) confirmed no unauthorized outbound listener.
- **09:45** — Permissions tightened, temporary artifact quarantined/removed, and SSH hardening verified.

---

## 3. Evidence & Commands Reviewed

- **Authentication logs:** Checked failed vs. accepted entries using `journalctl -u ssh` / auth log searches.
- **File permissions:** Inspected ownership and mode bits with `ls -la /tmp` and `id`.
- **Persistence:** Reviewed `crontab -l` and `/etc/cron*` for unauthorized scheduled jobs.
- **Network state:** Verified listening services with `ss -tulnp` and routing via `ip r`.

---

## 4. Containment & Remediation

- Removed the untrusted script from `/tmp` after recording its hash and metadata.
- Enforced least-privilege permissions (`640`/`600` on sensitive configs; no `777` scripts).
- Restricted SSH access (key-based auth, disabled root login where applicable, rate-limiting/fail2ban).
- Re-checked `crontab -l` and `ss -tulnp` post-fix to confirm clean state.

---

## 5. Lessons Learned

- Temporary directories like `/tmp` are high-signal spots during quick triage.
- Pairing log review with socket and cron checks prevents missing quiet persistence.
