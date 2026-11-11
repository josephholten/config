# Fingerprint as an alternative to the password

`system-auth` here is pambase's file with two lines added, so that at any
password prompt:

- typing the password works exactly as before,
- a **wrong** password fails as before ("Sorry, try again"),
- **Enter on an empty prompt** asks for a fingerprint instead.

Everything that authenticates through `system-auth` gets this: sudo, polkit
(`pkexec`, `run0`), xsecurelock (its default PAM service), ly and TTY login.
sshd also includes it, but `pam_fprintd` refuses remote sessions, so ssh is
unchanged. `su` calls `pam_unix` directly and is unaffected.

## How it works

`pam_unix` stores whatever was typed in `PAM_AUTHTOK` before checking it,
even when the check fails. `pam_exec expose_authtok` writes that token to the
child's stdin, so `cmp -s - /dev/null` exits 0 exactly when nothing was typed.
Only then is `pam_fprintd` reached; any other failure jumps straight to
`pam_faillock authfail`, as in the stock file. Lockout (`preauth`) and the
counter reset (`authsucc`) apply to both methods.

Not used: `pam-fprint-grosshack` (AUR). It prompts in a second thread and
`pthread_cancel`s it inside the calling program, which leaves sudo and
friends half-way through their password read (see its open issue #6).

## Deploy

PAM files must be root-owned copies, **not symlinks**: anything running as
joseph can write to this repo, and a symlinked PAM file would let it rewrite
sudo's rules.

1. Enroll at least two fingers, as joseph (no sudo needed), and check them:

   ```bash
   fprintd-enroll -f right-index-finger
   fprintd-enroll -f left-index-finger
   fprintd-verify
   ```

2. In a root shell that **stays open until step 4 passes**:

   ```bash
   cp -a /etc/pam.d/system-auth /root/system-auth.bak
   cp -a /etc/pam.d/system-local-login /root/system-local-login.bak
   install -o root -g root -m 644 ~joseph/config/laptop/pam.d/system-auth /etc/pam.d/system-auth
   ```

   `system-local-login` used to carry a commented-out fprintd attempt; restore
   it to stock so only one pambase file diverges:

   ```bash
   bsdtar -xOf /var/cache/pacman/pkg/pambase-*-any.pkg.tar.zst etc/pam.d/system-local-login \
     > /etc/pam.d/system-local-login
   ```

3. `pacman -Qii pambase | sed -n '/Backup Files/,/^$/p'` should now list only
   `system-auth` as modified.

4. Test from a **new** terminal, keeping the root shell open:

   ```bash
   sudo -k; sudo true      # password            -> works
   sudo -k; sudo true      # wrong password      -> "Sorry, try again", no finger prompt
   sudo -k; sudo true      # Enter, then finger  -> works
   pkexec true             # same three cases
   ```

   Then lock the screen (xsecurelock) and try password, wrong password and
   Enter+finger. ly shows no "place your finger" text (it drops PAM info
   messages); after Enter it just says "authenticating…", touch the sensor.

## Rollback

From the root shell:

```bash
cp -a /root/system-auth.bak /etc/pam.d/system-auth
```

or the pristine packaged version:

```bash
bsdtar -xOf /var/cache/pacman/pkg/pambase-*-any.pkg.tar.zst etc/pam.d/system-auth \
  > /etc/pam.d/system-auth
```

## Recovery and upkeep

- **Locked out by faillock** (3 failures within 15 min, 10 min lock):
  `faillock --reset` as joseph. The tally file in `/run/faillock/` is owned by
  the user so screen lockers can update it, hence no root needed.
- **pambase updates**: pacman never overwrites a modified `system-auth`; if
  the packaged file changes it writes `/etc/pam.d/system-auth.pacnew`. Merge
  the change into this repo copy and redeploy.
- Fingerprint at login does not unlock gnome-keyring (no password to hand
  it); the first app needing a secret (e.g. `gh`) asks for it instead. Type
  the password at ly to keep auto-unlock.
