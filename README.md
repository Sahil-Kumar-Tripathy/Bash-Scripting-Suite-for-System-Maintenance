# Capstone: System Maintenance Suite (Linux - Bash)

This repository contains a **System Maintenance Suite** implemented for **Linux (Bash)** environments.

## What’s included
- `bash/`
  - `backup.sh` — create compressed backups (default: /home).
  - `update_cleanup.sh` — update packages (apt) and clean the system.
  - `log_monitor.sh` — monitor a log file for keywords and write alerts.
  - `rotate_logs.sh` — compress and archive logs and prune old archives.
  - `menu.sh` — interactive menu to run the scripts.

## Usage
1. Make scripts executable:
```bash
cd bash
chmod +x *.sh
```
2. Run the menu:
```bash
./menu.sh
```
3. Scripts accept optional arguments. See headers inside each script for details.

## Notes & Requirements
- `update_cleanup.sh` assumes a Debian/Ubuntu system with `apt` and must be run with `sudo` or as root.
- `log_monitor.sh` uses `tail -F` and must be able to read the target logfile (e.g., `/var/log/syslog`).
- Edit default paths at the top of any script to suit your system.
- This project is prepared for immediate upload to GitHub for Capstone submission.

## Author
Prepared for submission for campus drive - WIPRO.
