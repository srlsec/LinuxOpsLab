# LinuxOpsLab 🐧

A practical collection of **Linux scripts, commands, notes, troubleshooting guides, and hands-on labs** for system administration, networking, security, and automation.

## 🎯 Purpose

**LinuxOpsLab** is a personal Linux operations knowledge base designed to document practical work with Linux systems.

It covers:

* 🐧 [System administration](System%20administration/README.md)
* 💻 Bash & shell scripting
* 🌐 [Networking](Networking/README.md)
* 🔐 Linux security
* 📦 [Package management](Package%20management/README.md)
* ⚙️ System services & processes
* 💾 Storage & filesystems
* 👤 [Users & permissions](Users%20%26%20permissions/README.md)
* 🔑 SSH & remote administration
* 🐳 [Docker & containers](Package%20management/README.md#install-docker)
* 🔧 Troubleshooting
* 🤖 Automation
* 🧪 Practical labs
  
## 📂 Contents

* 📦 [Package management](Package%20management/README.md): install scripts for apps and tools
* 🌐 [Networking](Networking/README.md): dial-up (PPPoE) setup
* ⚙️ [System administration](System%20administration/README.md): system reports, hostname, lid suspend, AMD GPU
* 👤 [Users & permissions](Users%20%26%20permissions/README.md): user management and IP change permission

### Install Basic Tools
```
sudo apt install traceroute putty iputils-ping net-tools -y
sudo apt install linssid -y 
```

### Run DWService
```
https://site009.dwservice.net/app/agent/4/installer/dwagent.sh

Open downloads folder > right click to open terminal
chmod +X dwagent.sh
./dwagent.sh
```

## ⚠️ Disclaimer

The scripts and commands in this repository are intended for **learning, system administration, testing, and authorized environments**.

Always understand what a script does before executing it, especially when running commands with `sudo` or modifying system/network configuration.

## 📚 Philosophy

> Learn → Practice → Automate → Document

LinuxOpsLab focuses on **practical Linux operations**, not just memorizing commands.

## 📌 Status

🚧 **Actively maintained and continuously updated.**

New commands, scripts, notes, troubleshooting solutions, and labs will be added over time.

---

**LinuxOpsLab — Learn Linux. Build Systems. Automate Operations.**



