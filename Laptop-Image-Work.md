# Ubuntu 26.04.1 LTS Pentest Laptop Hardening, Patching & Cloning Checklist

---

## Phase 1: Base OS Installation & Physical Security

Build the initial Golden Image on whichever laptop has the **smaller internal drive** (or partition the source disk smaller than your smallest target drive) so the raw image can be restored to either laptop type without size errors.

- [ ] **Boot Ubuntu 26.04.1 LTS Installer** from your Flash Drive.
- [ ] **Configure Full Disk Encryption (Portable Mode):**
  - [ ] Select **Erase disk and use LVM with the new Ubuntu installation**.
  - [ ] Check **Encrypt the new Ubuntu installation for security** (standard passphrase-based **LUKS2 + LVM**).
  - [ ] **Do NOT select TPM-backed Full Disk Encryption** if you plan to clone this image between different laptops (TPM-bound keys will not boot on a different motherboard).
- [ ] **Configure Accounts:**
  - [ ] Create your daily **Operator** account.
      *useradd -m -g users Operator
  - [ ] Create your **Breakglass** administrator account and store its passphrase offline in a physical safe/vault.
  - [ ] Verify `NOPASSWD` is **not** set in `/etc/sudoers` or `/etc/sudoers.d/`.
  - [ ] Ensure `openssh-server` is **not** installed (`sudo apt purge -y openssh-server`).
- [ ] **Harden Against Cold-Boot & DMA Attacks (In-Transit Protection):**
  - [ ] Enable IOMMU in `/etc/default/grub` by adding `intel_iommu=on` (Intel) or `amd_iommu=on` (AMD) to `GRUB_CMDLINE_LINUX_DEFAULT`, then update GRUB:
    ```bash
    sudo update-grub
    ```
  - [ ] Disable Suspend-to-RAM (S3 sleep) so LUKS encryption keys are never left in memory when moving between sites:
    ```bash
    sudo systemctl mask sleep.target suspend.target
    ```

---

## Phase 2: Host Firewall (UFW) & Service Hardening

### 1. Host Firewall (UFW) Default-Deny Setup
- [ ] **Verify IPv6 firewalling** is enabled in `/etc/default/ufw` (`IPV6=yes`).
- [ ] **Apply default-deny inbound policy:**
  ```bash
  sudo ufw default deny incoming
  sudo ufw default allow outgoing
  sudo ufw logging on
  sudo ufw enable
  sudo systemctl enable ufw
  ```
- [ ] **Verify UFW status:**
  ```bash
  sudo ufw status verbose
  ```
- [ ] *(Optional - During Engagement Only)* **Scope temporary reverse-shell listeners to VPN/assessment interfaces** and delete immediately after use:
  ```bash
  # Allow inbound on tun0 only
  sudo ufw allow in on tun0 to any port 4444 proto tcp

  # Delete rule immediately when finished
  sudo ufw delete allow in on tun0 to any port 4444 proto tcp
  ```
- [ ] *(Optional - If Docker is installed)* **Prevent Docker from bypassing UFW** by binding container ports exclusively to `127.0.0.1:PORT:PORT` or setting `"iptables": false` in `/etc/docker/daemon.json`.

### 2. Pin Ollama Strictly to Localhost
- [ ] **Create a systemd drop-in override** for Ollama so updates or environment changes cannot expose port `11434`:
  ```bash
  sudo mkdir -p /etc/systemd/system/ollama.service.d
  sudo tee /etc/systemd/system/ollama.service.d/override.conf <<'EOF'
  [Service]
  Environment="OLLAMA_HOST=127.0.0.1:11434"
  EOF

  sudo systemctl daemon-reload
  sudo systemctl restart ollama
  ```
- [ ] **Verify Ollama socket binding:**
  ```bash
  ss -tulpn | grep 11434
  # Expected: 127.0.0.1:11434 (and NOT 0.0.0.0:11434 or [::]:11434)
  ```

---

## Phase 3: Operator-Controlled Patch Management & Baseline Script

This script disables all automatic background update checks (`unattended-upgrades`, `apt-daily` timers, `fwupd-refresh` timer, and `snap` auto-refresh) and performs a full on-demand update and security baseline verification whenever you run it on your staging network.

- [ ] **Create `/usr/local/sbin/patch-host.sh` with `700` permissions:**
  ```bash
  sudo install -m 700 /dev/stdin /usr/local/sbin/patch-host.sh <<'EOF'
  #!/usr/bin/env bash
  set -euo pipefail

  LOG_FILE="/var/log/patch-host.log"
  exec > >(tee -a "$LOG_FILE") 2>&1

  echo "============================================================"
  echo "Patch Management & Baseline Run Started: $(date -Is)"
  echo "============================================================"

  if [[ $EUID -ne 0 ]]; then
    echo "[ERROR] Run as root: sudo /usr/local/sbin/patch-host.sh"
    exit 1
  fi

  # 1. Enforce Manual-Only Update Policy (Idempotent for bare OS)
  echo "[*] Enforcing manual-only update policy (disabling background timers)..."

  if systemctl list-unit-files | grep -q "^unattended-upgrades.service"; then
    systemctl disable --now unattended-upgrades >/dev/null 2>&1 || true
  fi

  cat <<'APTCONF' > /etc/apt/apt.conf.d/20auto-upgrades
  APT::Periodic::Update-Package-Lists "0";
  APT::Periodic::Unattended-Upgrade "0";
  APT::Periodic::Download-Upgradeable-Packages "0";
  APT::Periodic::AutocleanInterval "0";
  APTCONF

  for timer in apt-daily.timer apt-daily-upgrade.timer fwupd-refresh.timer; do
    if systemctl list-unit-files | grep -q "^${timer}"; then
      systemctl mask --now "$timer" >/dev/null 2>&1 || true
    fi
  done

  if command -v snap >/dev/null 2>&1; then
    snap refresh --hold=forever >/dev/null 2>&1 || true
  fi

  # 2. Pre-Flight Network & Lock Checks
  echo "[*] Checking network connectivity..."
  if ! ping -c 1 -W 3 1.1.1.1 >/dev/null 2>&1 && ! ping -c 1 -W 3 9.9.9.9 >/dev/null 2>&1; then
    echo "[ERROR] No network connectivity detected. Connect to staging network and retry."
    exit 1
  fi

  while fuser /var/lib/dpkg/lock-frontend >/dev/null 2>&1; do
    echo "[*] Waiting for dpkg lock to release..."
    sleep 3
  done

  export DEBIAN_FRONTEND=noninteractive

  # 3. APT System & Security Patching (Single-line to prevent paste errors)
  echo "[*] Running APT update and full-upgrade..."
  apt-get update -qq
  apt-get -y -o Dpkg::Options::="--force-confdef" -o Dpkg::Options::="--force-confold" full-upgrade

  echo "[*] Cleaning unused packages and APT cache..."
  apt-get -y autoremove --purge
  apt-get -y autoclean

  # 4. Snap Patching (Unhold -> Refresh -> Re-hold)
  if command -v snap >/dev/null 2>&1; then
    echo "[*] Refreshing Snap packages..."
    snap refresh --unhold
    snap refresh || echo "[WARN] Snap refresh returned a non-zero status."
    snap refresh --hold=forever
  fi

  # 5. Flatpak Patching (Optional if installed)
  if command -v flatpak >/dev/null 2>&1; then
    echo "[*] Updating Flatpak packages..."
    flatpak update -y --noninteractive
    flatpak uninstall --unused -y --noninteractive
  fi

  # 6. Firmware & UEFI CA Updates (fwupd)
  if command -v fwupdmgr >/dev/null 2>&1; then
    echo "[*] Checking LVFS firmware and UEFI CA updates..."
    fwupdmgr refresh --force || echo "[WARN] fwupdmgr refresh failed or offline."

    set +e
    fwupdmgr update -y
    FW_RC=$?
    set -e

    if [[ $FW_RC -ne 0 && $FW_RC -ne 2 ]]; then
      echo "[WARN] fwupdmgr update exited with code $FW_RC."
    elif [[ $FW_RC -eq 2 ]]; then
      echo "[*] Firmware is already up to date."
    fi
  fi

  # 7. Security Baseline Verification
  echo "------------------------------------------------------------"
  echo "[*] Verifying Host Hardening Baseline..."

  if ufw status verbose | grep -q "Status: active" && ufw status verbose | grep -q "Default: deny (incoming)"; then
    echo "    - [PASS] UFW is active with default-deny incoming."
  else
    echo "    - [FAIL] UFW is misconfigured or inactive!"
  fi

  RULE_COUNT=$(ufw status numbered | grep -cE "^\[[0-9]+\]" || true)
  if [[ "$RULE_COUNT" -gt 0 ]]; then
    echo "    - [WARN] $RULE_COUNT custom UFW rule(s) present (review before assessment):"
    ufw status numbered | sed 's/^/        /'
  else
    echo "    - [PASS] Zero leftover custom UFW rules."
  fi

  if systemctl is-active --quiet ollama; then
    if ss -tln | grep -q "127.0.0.1:11434" && ! ss -tln | grep -qE "0\.0\.0\.0:11434|\[::\]:11434"; then
      echo "    - [PASS] Ollama is bound strictly to 127.0.0.1:11434."
    else
      echo "    - [FAIL] Ollama binding is exposed! Check /etc/systemd/system/ollama.service.d/override.conf"
    fi
  fi

  if systemctl is-active --quiet ssh || systemctl is-active --quiet sshd; then
    echo "    - [WARN] OpenSSH server is active!"
  else
    echo "    - [PASS] OpenSSH server is inactive."
  fi

  # 8. Reboot & Verification Summary
  echo "------------------------------------------------------------"
  echo "[*] Summary:"
  echo "    - Running Kernel: $(uname -r)"
  echo "    - Background APT timers: $(systemctl is-enabled apt-daily.timer 2>&1 || true)"

  if [[ -f /var/run/reboot-required ]]; then
    echo "    - [ACTION REQUIRED] Reboot needed to apply updates:"
    cat /var/run/reboot-required.pkgs 2>/dev/null | sed 's/^/        * /' || true
  else
    echo "    - Reboot Required: No"
  fi

  echo "Patch Management Run Completed: $(date -Is)"
  echo "============================================================"
  EOF
  ```
- [ ] **Validate syntax before first execution:**
  ```bash
  sudo bash -n /usr/local/sbin/patch-host.sh
  ```
- [ ] **Run the initial patch and lockdown cycle:**
  ```bash
  sudo /usr/local/sbin/patch-host.sh
  ```

- [ ] **Kernel Hardening through sysctl:**
  ```bash
  sudo nano /etc/sysctl.d/99-security-hardening.conf

  # ==========================================
  # Linux Kernel Security Hardening
  # ==========================================
  # Filesystem protections
  fs.protected_hardlinks = 1
  fs.protected_symlinks = 1
  fs.protected_fifos = 2
  fs.protected_regular = 2
  
  # Disable core dumps for setuid processes
  fs.suid_dumpable = 0

  # Network protection
  net.ipv4.conf.all.accept_redirects = 0
  net.ipv4.conf.default.accept_redirects = 0
  net.ipv4.conf.all.send_redirects = 0
  net.ipv4.conf.default.send_redirects = 0
  net.ipv4.conf.all.accept_source_route = 0
  net.ipv4.conf.default.accept_source_route = 0

  # Disable IPv4 source routing
  net.ipv4.conf.all.rp_filter = 1
  net.ipv4.conf.default.rp_filter = 1

  # Disable ICMP redirects
  net.ipv4.conf.all.secure_redirects = 0
  net.ipv4.conf.default.secure_redirects = 0

  # TCP SYN flood protection
  net.ipv4.tcp_syncookies = 1

  # Disable IPv6 router advertisements
  net.ipv6.conf.all.accept_redirects = 0
  net.ipv6.conf.default.accept_redirects = 0

  # Kernel protection
  kernel.randomize_va_space = 2
  kernel.kptr_restrict = 2
  kernel.dmesg_restrict = 1
  kernel.yama.ptrace_scope = 1

  # Restrict unprivileged BPF
  kernel.unprivileged_bpf_disabled = 1


  sudo sysctl --system
  ```
- [ ] *(Optional)* Remove desktop GUI update popups if running Ubuntu Desktop:
  ```bash
  sudo apt purge -y update-notifier
  ```

---

## Phase 4: Capture the Golden Image to USB HDD

Once your base laptop is hardened and patched:

- [ ] **Verify UUID mounting** in `/etc/fstab` and `/etc/crypttab` (ensure no hardcoded `/dev/sda` or `/dev/nvme0n1` paths exist so the image boots on both SATA and NVMe laptops):
  ```bash
  cat /etc/fstab
  cat /etc/crypttab
  ```
- [ ] **Shut down the source laptop** completely (`sudo poweroff`).
- [ ] **Plug in both the Flash Drive (Ubuntu Live USB) and external USB HDD** into the source laptop, then boot into the Flash Drive (**Try Ubuntu**).
- [ ] **Identify the internal drive and the external USB HDD:**
  ```bash
  lsblk -o NAME,MODEL,TRAN,SIZE,FSTYPE
  ```
  *(Note: Internal SATA shows `sata` under `TRAN`, typically `/dev/sda`; External USB HDD shows `usb` under `TRAN`, e.g., `/dev/sdc1`.)*
- [ ] **Ensure no partitions on the internal source drive are mounted:**
  ```bash
  sudo umount /dev/sda* 2>/dev/null || true
  ```
- [ ] **Mount the external USB HDD:**
  ```bash
  sudo mkdir -p /mnt/usb-hdd
  sudo mount /dev/sdc1 /mnt/usb-hdd
  ```
- [ ] **Stream and compress the internal disk into a Golden Image on the USB HDD:**
  ```bash
  sudo dd if=/dev/sda bs=64K status=progress conv=noerror,sync | zstd -T0 -3 > /mnt/usb-hdd/pentest-golden.img.zst
  ```
- [ ] **Flush write buffers, unmount, and power off:**
  ```bash
  sync
  sudo umount /mnt/usb-hdd
  sudo poweroff
  ```

---

## Phase 5: Restore / Clone Golden Image to Target Laptop (NVMe or HDD)

Use this procedure to clone the Golden Image onto your NVMe laptop (or to re-image either laptop after an engagement).

- [ ] **Plug both the Flash Drive and external USB HDD** into the target laptop and boot from the Flash Drive (**Try Ubuntu**).
- [ ] **Identify the internal target drive and external USB HDD:**
  ```bash
  lsblk -o NAME,MODEL,TRAN,SIZE,FSTYPE
  ```
  *(Target NVMe SSD is typically `/dev/nvme0n1`; Target SATA HDD is typically `/dev/sda`.)*
- [ ] **Unmount any auto-mounted partitions on the target internal drive:**
  ```bash
  sudo umount /dev/nvme0n1* 2>/dev/null || true
  ```
- [ ] **Mount the external USB HDD:**
  ```bash
  sudo mkdir -p /mnt/usb-hdd
  sudo mount /dev/sdb1 /mnt/usb-hdd
  ```
- [ ] **Stream the compressed Golden Image onto the target internal drive:**
  - **For NVMe SSD Laptop (`/dev/nvme0n1`):**
    ```bash
    zstdcat /mnt/usb-hdd/pentest-golden.img.zst | sudo dd of=/dev/nvme0n1 bs=64K status=progress
    ```
  - **For SATA HDD Laptop (`/dev/sda`):**
    ```bash
    zstdcat /mnt/usb-hdd/pentest-golden.img.zst | sudo dd of=/dev/sda bs=64K status=progress
    ```
- [ ] **Flush buffers and repair the backup GPT header** to match the target disk's exact sector count:
  ```bash
  sync
  # For NVMe target:
  sudo sgdisk -e /dev/nvme0n1
  # (Or for SATA HDD target: sudo sgdisk -e /dev/sda)
  ```
- [ ] **Shut down and unplug both USB drives** before booting:
  ```bash
  sudo umount /mnt/usb-hdd
  sudo poweroff
  ```
- [ ] **Boot into the freshly imaged laptop** and expand the encrypted LVM partition if the target drive is larger than the source image:
  ```bash
  # For NVMe laptop (Partition 3 = default Ubuntu LUKS partition):
  sudo growpart /dev/nvme0n1 3
  sudo cryptsetup resize dm_crypt-0
  sudo pvresize /dev/mapper/dm_crypt-0
  sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
  ```
- [ ] **Regenerate a unique Machine ID and Hostname** (if operating multiple laptops simultaneously):
  ```bash
  sudo rm -f /etc/machine-id
  sudo systemd-machine-id-setup
  sudo hostnamectl set-hostname pentest-node-01
  ```

---

## Phase 6: Repeatable 2-Week Assessment Lifecycle Checklist

### Pre-Assessment Staging (Before Leaving for Site)
- [ ] Restore the Golden Image from the USB HDD (Phase 5).
- [ ] Connect the laptop to your trusted staging network.
- [ ] Run `sudo /usr/local/sbin/patch-host.sh` (have your LUKS passphrase handy in case `fwupd` updates boot measurements).
- [ ] Verify all `[PASS]` indicators in the script output (UFW active, 0 custom rules, Ollama bound to `127.0.0.1:11434`, background timers `masked`).
- [ ] Update any assessment-specific tooling or local Ollama models.
- [ ] Reboot if `/var/run/reboot-required` was flagged and verify `uname -r`.
- [ ] Power off completely (`sudo poweroff`) before transit.

### Post-Assessment Teardown (After Max 2 Weeks)
- [ ] Archive encrypted client assessment data and logs to secure storage.
- [ ] Boot into the Ubuntu Live Flash Drive (**Try Ubuntu**).
- [ ] Wipe the internal drive before re-imaging (or overwrite directly with the Golden Image):
  - **Fast cryptographic/zero wipe prior to re-imaging:**
    ```bash
    # For NVMe SSD:
    sudo blkdiscard -f /dev/nvme0n1 || sudo nvme format /dev/nvme0n1 --ses=1
    ```
- [ ] Re-apply the Golden Image from `/mnt/usb-hdd/pentest-golden.img.zst` (Phase 5) so the laptop is clean and ready for the next engagement.