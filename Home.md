Welcome to the Blue Linux Bastion Wiki! This resource is designed to provide detailed information on the scripts and practices involved in hardening Linux systems using the tools provided in this repository. Navigate through the sections to get a comprehensive understanding of each script and how to use them effectively.

## Table of Contents
- [Overview](#Overview)
- [Installation](#Installation)
- [Script Descriptions](#Script-Descriptions)
  - [Userkiller.sh](#Userkillersh)
  - [Croncheck.sh](#Cronchecksh)
  - [Cronline.txt](#Cronlinetxt)
- [Configuration](#Configuration)
- [Usage Guidelines](#Usage-Guidelines)
- [Troubleshooting](#Troubleshooting)
- [Contributing](#Contributing)
- [Blue Team Competition Scenario](
https://github.com/fulco/BlueLinuxBastion/wiki/Blue-Team-Competition-Scenario)
- [License](#License)
- [Disclaimer](#Disclaimer)

---

## Overview

The Blue Linux Bastion project provides a set of scripts intended for the hardening of Linux systems, particularly useful for security competitions or general security enhancement. The scripts include functionalities for user management, SSH and firewall configuration, and regular checks to ensure ongoing system integrity.

---

## Installation

### Prerequisites
- Ensure you have root access to the Linux system where these scripts will be deployed.
- Verify that either UFW (Uncomplicated Firewall) or iptables is installed as they are required for firewall rule management.

### Steps
1. Clone the GitHub repository:
   ```bash
   git clone https://github.com/fulco/BlueLinuxBastion.git
   ```
2. Navigate to the cloned directory and make the scripts executable:
   ```bash
   chmod +x userkiller.sh croncheck.sh
   ```

---

## Script Descriptions

### Userkiller.sh
This script is designed to enhance system security by performing the following tasks:
- Logging out non-essential users and terminating their processes.
- Securing SSH by changing the default port and applying the immutable flag to the configuration.
- Setting up a backup administrator user with sudo privileges.
- Detailed logging is done to `/var/log/userkiller.log` for auditing.

### Croncheck.sh
Set up to be executed periodically via cron, this script ensures the system remains hardened by:
- Checking for the presence and privileges of the backup admin user.
- Verifying the immutability and unaltered state of the SSH configuration.
- Confirming that the firewall rules are unmodified.

### Cronline.txt
Provides an example cron job entry for automating the execution of `croncheck.sh` and ensures that any script failures are logged for review.

---

## Configuration

- **SSH Port**: The default SSH port can be changed within `userkiller.sh`.
- **Logging**: Paths for log files used by `userkiller.sh` and `croncheck.sh` can be modified to suit your system's logging standards.

---

## Usage Guidelines

Follow these steps to deploy and utilize the scripts:
1. Run `userkiller.sh` with a specified username to exclude from hardening operations:
   ```bash
   sudo ./userkiller.sh username_to_exclude
   ```
2. Respond to prompts to configure new passwords for other system users.
3. Update `cronline.txt` with the actual path to `croncheck.sh` and integrate it into your system's crontab to automate periodic checks.

---

## Troubleshooting

If you encounter issues, verify the following:
- The scripts are being run with root privileges.
- The firewall and SSH configurations are correctly set according to the script specifications.
- Logs are being generated as expected; consult `/var/log/userkiller.log` and `/var/log/script_failure.log` for details on any errors or operations.

---

## Contributing

Contributions are welcome to enhance the scripts' functionality or documentation. Please fork the repository, make your changes, and submit a pull request for review.

---

## License

This project is released under the MIT License. Full details can be found in the LICENSE file in the repository.

---

## Disclaimer

The provided scripts make substantial changes to system configurations. It is strongly recommended to test them in a non-production environment before use on critical systems to understand their impact fully.

---