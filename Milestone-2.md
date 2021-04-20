## Demo video

The following video shows:

* Redundant Linux DHCP works
* Ansible Controller and nodes are configured
* Util is domain joined
* MGMT02 configured

Video demonstration viewable soon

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