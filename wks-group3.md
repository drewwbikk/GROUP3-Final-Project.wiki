## Networking

| Hostname        | IP & Subnet            | Gateway    | DNS Server      | Domain       |
| --------------- | ---------------------- | ---------- | --------------- | -----------  |
| wks01-group3    | DHCP - 172.16.1.100/24 | 172.16.1.2 | 172.16.1.12, 13 | group3.local |
| wks02-group3    | DHCP - 172.16.1.101/24 | 172.16.1.2 | 172.16.1.12, 13 | group3.local |

If DHCP is set up already, run `ipconfig /renew` from command prompt. This will prompt the system to obtain a new IP address. 

Otherwise, set the IPv4 address in the Adapter properties until DHCP is configured.

With DHCP, network configuration should look similar to the screenshot below:

![ipconfig](https://user-images.githubusercontent.com/70914096/116764202-5945f680-a9ee-11eb-80f2-432b3cc03c49.png)

## Joining Workstations to the Domain

In the Control Panel, navigate to System and Security -> System. Under Computer name, domain, and workgroup settings, click Change settings. 

Click "Change" next to the option to rename the computer or change its domain. Set the hostname and domain; see screenshot below for reference:

![hostname and domain](https://user-images.githubusercontent.com/70914096/116764282-a0cc8280-a9ee-11eb-809b-677fea44a4e4.png)

Enter Domain Administrator credentials, and the computer will then join to the domain. A restart is required at this point. Once the computer restarts, you can now login with named domain accounts. 