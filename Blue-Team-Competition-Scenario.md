# Scenario: Blue Team Security Competition

In this scenario, you are part of a blue team responsible for securing a Linux server during a security competition. The opposing red team will attempt to compromise your server, and your goal is to rapidly harden your system to prevent unauthorized access and maintain system integrity.

## Objective

Secure the Linux server using the `userkiller.sh` and `croncheck.sh` scripts from the BlueLinuxBastion project to mitigate potential attacks from the red team.

## Prerequisites

- You have root access to the Linux server.
- UFW or iptables is installed on the server.
- The Blue Linux Bastion scripts have been downloaded and made executable.

## Step-by-Step Usage

### Step 1: Initial Configuration
Before the competition starts, perform initial system checks and prepare your environment:
- Verify that SSH and the firewall are functioning.
- Prepare the `allowed_ips.txt` with IPs and ports that should have access to prevent locking out your team or the judges. 

### Step 2: Deploying Userkiller.sh
1. **Run userkiller.sh**:
   ```bash
   sudo ./userkiller.sh <username_to_exclude>
   ```
   - Replace `<username_to_exclude>` with a username that should not be affected by the hardening process (typically, your competition admin account).
   - This script will log out non-essential users, secure SSH configurations, update passwords, and set up necessary firewall rules.

2. **Monitor Outputs**:
   - Observe the console output and `/var/log/userkiller.log` for any errors or confirmation messages indicating successful execution.

### Step 3: Establishing Periodic Checks with Croncheck.sh
1. **Configure cronline.txt**:
   - Modify `cronline.txt` to include the correct path to `croncheck.sh` and set a frequent execution interval (e.g., every 15 minutes).
   - Add this cron job to the system's crontab:
     ```bash
     crontab -e
     # Paste the modified cronline.txt content here
     ```

2. **Activate the Cron Job**:
   - Ensure the cron job is running by checking the system's cron log or using:
     ```bash
     systemctl status cron
     ```

### Step 4: Continuous Monitoring
- Regularly check `/var/log/script_failure.log` to see if `croncheck.sh` encounters any issues.
- Maintain vigilance on firewall logs and SSH access logs to detect any unauthorized attempts to access the server.

### Step 5: Respond to Incidents
- If you discover any security breaches or failed checks, review the configurations and adjust the scripts as necessary.
- Enhance firewall rules or SSH settings in response to the attack patterns observed.

### Step 6: Post-Competition Review
- After the competition, review all logs and script outputs to assess the effectiveness of your hardening measures.
- Analyze any successful breaches or attempts and adjust your scripts for future competitions.

## Conclusion

Using the Blue Linux Bastion scripts effectively increases your server's resilience against attacks in a competitive environment. By automating critical security tasks and ensuring continuous monitoring, you can focus on strategy and response rather than initial hardening.