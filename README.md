# LinuxOpsLab 🐧

A practical collection of **Linux scripts, commands, notes, troubleshooting guides, and hands-on labs** for system administration, networking, security, and automation.

## 🎯 Purpose

**LinuxOpsLab** is a personal Linux operations knowledge base designed to document practical work with Linux systems.

It covers:

* 🐧 Linux system administration
* 💻 Bash & shell scripting
* 🌐 Networking
* 🔐 Linux security
* 📦 Package management
* ⚙️ System services & processes
* 💾 Storage & filesystems
* 👤 Users & permissions
* 🔑 SSH & remote administration
* 🐳 Docker & containers
* 🔧 Troubleshooting
* 🤖 Automation
* 🧪 Practical labs
  
### Install Basic Tools
```
sudo apt install traceroute putty iputils-ping net-tools -y
sudo apt install linssid -y 
```
### Check System Information
```
curl -sSL https://raw.githubusercontent.com/srlsec/bash-scripts/refs/heads/main/systeminfo.sh | sudo bash
```
### Allow IP Change permission to users
```
wget https://raw.githubusercontent.com/srlsec/bash-scripts/refs/heads/main/net-permission.sh
```
### Dialup profile create 
```
wget https://raw.githubusercontent.com/srlsec/bash-scripts/refs/heads/main/dialup-create.sh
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



