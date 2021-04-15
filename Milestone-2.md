## Joining a Linux Server to a Windows Active Directory Domain

Use the following command to install the packages needed: 

`sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`

Use the following command to join the linux server to the domain:

`realm join --user=your-domain-admin-username@YOURDOMAIN.LOCAL yourdomain.local`

Be sure to make the domain capital letters in order to help realm discover the domain correctly.

Use the following command to check if the domain join was a success. If it is, you will see your domain's details in the output:

`realm list`