### Install Google chrome
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/Package%20management/Scripts/chrome-install.sh | sed 's/\r$//' |   bash
```
### TFTP Server Installation and Configuration
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/tftp-server-setup.sh | sudo bash
```
### Install Termius
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/Package%20management/Scripts/termius-install.sh | sed 's/\r$//' | sudo bash
```

### Install Termius Alpha (Safe Crack)
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/termius-cracked-install.sh.sh | sed 's/\r$//' | sudo bash
```
### Install Rustdesk
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/Package%20management/Scripts/rustdesk-install.sh | sed 's/\r$//' | sudo bash
```
### Install MegaCMD
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/Package%20management/Scripts/megacmd-install.sh | sudo bash
```
### Install Teamviewer
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/Package%20management/Scripts/teamviewer-install.sh | sed 's/\r$//' | sudo bash

Issue: Mouse and keyboard input do not work.
sudo nano /etc/gdm3/custom.conf
WaylandEnable=false
```
### Install Docker
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/Package%20management/Scripts/docker-install.sh | sudo bash
```
### Install Wireshark
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/Package%20management/Scripts/wireshark-install.sh | sudo bash

sudo dpkg-reconfigure wireshark-common
sudo usermod -aG wireshark $USER
reboot pc
```
### Install WireGuard 
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/Package%20management/Scripts/wireguard-install.sh | sed 's/\r$//' | sudo bash

allow permission to local users
-------------------------------
sudo visudo
username ALL=(ALL) NOPASSWD: /usr/bin/wg, /usr/bin/wg-quick

```
### Install LibreOffice  
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/Package%20management/Scripts/libreoffice.sh | sed 's/\r$//' | sudo bash
```

### Install Brave Browser  
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/Package%20management/Scripts/brave-browser.sh | sed 's/\r$//' | sudo bash
```

### Install Wine 
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/Package%20management/Scripts/wine-install.sh | sed 's/\r$//' | sudo bash
```

### Install Tailscale VPN 
```
curl -fsSL https://tailscale.com/install.sh | sh
```

### Install MobaXterm (required wine)
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/Package%20management/Scripts/mobaxterm-install.sh | sed 's/\r$//' | bash
```
### Install Xshell (required wine)
```
sudo apt install -y megatools

run as local user

megadl https://mega.nz/file/ZPJGhS5J#Gy0vkb7Um3NFr49NySnB0jIME6lyNEpO9C0kZApcXDQ
wine Xshell-8.0.0099.exe
```
### Microsoft Teams
```
sudo snap install teams-for-linux
```
### Install Zoiper 
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/Package%20management/Scripts/zoiper-install.sh | sed 's/\r$//' | sudo bash
```
### Install CC-agent 
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/cc-agent-install.sh | sed 's/\r$//' | sudo bash
```

### Install Packet Tracer 
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/Package%20management/Scripts/install-packet-tracer.sh | sed 's/\r$//' | sudo bash
```

### Install Linphone
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/install-linphone.sh | sed 's/\r$//' | sudo bash
```

### Install VS Code
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/Package%20management/Scripts/vscode-install.sh | sed 's/\r$//' | sudo bash
```

### Install Antigravity
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/Package%20management/Scripts/antigravity-install.sh | sed 's/\r$//' | sudo bash
```

### Install Anydesk
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/Package%20management/Scripts/anydesk-install.sh | sed 's/\r$//' | sudo bash

sudo nano /etc/gdm3/custom.conf
WaylandEnable=false
```

### Install WPS Office 
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/Package%20management/Scripts/wps-install.sh | sed 's/\r$//' | sudo bash
```
### Install Telegram
```
sudo snap install telegram-desktop
```
### Install IDM 
```
https://github.com/tazihad/idm-linux
```
### Install Spotify (crack) 
```
https://github.com/SpotX-Official/SpotX-Bash
```
### Install KVM/QEMU (Virtualization) 
```
sudo apt update && sudo apt upgrade -y && sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virt-manager -y && sudo systemctl enable --now libvirtd && sudo usermod -aG libvirt,kvm $USER
```
### Install NetBird VPN
```
curl -fsSL https://pkgs.netbird.io/install.sh | sudo bash
```
