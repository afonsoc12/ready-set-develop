---
name: sops
description: Edit, create, or fix SOPS-encrypted config files (config.sops.yml, config.work.sops.yml) in the ready-set-develop repo. Use when the user wants to add, change, or remove a value stored in an encrypted config file, decrypt one to work with it, or fix a SOPS MAC mismatch.
---

# Editing SOPS Config Files

| File | What is encrypted |
|------|-------------------|
| `config.sops.yml` | Only keys matching its `encrypted_regex`: `dotfiles_auth_home`, `dotfiles_repo`, `dotfiles_secrets_src`, `dotfiles_secrets`, `dotfiles_zsh_extra_aliases`. Everything else is plaintext. |
| `config.work.sops.yml` | All values (no `encrypted_regex`); empty keys stay as null. |

Both use the age key in `SOPS_AGE_KEY_FILE` and `mac_only_encrypted: true`. Never write the key's location in commits, PRs or docs; use `<path-to-key>`.

## Policy: every encrypt carries its own `--encrypted-regex`

`.sops.yaml` only supplies defaults (recipient, MAC mode). Which keys are encrypted is a property of each file, stored in its `sops:` footer. On every re-encrypt, read that regex from the footer and pass it explicitly. Never depend on a `.sops.yaml` rule or `--filename-override` to choose the keys: a file that doesn't match a rule can silently come out with its secrets in plaintext.

```bash
grep -o 'encrypted_regex: .*' config.sops.yml     # the regex to reuse; config.work.sops.yml prints nothing (all values encrypted)
```

Adding a new secret key means extending that file's regex, not editing `.sops.yaml`.

## Plaintext fields need no decryption

Keys outside the encrypted set in `config.sops.yml` are plain YAML. Read and edit them directly; `mac_only_encrypted` means plaintext edits don't invalidate the MAC. Only decrypt when the change touches an encrypted value.

## Direct edit (preferred)

Opens the file decrypted in `$EDITOR` and re-encrypts on save, keeping the file's own regex:

```bash
export SOPS_AGE_KEY_FILE=<path-to-key>
TERM=xterm sops config.sops.yml
```

## Scripted round-trip

Use only when the editor won't do. Decrypted text is piped, never written to disk. Pass the regex from the footer (omit `--encrypted-regex` only for `config.work.sops.yml`), the recipient from `.sops.yaml`, and `--mac-only-encrypted`:

```bash
F=config.sops.yml
RX="$(grep -o 'encrypted_regex: .*' "$F" | sed 's/encrypted_regex: //')"
REC="$(grep -o 'age1[0-9a-z]*' .sops.yaml | head -1)"
sops -d --input-type yaml --output-type yaml "$F" \
  | sed 's/OLD/NEW/' \
  | sops --encrypt --age "$REC" --encrypted-regex "$RX" --mac-only-encrypted \
         --input-type yaml --output-type yaml --filename-override "$F" /dev/stdin \
  > "$F.new" && mv "$F.new" "$F"
```

(Replace the `sed` with the real change. If you must write a decrypted copy, name it `.decrypted~$F` and `rm` it immediately; it is gitignored but not deleted for you.)

## MAC mismatch

A `MAC mismatch` means the encrypted values and the stored MAC disagree, usually from a hand edit to an `ENC[...]` value or the `sops:` footer. Don't patch the ciphertext. Confirm the file decrypts (`sops -d config.work.sops.yml >/dev/null`); if not, restore it (`git checkout -- <file>`) and redo the change with `sops <file>`.

## Verify before committing

Check that every value under an encrypted key is ciphertext, and that the decrypted content only changed where intended. This reads the encrypted file, handles nested and list keys, and prints key names only:

```bash
uv run python - config.sops.yml <<'PY'
import re, sys, yaml
f = sys.argv[1]
doc = yaml.safe_load(open(f))
m = re.search(r"encrypted_regex: (.*)", open(f).read())
rx = re.compile(m.group(1)) if m else None      # None = whole file is encrypted
def leaves_ok(v):
    if v is None: return True                    # null: nothing to encrypt
    if isinstance(v, dict):  return all(leaves_ok(x) for x in v.values())
    if isinstance(v, list):  return all(leaves_ok(x) for x in v)
    return isinstance(v, str) and v.startswith("ENC[")
bad = []
def walk(d, enc):
    for k, v in d.items():
        if k == "sops" and d is doc: continue
        e = enc or rx is None or bool(rx.search(str(k)))
        if e and not leaves_ok(v): bad.append(k)
        elif isinstance(v, dict) and not e: walk(v, False)
walk(doc, False)
print("FAIL, plaintext under:", sorted(set(bad))) if bad else print("OK: all values under encrypted keys are ciphertext")
sys.exit(1 if bad else 0)
PY
```

If it reports a failure, the file is broken. Re-encrypt with the explicit regex and verify again. Don't commit it until it passes, and let pre-commit (gitleaks, private-key check) run.
