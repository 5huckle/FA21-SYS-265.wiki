# How to deploy ADDS

1. Use 'Manage' on the top right, select 'Add Roles and Features'

2. Find Active Directory Domain Services, follow all prompts to install. Create a new forest, use yourname.local as the domain.

# DOCKER LAB

New-ADOrganizationalUnit -Name "lorem ipsum" # This adds a new organizational unit via Powershell

***

# AD - GPO LAB

New-ADOrganizationalUnit -Name "lorem ipsum" # This adds a new organizational unit via Powershell

Make sure the filepath isn't local


***

# CentOS LAB

### NMCLI

1. nmcli con show
2. nmcli con mod ens192 ipv4.addresses 10.0.5.100/24 - Sets IP 
3. nmcli con mod ens192 ipv4.gateway 10.0.5.2 - Sets Gateway 
4. nmcli con mod ens192 ipv4.dns “8.8.8.8” - Sets up DNS server
5. nmcli con mod enps03 ipv4.method manual - Changes IP from dynamic to static

Issues + Fixes

PROBLEM: DNS issues. Unable to ping via hostname, only IP. Domain was successfully joined but DNS was not allowed

FIX: Enabled port 53 on Firewall, as well as 443 and 80 for full internet connectivity. 


PROBLEM: 

FIX:


ssh-keyscan -t ecdsa-sha2-nistp256 localhost | ssh-keygen -lf -  # Verify fingerprint




***

# DFS LAB


You can set up hosts as servers via server manager 

