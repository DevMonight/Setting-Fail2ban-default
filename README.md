# Setting fail2ban utilites from bruteforce
---
## Number 1, Update system
Print in terminal:
```bash
sudo apt update && sudo apt upgrade -y
```
---
## Number 2, Install Fail2ban
`Version Ubuntu/Debian`
```bash
sudo apt install fail2ban -y
```
And enable service:
```bash
sudo systemctl enable --now fail2ban
```