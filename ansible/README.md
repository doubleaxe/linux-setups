# Ansible setup for the gateway server

These playbooks reproduce the manual steps in `../gateway/setup.md`.
Run everything from this `ansible/` directory.

## What is here

| File | Purpose |
|------|---------|
| `ansible.cfg` | Ansible settings (inventory + role paths) |
| `inventory.ini.example` | Template inventory - copy to `inventory.ini` and edit |
| `requirements.yml` | Extra collections needed (`ansible.posix`) |
| `gateway/bootstrap.yml` | First-time only: install your SSH key using the provider's root password |
| `gateway/site.yml` | Main playbook: packages, sshd hardening, etc. |
| `gateway/roles/gateway/` | The actual tasks, handlers, defaults, files/templates |

## 0. Prerequisites (on your control machine)

```sh
# Ansible itself
sudo apt install ansible
# or: pipx install ansible

# Needed only for the password-based bootstrap step
sudo apt install sshpass

# Collections used by the roles
ansible-galaxy collection install -r requirements.yml
```

Ansible connects over SSH, so your control machine must be able to reach the
server (port 22). Nothing runs locally on the server except what the tasks do.

## 1. Configure the inventory

```sh
cp inventory.ini.example inventory.ini
$EDITOR inventory.ini
```

Set the hostname/IP and, if your key is not the default, the key path:

```ini
[gateway]
1.2.3.4 ansible_user=root
# ansible_ssh_private_key_file=~/.ssh/id_ed25519
```

`inventory.ini` contains host details and is not meant to be committed.

## 2. Bootstrap the SSH key (once, with the provider's root password)

The provider gives a root **password** and there is no key yet, so the first
run connects with the password and only installs your public key. It does not
change password authentication.

Your public key is in `gateway/roles/gateway/defaults/main.yml`
(`gateway_ssh_authorized_keys`). Edit it there before running.

```sh
ansible-playbook -i inventory.ini gateway/bootstrap.yml -k \
  -e ansible_ssh_common_args='-o StrictHostKeyChecking=accept-new'
```

- `-k` prompts for the root password (not stored, not on the command line).
- `StrictHostKeyChecking=accept-new` trusts the server's host key on first
  contact. After this you can remove it.

**Before continuing:** open a SECOND terminal and prove key login works:

```sh
ssh root@1.2.3.4
```

Keep the first session (and the provider console) open until this succeeds.

## 3. Run the main playbook (key login)

```sh
ansible-playbook -i inventory.ini gateway/site.yml
```

This runs the `gateway` role: apt update/upgrade/autoremove, package install,
and SSH hardening (`PasswordAuthentication no`, key-only root login). The
hardening step validates the **effective** sshd config and aborts before
reloading if it would still allow passwords, so a bad config cannot lock you
out on reload.

## Useful commands

```sh
# Check syntax without touching the server
ansible-playbook -i inventory.ini gateway/site.yml --syntax-check

# Dry run: show what would change
ansible-playbook -i inventory.ini gateway/site.yml --check --diff

# Only one host / a subset
ansible-playbook -i inventory.ini gateway/site.yml -l 1.2.3.4

# Extra verbosity for debugging
ansible-playbook -i inventory.ini gateway/site.yml -vvv
```

## Notes and limitations

- **Secrets:** passwords, private keys and API tokens do not belong in plain
  YAML. Use `ansible-vault` for them. Public SSH keys are fine to commit.
- **Interactive commands** (`mcedit`, `htpasswd -c`, `rspamadm pw`, ...) cannot
  be automated as-is; they are replaced with templates/files or non-interactive
  flags.
- **Live container commands** (`dco exec ...`) are best run via
  `community.docker.docker_container_exec` or a small script, not raw `shell`
  everywhere.
- **Full distro release upgrade** (`do-release-upgrade`) is not done here;
  `apt upgrade` only updates packages within the current release.
- **Lockout safety:** the SSH hardening play only reloads sshd after the
  effective-config assert passes. Still keep provider console access available
  for the first hardened run.
