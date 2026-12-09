# Setting fail2ban utilites from bruteforce
## Step 1, Update system
Print in terminal:
```bash
sudo apt update && sudo apt upgrade -y
```
## Step 2, Install Fail2ban
`Version Ubuntu/Debian`
```bash
sudo apt install fail2ban -y
```
And enable service:
```bash
sudo systemctl enable --now fail2ban
```
## Step 3, Install Nano (file editor)
```bash
sudo apt install nano -y
```
File save = ctrl+O, Exit file = 
## Step 4, Create Configuration
print in terminal (root):
```bash
cd /etc/fail2ban
sudo nano jail.local
```
Paste down text to file jail.local
```bash

