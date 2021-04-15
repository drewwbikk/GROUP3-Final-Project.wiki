## Demo video

The following video shows:

* Redundant Linux DHCP works
* Ansible Controller and nodes are configured
* Util is domain joined
* MGMT02 configured

Video demonstration viewable soon

Link to [RVTM](https://github.com/drewwbikk/GROUP3-Final-Project/wiki/RVTM) table

### Network Table

| Hostname        | IP & Subnet    | Gateway    | DNS Server  | Domain       |
| --------------- | -------------- | ---------- | ----------- | -----------  |
| dhcp01-group3   | 172.16.1.10/24 | 172.16.1.2 | 172.16.1.12 | group3.local |
| dhcp02-group3   | 172.16.1.11/24 | 172.16.1.2 | 172.16.1.12 | group3.local |
| mgmt02-group3   | 172.16.1.151/24 | 172.16.1.2 | 172.16.1.12 | group3.local |
| util-group3     | 172.16.1.15/24 | 172.16.1.2 | 172.16.1.12 | group3.local |
| wks01-group3    | DHCP           |            |             |              |
| wks02-group3    | DHCP           |            |             |              |

## Joining a Linux Server to a Windows Active Directory Domain

Use the following command to install the packages needed: 

`sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`

Use the following command to join the linux server to the domain:

`realm join --user=your-domain-admin-username@YOURDOMAIN.LOCAL yourdomain.local`

Be sure to make the domain capital letters in order to help realm discover the domain correctly.

Use the following command to check if the domain join was a success. If it is, you will see your domain's details in the output:

`realm list`