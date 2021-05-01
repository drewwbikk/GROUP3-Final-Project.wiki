## Networking

| Hostname        | IP & Subnet    | Gateway    | DNS Server      | Domain       |
| --------------- | -------------- | ---------- | --------------- | -----------  |
| util-group3   | 172.16.1.15/24| 172.16.1.2 | 172.16.1.12, 13 | group3.local |


Util-group is a centos7 machine, it is joined to the group3.local domain. Util also managed by mgmt02 and had a package installed with ansible. Nmtui was used to configure the hostname, and networking information. So that the network information follows the [table](https://github.com/drewwbikk/GROUP3-Final-Project/wiki/util-group3#networking) above.   

![util-ip-a](https://user-images.githubusercontent.com/61421800/116765855-57cbfc80-a9f5-11eb-8387-1dffcfdc51ba.PNG)

To join util to the machine to the domain some packages need to be installed with the following command
```
sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd
```
After, the following syntax is used to join the domain
```
realm join --user=your-domain-admin-username@YOURDOMAIN.LOCAL yourdomain.local
```
For our domain the following command was run
```
realm join --group3-adm@GROUP3.LOCAL group3.local# 
```


To verify the machine is joined to the domain, run the following command 
```
realm list
```
This is what the output should look like.

![util-realm-list](https://user-images.githubusercontent.com/61421800/116765976-11c36880-a9f6-11eb-9de6-4fd7dfe51d91.PNG)

When logging into, a domain user can be logged into login as shown in the screenshot below. 

![util-domain-login](https://user-images.githubusercontent.com/61421800/116766048-64048980-a9f6-11eb-9567-37449fd5ff01.PNG)

## Sudoers file

Besides networking, util had its sudoers edited with visudo so that the windows domain user has sudo user privileges. The configuration file can be viewed [here](https://github.com/drewwbikk/GROUP3-Final-Project/blob/main/util/sudoers)

![util-sudoers](https://user-images.githubusercontent.com/61421800/116766508-e2622b00-a9f8-11eb-8a2c-0ff21b14077c.PNG)



