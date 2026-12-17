# 01 – Wazuh Server Setup

Goal: an all-in-one Wazuh server (manager + indexer + dashboard) on an Ubuntu ARM VM.

## 1. Create the VM (Parallels)

- **OS:** Ubuntu Server **24.04 LTS ARM64** (Wazuh lists 24.04 as supported; don't use 26.04 yet)
- **CPU / RAM:** 4 vCPU, 8 GB RAM (Wazuh's quickstart recommendation for up to 25 agents). On a 24 GB Mac with an emulated Windows VM, 6 GB can work if you're tight, but expect a slower dashboard.
- **Disk:** 50 GB
- **Network:** Shared Network (same as DC01 and Kali)

After install:

```bash
sudo apt update && sudo apt -y upgrade
ip a            # note the VM's IP -> <WAZUH_IP>
```

## 2. Install Wazuh (all-in-one)

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```

When it finishes it prints the dashboard URL and the `admin` password. **Save the password in your password manager.**

If you lose it:

```bash
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
```

> ⚠️ `wazuh-install-files.tar` contains passwords and certificates. It's in `.gitignore`, so never commit it.

## 3. Log in

Browse to `https://<WAZUH_IP>` from your Mac, accept the self-signed cert warning, and log in as `admin`.

📸 **Screenshot:** dashboard home page → `screenshots/01-dashboard.png`

## 4. (Optional, for debugging) Turn on raw event archiving

This lets you see the exact field names Windows events arrive with, which is very useful when a rule doesn't fire.

Edit `/var/ossec/etc/ossec.conf` and set inside `<global>`:

```xml
<logall_json>yes</logall_json>
```

```bash
sudo systemctl restart wazuh-manager
sudo tail -f /var/ossec/logs/archives/archives.json | grep 4769   # example
```

Turn it back off once your rules work, because it uses a lot of disk.
