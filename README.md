# Implementation of Fail2Ban on Arista EOS

A robust, "semi-native" implementation of [Fail2Ban](https://github.com/fail2ban/fail2ban) for Arista EOS switches.

This solution monitors SSH login attempts and automatically blocks offending IP addresses using **Hardware Access Control Lists (ACLs)** rather than standard Linux `iptables`. This ensures that malicious traffic is dropped by the switch ASIC, protecting the control plane CPU from exhaustion.

## 🚀 Key Features

* **Hardware Enforcement:** Uses `pyeapi` to program the switch ASIC, providing line-rate blocking that `iptables` cannot offer on network gear.
* **Single-File Deployment:** The entire solution (installer, manager, and helper scripts) is contained in one Python script (`eos-fail2ban-server`).
* **Persistence:** Fully survives reboots and upgrades via the EOS Daemon Manager.
* **Syslog Integration:** Automatically logs bans/unbans to EOS syslog (`local4.notice`) for forwarding to CloudVision/ELK.
* **VRF Aware:** Protects the switch globally across all VRFs (Management and Data plane).
* **Auto-Installation:** Automatically downloads and compiles Fail2Ban from source if missing.

---

## 📋 Prerequisites

* Arista EOS (based on RHEL/AlmaLinux 9).
* Internet access from the switch (for the initial download of Fail2Ban source).
    * *Note: If offline, you can manually upload the `master.zip` from the Fail2Ban repo to `/mnt/flash/fail2ban/`.*
* `root` or administrative access to the EOS CLI.

---

## 🛠️ Installation

### 1. Prepare the Directory
On the switch, create the persistent script directory:
```sh
bash mkdir -p /mnt/flash/fail2ban/scripts
```

### 2. Install the Script
Copy the content of `eos-fail2ban-server` (provided in this repo) to the switch at: ```/mnt/flash/fail2ban/scripts/eos-fail2ban-server```

Make it executable:
```sh
bash chmod +x /mnt/flash/fail2ban/scripts/eos-fail2ban-server
```

### 3. Configure the Daemon
Configure EOS to run the script as a background daemon. This handles the lifecycle, restarting it if it crashes.

```sh
configure terminal
daemon Fail2Ban
   exec /mnt/flash/fail2ban/scripts/eos-fail2ban-server --bantime 1h --findtime 10m --maxretry 5
   no shutdown
end
write memory
```

### ⚙️ Configuration
You can adjust the security policy directly via the EOS CLI by modifying the arguments passed to the daemon.
| Argument | Default | Description |
| ------ | ------ | ------ |
| --bantime | 1h | Duration of the ban. Supports suffixes (m, h, d, w). |
| --findtime | 10m | The time window in which failures are counted. |
| --maxretry | 5 | Number of failed attempts allowed before banning.|

**Example:** Modify running policy to ban for 1 week after 3 failed attempts with default/implied `--findtime`:
```sh
daemon Fail2Ban
   exec /mnt/flash/fail2ban/scripts/eos-fail2ban-server --bantime 1w --maxretry 3
   shutdown
   no shutdown
```

## 🔍 Verification
### 1. Check Service Status
Verify the daemon is running and successfully installed Fail2Ban:
```sh
show daemon Fail2Ban logs
```
*Look for:* `Starting fail2ban-server...`

### 2. Check Active Bans (Hardware)
This confirms the ACLs are actually applied to the Control Plane:
```sh
bash fail2ban-client status sshd
```

## 🆘 Recovery & Safety
How to Unban an IP Manually
> Replace `<IP>` with the address you wish to unban for these methods.

**Method A: Via Fail2Ban (Recommended)** Removes the ban from memory and cleans up the ACL.
```sh
bash fail2ban-client set sshd unbanip <IP>
```

**Method B: Via EOS CLI (Emergency)** Manually punch a hole in the ACL if Fail2Ban is unresponsive.
```sh
configure terminal
ip access-list SSH-BlockList
   no deny ip host <IP> any
```
> Exit the ACL to commit the change

### Whitelisting
To prevent locking yourself out, pre-configure a whitelist in the ACL before the dynamic rules.

```sh
ip access-list SSH-BlockList
   10 permit ip 192.168.1.0/24 any
   20 permit ip host 10.0.0.5 any
   ! Fail2Ban will dynamically insert deny rules below here (sequence 1000+)
```

## 📂 Architecture
The solution uses the following directory structure on persistent storage (`/mnt/flash`):
```sh
/mnt/flash/fail2ban/
├── source/                  # Fail2Ban Source (auto-downloaded)
└── scripts/
    ├── eos-fail2ban-server  # Main Daemon (you install this)
    └── eos_ban_manager.py   # Helper Script (auto-generated)
```

1. `eos-fail2ban-server`: The entry point. It checks for the source code, compiles it, generates `/etc/fail2ban` config files, and launches the server.
2. `eos_ban_manager.py`: A helper script that translates Fail2Ban actions into [pyeapi](https://github.com/arista-eosplus/pyeapi/blob/master/docs/quickstart.rst) calls to modify the Switch ACL.

## ⚠️ VRF & Namespace Notice
This solution applies bans **Globally**.
- The EOS Control Plane ACL is shared across all VRFs.
- If an IP is banned, it is blocked on the `default` VRF and any other instantiated management or tenant VRFs *simultaneously*.
- Ensure your whitelisting strategy accounts for this global behavior.
