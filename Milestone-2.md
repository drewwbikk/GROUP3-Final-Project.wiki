## Demo video

The following video shows:

* Redundant Linux DHCP works
* Ansible Controller and nodes are configured
* Util is domain joined
* MGMT02 configured

Video demonstration viewable [here](https://drive.google.com/file/d/1phaKZGeLxdt7DvOYMOt8hESE8RsLuZKR/view?usp=sharing).

Link to [RVTM](https://github.com/drewwbikk/GROUP3-Final-Project/wiki/RVTM) table

### Network Table

| Hostname        | IP & Subnet    | Gateway    | DNS Server      | Domain       |
| --------------- | -------------- | ---------- | --------------- | -----------  |
| dhcp01-group3   | 172.16.1.10/24 | 172.16.1.2 | 172.16.1.12, 13 | group3.local |
| dhcp02-group3   | 172.16.1.11/24 | 172.16.1.2 | 172.16.1.12, 13 | group3.local |
| mgmt02-group3   | 172.16.1.151/24| 172.16.1.2 | 172.16.1.12, 13 | group3.local |
| docker-group3   | 172.16.1.5/24  | 172.16.1.2 | 172.16.1.12, 13 | group3.local |
| util-group3     | 172.16.1.15/24 | 172.16.1.2 | 172.16.1.12, 13 | group3.local |
| wks01-group3    | DHCP           |            |                 |              |
| wks02-group3    | DHCP           |            |                 |              |

## Joining a Linux Server to a Windows Active Directory Domain

Use the following command to install the packages needed: 

`sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`

Use the following command to join the linux server to the domain:

`realm join --user=your-domain-admin-username@YOURDOMAIN.LOCAL yourdomain.local`

Be sure to make the domain capital letters in order to help realm discover the domain correctly.

Use the following command to check if the domain join was a success. If it is, you will see your domain's details in the output:

`realm list`

## Configuring mgmt02

mgmt01 is an ubuntu machine which will manage all the linux based machines. The user `group3-adm` was created as a named sudo user with the commands
```
sudo useradd group3-adm
sudo usermod sudo group3-adm
```
Next the hostname of mgmt02 was changed, and the files located at /etc/hosts and /etc/cloud/cloud.cfg were changed and preserve the new name of the machine. 

![mgmt02-configured](https://user-images.githubusercontent.com/61421800/114904391-d023a280-9de5-11eb-8eed-5b7cefc9eb89.PNG)
![cloud-cfg](https://user-images.githubusercontent.com/61421800/114904375-cb5eee80-9de5-11eb-85cf-ce628e1e1f68.PNG)

Finally the command below was executed

```
hostnamectl set-hostname mgmt02-group3
```

To configure mgmt02's networking, the file located at /etc/netplan/00-installer-config.yaml was edited to reflect the screenshot below

![netplan](https://user-images.githubusercontent.com/61421800/114904767-30b2df80-9de6-11eb-9c4f-291f3eefbfcc.PNG)

Then the command below was run to apply the changes
```
sudo netplan apply
```

## Configuring ansible

Ansible was installed on mgmt02 to a allow ansible commands to be run on multiple systems. Ansible and some packages were installed with the command
```
sudo apt install ansible sshpass python3-paramiko
```
To verify installation check the version of ansible

```
ansible --version
```
![ansible-version](https://user-images.githubusercontent.com/61421800/115466117-9d224a00-a1fd-11eb-8e44-6627115a6950.PNG)


Next create a file which will contain all the hosts to run ansible commands. Groups can also be specified so a certain ansible command will only run for certain hosts.  

![inventory-tx](https://user-images.githubusercontent.com/61421800/115471211-9992c100-a205-11eb-9c13-5c50ecc19508.PNG)


## Managing Linux/CentOS machines with ansible

For all the machines to be managed, we also created a sudo user called deployer which will run the ansible commands. 

First an RSA key must be generated on mgmt02. When prompted enter a secure password
```
ssh-keygen -t rsa
```

![generating rsa key](https://user-images.githubusercontent.com/61421800/115471636-4bca8880-a206-11eb-8cf9-8731b17bcfeb.PNG)

After the key must be copied to all the desired linux/CentOS machines

```
ssh-copyid -i /home/gropu3-adm/.ssh/id_rsa.pub [user]@[enter machine name]
```

Then to run commands first run commands
```
eval $(ssh-agent)
ssh-add -t 14400
```

Then the ansible commands can be run, make sure the inventory.txt file contains all the machines to run commands on with ansible. 

![linux-ping](https://user-images.githubusercontent.com/61421800/115472076-0fe3f300-a207-11eb-87e0-b027df1cae9d.PNG)

## Managing Windows machines with ansible
For windows make sure OpenSSH is running on the machines for dc01 and dc02 it was not enabled, to enable the service, run the commands:
```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
```
Next set the powershell to be the default shell for SSH
```
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```
Next ssh from mgmt02 to all the windows machines and accept the ssh key, use the following syntax 
```
ssh user@domain@computer
```
Update the inventory file again, and now ansible commands can be sent to all the windows machines.

![windows-ping](https://user-images.githubusercontent.com/61421800/115473120-21c69580-a209-11eb-9fd1-9c6aabfe1bd1.PNG)

## Redundant DHCP
To set up redundant DHCP across 2 linux servers, first install the DHCP server with the following:
```
yum install dhcp
```
After installation, the configuration file will be viewable at:
```
/etc/dhcp/dhcpd.conf
```
Populate it with the proper configuration data to set up the service. Since our configuration calls for 2 servers hosting the service redundantly, this setup needs to tell the server both about how we want to assign addresses, and also the fact that there's another server giving IP addresses, so they don't conflict with each other. 
<br>Our setup looks like the following:
<br>DHCP01:

![dhcp-1](https://i.ibb.co/LxgppJf/dhcpd-1.jpg)
<br>and our DHCP02:
<br>
![dhcp-2](https://i.ibb.co/syyt8Cg/dhcpd-2.jpg)
<br>
<br>After setting the configuration, make sure to allow the proper ports on both servers:
```
sudo firewall-cmd --add-service=dhcp --permanent
sudo firewall-cmd --add-port=647/udp --permanent
sudo firewall-cmd --reload
```
This allows both the DHCP service to communicate, as well as the two servers to communicate with each other over UDP port 647. 
<br>At this point, both servers should be working to provide IP addresses without conflict, and either one can be turned off and still function completely independently. 
