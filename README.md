# Phantom Linux (Ubuntu 26.04) — Non-Cosmetic Changes

# Coded & Assembled by Void, Phantom, UnKnOwN, Neo, & Exodus Founders of VoidSec Inc. A Cyber Security & Anonymity based company. we built this distro off of Ubuntu to give users a safe and protected way to ethically hack & pentest in a safe environment. there are no trackers, logs, malware, bugs, anything that impeaches your privacy. we wanted this to be a sort of Kali 2.0 built directly on ubuntu for ubuntu lovers such as myself. i was psyched when i found out Greyhound Ubuntu was a thing. but it never worked for me and is currently discontinued. We as a team will keep this distro up, updated, and growing to be the best & safest pentesting distro out there. we hope you enjoy the distro as much as we do. if you have any problems or concerns or wish to pitch the team an idea. please join our discord. there will only be one of us in the discord. that would be me, i am Exodus. Founder & CEO of VoidSec Inc. & Exodus Enterprises. our website is currently down for maintanance with an unknown date and time of coming back up. hopefully soon. i will link the website and discord join link in this README.md 

# Website - https://www.voidsec.cat
# discord - https://discord.gg/sqtmVPrJj2
# Telegram - https://t.me/VoidSecEmpire
# Instagram - https://instagram.com/voidsec._.official

This document tracks functional, security, authentication, networking, packaging, and command-line operations for the Phantom Linux build (excluding wallpapers, Plymouth alignment, logos, and avatars).

## Kali-Style Upgrade & Profile Installer

Inspired by Kali Linux's full-system refresh workflow, Phantom Linux uses a single `apt update && apt upgrade -y` pass paired with the `phantom-install` script to bring packages current and lay down a chosen tier in one shot. Because `ESSENTIALS_PKGS` builds on `MINIMAL_PKGS` and `FULL_PKGS` builds on `ESSENTIALS_PKGS`, each tier is additive.

### Upgrade & Install Commands
- **Kali-style system refresh (standalone):** `sudo apt update && sudo apt upgrade -y`
- **Minimal tier:** `sudo phantom-install minimal`
- **Essentials tier:** `sudo phantom-install essentials`
- **Full tier:** `sudo phantom-install full`

### Package Breakdown by Profile
- **`minimal` (`MINIMAL_PKGS`)** — Base CLI utilities plus Tor Browser so even a lean install has anonymous browsing:
  `curl`, `wget`, `git`, `vim`, `htop`, `net-tools`, `unzip`, `torbrowser-launcher`
- **`essentials` (`ESSENTIALS_PKGS` = `minimal` +)** — Everyday desktop/dev tools, VPN client, firewall, packet capture, and core privacy/wipe utilities:
  `vlc`, `gimp`, `tmux`, `code`, `tor`, `ufw`, `tcpdump`, `secure-delete`, `openvpn3-client`
- **`full` (`FULL_PKGS` = `essentials` +)** — Development toolchains, Tor/DNS privacy layers, MAC/kernel/sandbox hardening, metadata stripping, encryption, and recon/exploitation/OSINT packages:
  `nmap`, `wireshark`, `python3`, `python3-pip`, `golang`, `build-essential`, `torsocks`, `dnscrypt-proxy`, `apparmor`, `apparmor-utils`, `usbguard`, `firejail`, `mat2`, `zram-tools`, `netcat-openbsd`, `masscan`, `gobuster`, `ffuf`, `whois`, `dnsutils`, `sqlmap`, `nikto`, `hydra`, `john`, `hashcat`, `libimage-exiftool-perl`, `keepassxc`, `cryptsetup`, `gnupg`, `kleopatra`, `age`

> Note: `phantom-install` invokes `apt install -y $PKGS` without quotes around `$PKGS` so word-splitting passes each package as an argument; keep `set -euo pipefail` intact and confirm `openvpn3-client` is available from your configured APT source before running `essentials` or `full` in an unattended build.

## Command Reference

### Tor Routing & Killswitch
- **Activate system-wide Tor:** `sudo phantom-tor on`
- **Deactivate system-wide Tor:** `sudo phantom-tor off`
- **Check Tor routing status:** `sudo phantom-tor status`
- **Verify Tor exit IP:** `curl -s https://check.torproject.org/api/ip`
- **Toggle Tor auto-start on boot (via `phantom-hardening.service`):**
  - Enable: `sudo touch /etc/phantom-tor-autostart`
  - Disable: `sudo rm -f /etc/phantom-tor-autostart`

### Services, Hardening & USBGuard
- **Reload sysctl rules:** `sudo sysctl --system`
- **Check core services:** `sudo systemctl is-active NetworkManager tor usbguard phantom-hardening.service`
- **Recompile dconf lock policy:** `sudo dconf update`
- **Inspect AppArmor status:** `sudo aa-status`
- **List/manage USBGuard devices:** `sudo usbguard list-devices`

### Root GUI Access (GDM3)
- **Set/update `root` password:** `sudo passwd root`
- **Check `root` password/lock state:** `sudo passwd -S root`
- **Restart GDM3 (from a TTY like `Ctrl+Alt+F3`):** `sudo systemctl restart gdm3`

### Pre-ISO Cleanup & `penguins-eggs` Staging
- **Dry-run cleanup:** `sudo phantom-prep-iso`
- **Apply cleanup (keeps `root` GUI for staging test):** `sudo phantom-prep-iso --apply`
- **Apply cleanup & revert `root` GUI login (before public release):** `sudo phantom-prep-iso --apply --lock-root-gui`
- **Confirm clean pre-capture state:** `sudo phantom-tor off && sudo phantom-tor status`

## 1. Authentication & GUI Access
- **`root` password & lock state:** Initialized via `passwd root` so `root` can authenticate outside `sudo`.
- **PAM (`gdm3`):** Commented out `auth required pam_succeed_if.so user != root quiet_success` in `/etc/pam.d/gdm-password` and `/etc/pam.d/gdm-autologin` (backups saved as `.bak`).
- **AccountsService:** Added `/var/lib/AccountsService/users/root` with `SystemAccount=false` so `root` appears in the GDM3 greeter.

## 2. Package Tiers & Telemetry Removal
- **Profile installer (`phantom-install`):** Layered `minimal`, `essentials`, and `full` tiers as documented above.
- **Removed/masked telemetry:** Purged and systemd-masked `apport`, `whoopsie`, `popularity-contest`, and `ubuntu-report`.

## 3. Networking & Transparent Tor Routing
- **MAC randomization:** Added `/etc/NetworkManager/conf.d/00-macrandomize.conf` with `wifi.scan-rand-mac-address=yes` and `random` cloned MACs for Wi-Fi and Ethernet.
- **Tor transparent proxy:** Configured `/etc/tor/torrc` with `VirtualAddrNetworkIPv4 10.192.0.0/10`, `AutomapHostsOnResolve 1`, `TransPort 127.0.0.1:9040`, and `DNSPort 127.0.0.1:5353`.
- **Toggle & killswitch:** `/usr/local/bin/phantom-tor` (`on`/`off`/`status`) uses `iptables` `nat` redirects and a `PHANTOM_TOR_KILL` `OUTPUT` reject chain (exempting `debian-tor`, loopback, and RFC1918 ranges).

## 4. Kernel, MAC & Session Hardening
- **Sysctl:** Added `/etc/sysctl.d/99-phantom-hardening.conf` disabling forwarding, redirects, and source routing; enabling `tcp_syncookies`, `log_martians`, `dmesg_restrict=1`, `kptr_restrict=2`, `yama.ptrace_scope=1`, `protected_hardlinks`, `protected_symlinks`, and `suid_dumpable=0`.
- **AppArmor:** Enforced active profiles via `aa-enforce` (verify after distro updates).
- **USBGuard:** Generated baseline `/etc/usbguard/rules.conf` and enabled `usbguard.service`.
- **System-wide `dconf` lock policy:** Added `/etc/dconf/profile/user` and `/etc/dconf/db/local.d/00-phantom-lock` (`idle-delay=uint32 300`, `lock-enabled=true`, `lock-delay=uint32 0`), compiled with `dconf update`.

## 5. Boot Hook & ISO Staging
- **Boot service:** Added and enabled `/etc/systemd/system/phantom-hardening.service` to run `phantom-tor on` only if `/etc/phantom-tor-autostart` exists.
- **Cleanup script:** Kept in the project tree and symlinked to `/usr/local/bin/phantom-prep-iso` (note: if you keep the symlink inside your live rootfs, `penguins-eggs` will capture the link too, which is fine as long as the target path exists on the installed system or you remove the link before capture).


## Added & Modified Files

### Scripts & CLI Tools
- `/usr/local/bin/phantom-tor` — Transparent Tor routing toggle (`on` / `off` / `status`) with `iptables` killswitch
- `~/projects/phantom-linux/scripts/phantom-prep-iso.sh` — Pre-ISO cleanup script (symlinked to `/usr/local/bin/phantom-prep-iso`)
- `/usr/local/bin/phantom-install` — Kali-style upgrade & tiered package installer (`minimal` / `essentials` / `full`)

### Networking & Tor
- `/etc/tor/torrc` — Appended `TransPort` (`127.0.0.1:9040`), `DNSPort` (`127.0.0.1:5353`), `VirtualAddrNetworkIPv4`, and `AutomapHostsOnResolve` (backup at `/root/torrc.bak`)
- `/etc/NetworkManager/conf.d/00-macrandomize.conf` — MAC address randomization for Wi-Fi scanning and connections
- `/etc/phantom-tor-autostart` — *(Optional flag file)* Presence enables `phantom-tor on` automatically at boot

### Kernel, Hardware & Session Hardening
- `/etc/sysctl.d/99-phantom-hardening.conf` — Hardened kernel and network `sysctl` profile
- `/etc/usbguard/rules.conf` — Baseline USBGuard device allowlist policy
- `/etc/dconf/profile/user` — Enables `system-db:local` for system-wide GNOME defaults
- `/etc/dconf/db/local.d/00-phantom-lock` — System-wide GNOME idle lockscreen policy (compiled to `/etc/dconf/db/local`)

### Authentication & Root GUI Access
- `/etc/pam.d/gdm-password` — Modified to allow `root` GUI login (backup at `/etc/pam.d/gdm-password.bak`)
- `/etc/pam.d/gdm-autologin` — Modified to allow `root` autologin (backup at `/etc/pam.d/gdm-autologin.bak`)
- `/var/lib/AccountsService/users/root` — Sets `SystemAccount=false` so `root` appears in the GDM3 greeter
- `/var/lib/AccountsService/icons/root` — Custom avatar for `root` (removed automatically by `--lock-root-gui`)

### Anti-Forensics & Live ISO Privacy
- `/etc/security/limits.d/99-phantom-nocore.conf` — Disables core dumps via `limits.conf` (`hard`/`soft core 0`)
- `/etc/systemd/coredump.conf.d/99-phantom-nocore.conf` — Disables `systemd-coredump` disk storage
- `/etc/systemd/journald.conf.d/99-phantom-volatile.conf` — Forces `journald` logs into RAM only (`Storage=volatile`, `64M` cap)
- `/etc/profile.d/99-phantom-nohistory.sh` — Disables persistent Bash and `less` history for all users
- `/etc/fstab` — Modified to comment out swap entries (prevents RAM-to-disk leaks)

### Systemd Services
- `/etc/systemd/system/phantom-hardening.service` — Boot-time service that conditionally starts `phantom-tor on`
- `/etc/systemd/system/phantom-wipe-mem.service` — Shutdown/reboot service that runs `sdmem -fllv` to scrub RAM

### Project Documentation
- `~/projects/phantom-linux/docs/README.md` — Build documentation, command reference, and file manifest




1. iptables NAT Table — Chain PHANTOM_TOR
Redirects outbound DNS and TCP traffic into the local tor daemon while exempting debian-tor, loopback, and private LAN ranges:

Hook: iptables -t nat -I OUTPUT 1 -j PHANTOM_TOR

Virtual .onion network redirect: -d 10.192.0.0/10 -p tcp -j REDIRECT --to-ports 9040

Exempt Tor daemon itself (prevents loop): -m owner --uid-owner "$TOR_UID" -j RETURN

Exempt loopback & RFC1918 LAN:

-d 127.0.0.0/8 -j RETURN

-d 10.0.0.0/8 -j RETURN

-d 172.16.0.0/12 -j RETURN

-d 192.168.0.0/16 -j RETURN

Redirect outbound DNS (UDP 53) to Tor DNSPort: -p udp --dport 53 -j REDIRECT --to-ports 5353

Redirect all other outbound TCP SYN packets to Tor TransPort: -p tcp --syn -j REDIRECT --to-ports 9040

2. iptables Filter Table — Chain PHANTOM_TOR_KILL
Acts as a killswitch so non-Tor traffic (including UDP/QUIC/WebRTC leaks) cannot bypass the proxy while phantom-tor is active:

Hook: iptables -I OUTPUT 1 -j PHANTOM_TOR_KILL

Allow established/related sessions: -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

Allow loopback: -o lo -j ACCEPT

Allow Tor daemon outbound: -m owner --uid-owner "$TOR_UID" -j ACCEPT

Allow RFC1918 LAN:

-d 10.0.0.0/8 -j ACCEPT

-d 172.16.0.0/12 -j ACCEPT

-d 192.168.0.0/16 -j ACCEPT

Block everything else (killswitch): -j REJECT

3. ufw Rules
None added yet. The package is installed, so if you want a default baseline firewall when phantom-tor is off, the standard setup is sudo ufw default deny incoming && sudo ufw default allow outgoing && sudo ufw enable.

# Verification Commands
# To inspect the live state of both at any time:

Bash
sudo iptables -t nat -L PHANTOM_TOR -n -v
sudo iptables -L PHANTOM_TOR_KILL -n -v
sudo ufw status verbose
