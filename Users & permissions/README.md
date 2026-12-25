### Allow IP Change permission to users
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/Users%20%26%20permissions/Scripts/net-permission.sh -o net-permission.sh
sudo bash net-permission.sh
```

### User Management (add, remove, rename, list, reset password, lock, unlock)
```
curl -sSL https://raw.githubusercontent.com/srlsec/LinuxOpsLab/refs/heads/main/Users%20%26%20permissions/Scripts/user-operations.sh | sed 's/\r$//' > user-operations.sh
sudo bash user-operations.sh
```
