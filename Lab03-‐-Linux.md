In this lab i first set up my dhcp01, and for this vm to set the IP address and the hostname i went into **nmtui**. This allow me to edit the ethonet of dhcp

The exit thing i did was add a new user and set him as a member of wheel, to add a new user i did useradd wu then did passwd wu and added a password. For wheel i did usermod -aG wheel wu. All of this first two step allowed me to ping google and any system inside 10.0.5.0/24

Then for step 3 i added dhcp into my DNS server with the A and PTR records which we did last lab

For step 4 i install putty in my wks and it allowed me to remotely access my dhcp vm

for step 5 we looked at all the history by doing "history" to see all the command that was used and "History -c" clear the history