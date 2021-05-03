## Networking

| Hostname        | IP & Subnet    | Gateway    | DNS Server      | Domain       |
| --------------- | -------------- | ---------- | --------------- | -----------  |
| mgmt01-group3   | 172.16.1.14/24 | 172.16.1.2 | 172.16.1.12, 13 | group3.local |

MGMT01 is simply another Windows Server machine with the Windows Desktop Experience installed. The main utility of this server is to provide a GUI interface for managing the two Domain Controllers, along with anything else running Windows server on the network. This allows for some easy yet advanced configuration of the servers to edit settings as necessary for the domain. 

![sys-info](https://user-images.githubusercontent.com/56008378/116836730-ac0de280-ab95-11eb-907f-6fd9b69c5a71.png)

This system is simply joined to the domain, but then manages the other servers without a GUI interface. 

![server-manager](https://user-images.githubusercontent.com/56008378/116835928-aa8eeb00-ab92-11eb-995d-37b1df6d0528.png)