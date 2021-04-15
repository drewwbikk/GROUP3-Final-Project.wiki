## Demo video

The following video shows:

* insert

Video demonstration viewable soon

link to [RVTM](https://github.com/drewwbikk/GROUP3-Final-Project/wiki/RVTM) table

### Network Table

| Hostname        | IP & Subnet    | Gateway    | DNS Server  | Domain       |
| --------------- | -------------- | ---------- | ----------- | -----------  |
| fw01-group3     | 172.16.1.2/24  | 10.0.17.12 | 8.8.8.8     | N/A          |
| mgmt01-group3   | 172.16.1.14/24 | 172.16.1.2 | 172.16.1.12 | group3.local |
| dc01-group3     | 172.16.1.12/24 | 172.16.1.2 | 127.0.0.1   | group3.local |
| dc02-group3     | 172.16.1.13/24 | 172.16.1.2 | 127.0.0.1   | group3.local |
| wks01-group3    | 172.16.1.98/24 | 172.16.1.2 | 172.16.1.12 | group3.local |
| wks02-group3    | 172.16.1.99/24 | 172.16.1.2 | 172.16.1.12 | group3.local |

### Joining a Linux Server to a Windows Active Directory Domain

Use the following command to install the packages needed: 

`sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`

Use the following command to join the linux server to the domain:

`realm join --user=your-domain-admin-username@YOURDOMAIN.LOCAL yourdomain.local`

Be sure to make the domain capital letters in order to help realm discover the domain correctly.

Use the following command to check if the domain join was a success. If it is, you will see your domain's details in the output:

`realm list`