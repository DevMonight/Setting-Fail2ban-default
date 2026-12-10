# Setting fail2ban utilite, safety bruteforce
## Step 1, Update system
Write in terminal:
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
File save = ctrl+O, Exit file = ctrl+X
## Step 4, Create Configuration
Write in terminal:
```bash
cd /etc/fail2ban
sudo nano jail.local
```
Paste down text to file jail.local
```bash
[DEFAULT]
# You're local ip. Fail2ban never ban this.
ignoreip = 127.0.0.1/8 ::1 

# Default setting ban (Can you castomize it for you)
bantime  = 7d
findtime = 1m
maxretry = 3

# Setting sshd service
[sshd]
enabled = true
backend = systemd
port = ssh
maxretry = 3
findtime = 1m
bantime = 1d
```
## Step 5, Finish!
Need restart and start service
Paste you're terminal:
```Bash
sudo systemctl restart fail2ban
```
Check status utilites
```Bash
sudo systemctl status fail2ban --no-pager
```
Check status ssh service and banned addresses
```Bash
sudo fail2ban-client status sshd
```
## Thank you.
