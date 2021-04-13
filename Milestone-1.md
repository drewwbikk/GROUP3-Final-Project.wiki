## Demo video

The following video shows:

* Working routing, so all the machines setup have connectivity to each other, as well as connection to the outside. 
* wks01 and wks02 joined to domain
* Redundant ADDS, allowing for either domain controllers to go offline, but still allow ad, wks01, wks01, and mgmt01 to function.
* mgmt01, dc1, dc2, wks1, wks2 represented in active directory infrastructure.

link to [RVTM](https://github.com/drewwbikk/GROUP3-Final-Project/wiki/RVTM) table

## Routing & AD DS

### Network Table

| Hostname        | IP & Subnet    | Gateway    | DNS Server  | Domain       |
| --------------- | -------------- | ---------- | ----------- | -----------  |
| fw01-group3     | 172.16.1.2/24  | 10.0.17.12 | 8.8.8.8     | N/A          |
| mgmt01-group3   | 172.16.1.14/24 | 172.16.1.2 | 172.16.1.12 | group3.local |
| dc01-group3     | 172.16.1.12/24 | 172.16.1.2 | 127.0.0.1   | group3.local |
| dc02-group3     | 172.16.1.13/24 | 172.16.1.2 | 172.16.1.12 | group3.local |
| wks01-group3    | 172.16.1.98/24 | 172.16.1.2 | 172.16.1.12 | group3.local |
| wks02-group3    | 172.16.1.99/24 | 172.16.1.2 | 172.16.1.12 | group3.local |

## Routing

First the firewall needs to be setup. We made sure the first Network Adapter is connected to the WAN, while the second Network Adapter is connected to the LAN. Next on fw01, we set em0 to be connected to the WAN interface, while em1 to be connected to the LAN interface. Next, the interface IP addressess were set. The WAN IP was set to `10.0.17.12/24` and the LAN IP was set to `172.16.1.2/24`.

![interfaces](https://user-images.githubusercontent.com/61421800/114427726-5ee7b380-9b89-11eb-90ff-0ffd9ff8a1fe.PNG)

the primary DNS was set as `8.8.8.8`, and to test outside connectivity, we pinged champlain.edu, and all the packets were transmitted, meaning any of the devices connected to the firewall, will have internet connection.

![firewall-ping](https://user-images.githubusercontent.com/61421800/114434725-54311c80-9b91-11eb-835f-d60c9aebe3ed.PNG)

Following this configuration, use a networked machine with access to a web browser and browse to the default gateway (172.16.1.2). Login using `admin/pfsense`, and follow the general setup. Be sure to change the default credentials and hostname to fw01, and change the domain to group3.local. Then, under the WAN interface, be sure the following option is **unchecked**:

![fwsetup](https://user-images.githubusercontent.com/70914096/114470491-fc100f80-9bbc-11eb-9c67-940d76f78c96.png)
  
## Redundant AD DS Setup

To setup redundant ADDS, setup 2 domain controllers. First, dc1 was setup and configured with `sconfig`, and were set to match the screenshot below.

![dc1-sconfig-network](https://user-images.githubusercontent.com/61421800/114435420-20a2c200-9b92-11eb-8d56-5d25f78a46b2.PNG)

After the network was setup, the hostname was changed to be set as `DC01-GROUP3`. Next ADDS is installed on dc1 via a powershell terminal. The following command is ran

```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```

Next to create the group3.local domain, the following command is ran

```powershell
Install-ADDSForest -DomainName group3.local
```

dc01 must be restarted to save changes. Now on mgmt01, after it is properly networked it needs to be joined to the `group3.local` domain. To do this go to the control panel, navigate to System and Security -> System -> Computer name, domain and workgroup settings and changed it from workgroup to member of domain `group3.local`. On Server Manager, install the AD DS and AD LDS Tools, DHCP Server Tools, DNS Server Tools, and the File Service Tools features to mgmt01. At this point add dc01 as a managed server.   
 
![mgmt01-roles-and-features](https://user-images.githubusercontent.com/61421800/114440046-abd28680-9b97-11eb-8a23-b42e393a06e6.PNG)

A named domain admin and domain user also must be created:

![domain-users](https://user-images.githubusercontent.com/61421800/114440532-3f0bbc00-9b98-11eb-9ed0-1631658f63c0.PNG)

At this point dc01 is all setup, and now dc02 can be configured. Again, `sconfig` was used to set the IP address and hostname, and was joined to the group3.local domain. On mgm01, dc02 was added as a managed server. The following roles and features were installed to dc02:

![dc2-install](https://user-images.githubusercontent.com/61421800/114441542-85ade600-9b99-11eb-91de-b9396fb4932a.PNG)

After all the tools and featured were installed, the computer was promoted as a domain controller, and was added to the existing domain. 

On dc02 the dns forwarder needs to set from dc01 to the firewall as shown in the screenshot below.

![dc2-forwarding-to-dc1-3](https://user-images.githubusercontent.com/61421800/114481492-a7778f00-9bd2-11eb-9cf0-f66bd05a9b3e.PNG)

![dc2-forwarding-to-dc1](https://user-images.githubusercontent.com/61421800/114481491-a7778f00-9bd2-11eb-9f56-e71d187ade17.PNG)
## Joining wks01 & wks02 to the Domain

Joining wks01 and wks02 to the domain is similar to mgmt01. Set a temporary IP address to grant network access before DHCP is set up. The following is the configuration of wks01, and any following wks machines should be modeled after this, until DHCP is set. Then, routing will be set to use DHCP to obtain its IP address.

![network](https://user-images.githubusercontent.com/70914096/114473601-9161d280-9bc2-11eb-915d-1e0d6f414501.png)

Then, navigate to the Control Panel. Then, navigate through System and Security -> System -> Computer name, domain and workgroup settings. Click on Change settings, and change the hostname and add the wks to the group3.local domain by entering Domain Admin credentials. To save these changes, the machine must be restarted.

Once the machine restarts, you should be able to log in through the domain. 

