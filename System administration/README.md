### Check System Information
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/System%20administration/Scripts/systeminfo.sh | sudo bash
```

### Check System Information (alternative report)
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/System%20administration/Scripts/check-system-info.sh | sudo bash
```

### Change Hostname
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/System%20administration/Scripts/change-hostname.sh -o change-hostname.sh
sudo bash change-hostname.sh
```

### Disable Suspend on Laptop Lid Close
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/System%20administration/Scripts/disable-lid-suspend.sh | sudo bash
```

### AMD GPU Fix (sets amdgpu.runpm=0)
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/System%20administration/Scripts/apply-amdgpu-fix.sh | sudo bash
```

Replaces the existing `GRUB_CMDLINE_LINUX_DEFAULT` options (a backup is saved in `/etc/default`). Reboot to apply.

### Disable / Restore AMD GPU Driver
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/System%20administration/Scripts/disable-amdgpu.sh -o disable-amdgpu.sh
sudo bash disable-amdgpu.sh status
```

Replace `status` with `disable` or `restore` to make the change. Do not disable the driver if AMD is the only graphics adapter: the screen may stay black. Reboot to apply.
