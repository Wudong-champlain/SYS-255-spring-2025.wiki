To enhance security on a CentOS server, it is crucial to disable remote SSH login for the root user. This prevents direct root access, reducing the risk of brute-force attacks and unauthorized access.

Step with list of command used:

Steps to Secure SSH
Open the SSH Configuration File:

sudo nano /etc/ssh/sshd_config

Disable Root Login:
Locate the following line:


PermitRootLogin yes
Change it to:


PermitRootLogin no
Allow a Regular User for SSH:
Ensure you have a non-root user with sudo privileges. If needed, create one:


sudo useradd -m newuser
sudo passwd newuser
sudo usermod -aG wheel newuser
Restart SSH Service:
Save the file and restart the SSH service to apply changes:


sudo systemctl restart sshd
Test the Configuration:
Open a new terminal and try logging in as root. It should be denied. Instead, log in using the newly created user and escalate privileges with sudo when needed.


sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --reload
sudo yum install fail2ban -y

Conclusion
By disabling root SSH access and using a non-root user for remote management, the system becomes significantly more secure. Always ensure proper user permissions and monitor access logs (/var/log/secure) for any unauthorized login attempts.