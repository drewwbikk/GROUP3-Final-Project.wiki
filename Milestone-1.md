## Routing, settings up redundant ADDS, and joining users to domain

### machines setup

| hostname  | ip address and submask | gateway   |    dns  server | domain     |
| ----------| -----------------------| --------  | ---------------| -------    |
| fw   | 172.16.1.2/24         | 10.0.17.12| 8.8.8.8   |N/A|
| mgmt01-group3     | 172.16.1.14/24 | 172.16.1.2| 172.16.1.12    |group3.local|
| dc01-group3     | 172.16.1.12/24   | 172.16.1.2| 127.0.0.1    |group3.local|
| dc02-group3     | 172.16.1.13/24   | 172.16.1.2| 172.16.1.12    |group3.local|
| wks01-group3     |   | 172.16.1.2| 172.16.1.12    |group3.local|
| wks02-group3    |   | 172.16.1.2| 172.16.1.12    |group3.local|

## Routing
First the firewall needs to be setup. We made sure the first Network adapter is connected to the WAN, while the second network adapter is connected to the LAN. Next on fw-final, we set em0 to be connected to the WAN interface, while em1 to be connected to the LAN interface. Next, the interface ip's were set. The WAN ip was set to `10.0.17.12/24` and the LAN ip was set to `172.16.1.2/24`

![interfaces](https://user-images.githubusercontent.com/61421800/114427726-5ee7b380-9b89-11eb-90ff-0ffd9ff8a1fe.PNG)

the primary dns was set as `8.8.8.8`, and to test outside connectivity, we pinged champlain.edu, and all the packets were transmitted, meaning any of the devices connected to the firewall, will have internet connection.

![firewall-ping](https://user-images.githubusercontent.com/61421800/114434725-54311c80-9b91-11eb-835f-d60c9aebe3ed.PNG)
  
## Setting up redundant ADDS

To setup redundant ADDS, setup 2 domain controllers. First, dc1 was setup and configured with `sconfig`, and were set to match the screenshot below.
![dc1-sconfig-network](https://user-images.githubusercontent.com/61421800/114435420-20a2c200-9b92-11eb-8d56-5d25f78a46b2.PNG)

After the network was setup, the hostname was changed to be set as `DC01-GROUP3`. Next ADDS is installed on dc1 via a powershell terminal. The following command is ran

```
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```

Next to create the group3.local domain, the following command is ran
```
Install-ADDSForest -DomainName group3.local
```

After dc1, needs to be reset to save the changes. Now on mgmt01 after it is properly networked it needs to be joined to the group3.local domain. To do this go to the control panel-> System and Security -> System -> Computer name, domain, and workgroup and changed it from workgroup to member of domain group3. On server manager, install the AD DS and AD LDS Tools, DHCP Server Tools, DNS Server Tools, and the File Service Tools features to mgmt01. At this point add dc01 as a managed server.   
 
![mgmt01-roles-and-features](https://user-images.githubusercontent.com/61421800/114440046-abd28680-9b97-11eb-8a23-b42e393a06e6.PNG)

A named domain admin and domain user were also created around this point.

![domain-users](https://user-images.githubusercontent.com/61421800/114440532-3f0bbc00-9b98-11eb-9ed0-1631658f63c0.PNG)

At this point dc01 is all setup, and now dc02 can be configured. Again sconfig was used to set the ip address and hostname, and was joined to the group3.local domain. On mgm01, dc02 was added as a managed server. The following roles and features were installed to dc02. 

![dc2-install](https://user-images.githubusercontent.com/61421800/114441542-85ade600-9b99-11eb-91de-b9396fb4932a.PNG)

After all the tools and featured were installed, the computer was promoted as a domain controller, and was added to an existing domain. 
  

## Joining wks1 and wks2 to the domain


