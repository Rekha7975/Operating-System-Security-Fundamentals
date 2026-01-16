#!/bin/bash

echo "======================================"
echo "   OPERATING SYSTEM SECURITY LAB"
echo "======================================"

# Show current user
echo "Current User:"
whoami

# Show logged in users
echo "Logged In Users:"
who

# Create test file
echo "Creating test file..."
touch security.txt

# Show permissions
echo "File Permissions Before:"
ls -l security.txt

# Change permissions
echo "Changing Permission to 755..."
chmod 755 security.txt

# Change ownership
sudo chown $USER:$USER security.txt

# Show updated permissions
echo "File Permissions After:"
ls -l security.txt

# Firewall configuration
echo "Checking Firewall Status..."
sudo ufw status

echo "Enabling Firewall..."
sudo ufw enable

echo "Allowing SSH..."
sudo ufw allow ssh

echo "Blocking Telnet Port..."
sudo ufw deny 23

echo "Firewall Status:"
sudo ufw status verbose

# Show running processes
echo "Running Processes:"
ps aux | head -10

# Show running services
echo "Running Services:"
systemctl list-units --type=service --state=running | head -10

# Disable unnecessary service
echo "Disabling Bluetooth Service..."
sudo systemctl stop bluetooth
sudo systemctl disable bluetooth

# Update system
echo "Updating System..."
sudo apt update -y

# Install antivirus
echo "Installing ClamAV Antivirus..."
sudo apt install clamav -y

echo "======================================"
echo "   OS HARDENING COMPLETED SUCCESSFULLY"
echo "======================================"
