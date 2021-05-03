## Networking

| Hostname      | IP & Subnet    | Gateway    | DNS Server | Domain       |
| ------------- | -------------- | ---------- | ---------- | -----------  |
| dc01-group3   | 172.16.1.12/24 | 172.16.1.2 | 172.16.1.2 | group3.local |
| dc02-group3   | 172.16.1.13/24 | 172.16.1.2 | 172.16.1.2 | group3.local |

To change network settings, use the `sconfig` command.

The settings on both DC machines are nearly identical, except for the hostname and ip addresses. 
![sconfig](https://user-images.githubusercontent.com/56008378/116835838-348a8400-ab92-11eb-88b7-e3ea753f31dc.png)
![network-config](https://user-images.githubusercontent.com/56008378/116835839-348a8400-ab92-11eb-9c17-40168c4a051c.png)