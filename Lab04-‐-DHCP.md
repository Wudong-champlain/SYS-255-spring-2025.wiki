Step 1: Connect to DHCP Server
SSH into DHCP01 from AD01 using PuTTY or PowerShell SSH:
ssh wu@dhcp01.wu.local

Disable IE Enhanced Security Configuration (if needed for downloading PuTTY):
Open Server Manager > Local Server > IE Enhanced Security Configuration.
Turn it off for Administrators.

Step 2: Install DHCP Services
Update system packages:
sudo yum update -y (takes a long time)

Install DHCP server:
sudo yum install -y dhcp-server (if sudo yum install dhcp doesn't work)

Step 3: Configure DHCP Services
Switch to root user:
sudo -i
Edit the DHCP configuration file using vi:
vi /etc/dhcp/dhcpd.conf
"i" to edit the file

Modify the file by adding the following configuration:
"
subnet 10.0.5.0 netmask 255.255.255.0 {
    range 10.0.5.100 10.0.5.200;
    option domain-name "wu.local";
    option domain-name-servers 10.0.5.3;
    option routers 10.0.5.1;
    option broadcast-address 10.0.5.255;
}
"
Press ESC to exit edit mode.
Type :wq (write and quit).
Press Enter.

Step 4: Start and Enable DHCP Service
Start the DHCP service:
systemctl start dhcpd

Check service status:
systemctl status dhcpd

Enable DHCP to start on boot:
systemctl enable dhcpd

Step 5: Configure Firewall for DHCP
Check current firewall rules:
firewall-cmd --list-all

Allow DHCP traffic:
firewall-cmd --add-service=dhcp --permanent

Reload firewall rules:
firewall-cmd --reload

Verify DHCP is now allowed:
firewall-cmd --list-all

Step 6: View DHCP Logs
Since Rocky Linux uses journalctl instead of /var/log/messages, i used this command to view DHCP logs:
View DHCP logs:
sudo journalctl -u dhcpd --no-pager

Filter logs for WKS01 requests:
sudo journalctl -u dhcpd | grep wks01-wu

Check DHCP service status:
systemctl status dhcpd
