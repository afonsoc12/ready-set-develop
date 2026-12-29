# ready-set-develop

Dotfiles and macOS workstation provisioning, driven by Ansible. Config and secrets live in SOPS-encrypted YAML files (age).

## Repository Rules

- Never commit plaintext secrets, tokens, keys, or decrypted files.
- Never print decrypted values in output, docs, commit messages, or PR text. Grep for a key to confirm a change; don't echo its value.
- Never write where a private key or credential file lives (home-directory auth paths, key file locations) in commits, PRs, or docs. Use `<path-to-key>`.
- Remove any decrypted working copy (`.decrypted~*`) as soon as you are done with it. Prefer piping decrypted text over writing it to disk.
- Don't skip pre-commit hooks (`--no-verify`). Run `uv sync --dev` first if the hooks can't find `.venv`.
- Create worktrees with `git gtr new <branch>`, not by hand.
- For any SOPS work, use the `sops` skill in `.agents/skills/sops/SKILL.md`.

## Repo Layout

```
config.default.yml       # plain (unencrypted) defaults
config.sops.yml          # encrypted config; only the dotfiles_* keys are encrypted
config.work.sops.yml     # encrypted config; every value is encrypted
.sops.yaml               # SOPS creation defaults (recipient, MAC mode)
dotfiles/                # dotfile sources (keepassxc, vscode, zsh, ...)
roles/                   # Ansible roles: dotfiles, ide, java, macos, python, sops
vars/ssh_config.enc.yml  # Ansible Vault file (not SOPS)
main.yml                 # Ansible entry point
bootstrap.sh             # first-run bootstrap
```

## Secrets (SOPS)

- Encrypted files are `config*.sops.yml`. Decryption needs the age key: `export SOPS_AGE_KEY_FILE=<path-to-key>`.
- Ansible picks the config with `-e sops_file=config.sops.yml`.
- Edit encrypted files with `sops <file>`. Hand-editing `ENC[...]` values or the `sops:` footer breaks the MAC.
- Every re-encrypt passes the file's own `--encrypted-regex` explicitly. `.sops.yaml` is only the default; never rely on it for which keys get encrypted.

## Quick Commands

```bash
uv sync --dev                                     # install lint tooling
pre-commit run --all-files                        # yamllint, ansible-lint, gitleaks, private-key check
ansible-playbook main.yml --syntax-check
export SOPS_AGE_KEY_FILE=<path-to-key>
sops config.sops.yml                              # edit decrypted in $EDITOR, re-encrypts on save
ansible-playbook main.yml -e sops_file=config.sops.yml --ask-become-pass
```

Full SOPS procedure: `.agents/skills/sops/SKILL.md`
