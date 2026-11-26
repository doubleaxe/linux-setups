+zfs for backups
+check and open private folder
+pop3 to imap using getmail/fetchmail
+try to install imapsync to debian
move mbsync to remote server (ruvds)
move private unloker to ruvds
+move from address book to carddav
+check caldav
use notes + webdav instead of google keep
+copy gmail sent
autosync keepass webdav (fswatch, inotify)



Yes — your goal is **security-sensitive and valid**:
> 🔒 **Automatically unmount sensitive encrypted data if someone logs in via the VM/console using the root password** (since you only log in via SSH key).

Your current approach (using `$SSH_CONNECTION` in a shell profile) **works partially**, but has **important gaps** that could leave your data exposed or unmount unexpectedly.

Let’s **improve it securely and reliably**.

---

## 🎯 Core Problem with Current Approach

- **`$SSH_CONNECTION` is only unset in non-SSH sessions** → includes:
  - VM/console login ✅ (what you want)
  - `sudo -i` from a local user ❌ (false positive)
  - `su - root` ❌
  - Rescue mode, recovery shells, etc. ❌

- **Profile scripts run too late** — the attacker already has a shell and may access data **before** the unmount happens.

- **Unmounting in `.profile` is reactive, not proactive**.

---

## ✅ Better Strategy: **Unmount on *any* non-SSH login attempt — but more precisely**

We need to detect **interactive console/VM logins specifically**, not just "non-SSH".

### 🔑 Key Insight:
On Linux, **console/VM logins** happen on **real TTYs** like `tty1`, `ttyS0`, `hvc0` (AWS), `xvc0` (Xen), etc.
SSH logins use **pseudo-TTYs** like `pts/0`, `pts/1`, etc.

> ✅ **Check `$TTY` or `tty` output** to distinguish real console from SSH.

---

## ✅ Improved Solution

### Step 1: Create a robust unmount script

```bash
#!/bin/sh
# /root/unmount-sensitive.sh

# Only run as root
[ "$(id -u)" -eq 0 ] || exit 0

# Exit if already unmounted or no sensitive data mounted
mountpoint -q /root/private && umount /root/private

# Optional: shred keyfile if used
# [ -f /root/.secret.key ] && shred -u /root/.secret.key

logger -t "security" "Unmounted private dir due to console login"
```

Make it executable:
```bash
chmod +x /root/unmount-sensitive.sh
```

---

### Step 2: Detect **real console logins** (not just "non-SSH")

Add this to `/etc/profile.d/console-unmount.sh`:

```bash
#!/bin/sh

# Skip if SSH (most reliable first check)
if [ -n "$SSH_CONNECTION" ]; then
    return 0
fi

# Skip if not root
[ "$(id -u)" -eq 0 ] || return 0

# Check if login is on a REAL console TTY (not pts/)
# Common console TTYs: tty[0-9], ttyS[0-9], hvc[0-9], xvc0, etc.
case "$(tty 2>/dev/null)" in
    /dev/tty[0-9]*|/dev/ttyS[0-9]*|/dev/hvc[0-9]*|/dev/xvc0)
        # This is a physical or VM console login
        if [ -x /root/unmount-sensitive.sh ]; then
            /root/unmount-sensitive.sh
        fi
        ;;
    *)
        # Could be sudo, su, or other — skip to avoid false positives
        return 0
        ;;
esac
```

> ✅ This **only triggers on real console devices**, not `sudo -i` or `su`.

---

### Step 3: Harden the system further

#### A. **Disable root console login entirely (best practice)**
Edit `/etc/securetty` and **comment out or remove all entries**:
```bash
# /etc/securetty
# tty1
# tty2
# ...
```
→ Prevents root login on console **entirely** (only allow `user` + `sudo`).

> 🔐 If you do this, your unmount script becomes a backup — but still useful for recovery modes.

#### B. **Use `pam_exec` to unmount at PAM session start (more immediate)**

Create `/etc/pam.d/common-session` addition:
```bash
# /etc/pam.d/common-session (add at end)
session optional pam_exec.so /root/unmount-if-console.sh
```

And `/root/unmount-if-console.sh`:
```bash
#!/bin/sh
if [ -z "$PAM_SSH" ] && [ -z "$SSH_CONNECTION" ]; then
    case "$PAM_TTY" in
        tty[0-9]*|ttyS[0-9]*|hvc[0-9]*|xvc0)
            umount /root/private 2>/dev/null
            logger -t pam "Unmounted private dir on console login"
            ;;
    esac
fi
```

> ✅ This runs **before the shell starts** — more secure.

---

### Step 4: Ensure data is **never mounted by default**

- **Do not auto-mount** the encrypted dir at boot.
- Only mount it **after SSH login**, via:
  - A script in your **SSH `ForceCommand`**
  - Or a **systemd user service** triggered by SSH
  - Or manually after login

Example: in `~/.bashrc` (for your SSH key user):
```bash
# Only mount if not already mounted and on SSH
if [ -n "$SSH_CONNECTION" ] && ! mountpoint -q /root/private; then
    /root/mount-private.sh
fi
```

> 🔒 Data is **mounted only during your legitimate SSH sessions**, and **unmounted immediately on console access**.

---

## ✅ Final Architecture

| Action | Result |
|-------|--------|
| You log in via **SSH key** | → Private dir **mounted** (by your script) |
| Attacker logs in via **VM console with root password** | → Private dir **unmounted immediately** |
| Someone runs `sudo -i` | → **No unmount** (safe) |
| System boots | → Private dir **remains unmounted** |

---

## 🛡️ Bonus: Use `fscrypt` or `encfs` with session keys?

For even better security:
- Use **`fscrypt`** (kernel-native) with a **login session key**
- Or use **`gocryptfs`** with a key stored in **SSH agent forwarding**

But your current approach is fine if you control mount/unmount carefully.

---

## ✅ Summary: What to Do Now

1. ✅ Use **TTY detection** (`/dev/tty1`, `hvc0`, etc.) — not just `$SSH_CONNECTION`
2. ✅ Put unmount logic in `/etc/profile.d/` **with TTY check**
3. ✅ **Never auto-mount** sensitive data — mount only on trusted SSH login
4. ✅ (Optional) Disable root console login via `/etc/securetty`
5. ✅ (Advanced) Use **PAM** for earlier unmount

This gives you **strong, targeted protection** against console-based intruders while keeping your workflow intact.

🔐 **Your encrypted data stays safe — unmounted by default, mounted only for you.**
