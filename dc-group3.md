## Networking

| Hostname      | IP & Subnet    | Gateway    | DNS Server | Domain       |
| ------------- | -------------- | ---------- | ---------- | -----------  |
| dc01-group3   | 172.16.1.12/24 | 172.16.1.2 | 172.16.1.2 | group3.local |
| dc02-group3   | 172.16.1.13/24 | 172.16.1.2 | 172.16.1.2 | group3.local |

To change network settings, use the `sconfig` command.

The settings on both DC machines are nearly identical, except for the hostname and ip addresses. 
![sconfig](https://user-images.githubusercontent.com/56008378/116835838-348a8400-ab92-11eb-88b7-e3ea753f31dc.png)
![network-config](https://user-images.githubusercontent.com/56008378/116835839-348a8400-ab92-11eb-9c17-40168c4a051c.png)

After editing the configurations directly on the machines themselves, the rest of the process can be handled from Server Manager on another Windows Server machine with the Windows Desktop Experience installed. 
![server-manager](https://user-images.githubusercontent.com/56008378/116835928-aa8eeb00-ab92-11eb-995d-37b1df6d0528.png)

From here, you simply add the Active Directory Domain Services role to each, and go through the configuration process. During this, you need to also promote each one to a domain controller so they both can manage the domain, redundantly. 