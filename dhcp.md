## Networking

| Hostname        | IP & Subnet    | Gateway    | DNS Server      | Domain       |
| --------------- | -------------- | ---------- | --------------- | -----------  |
| dhcp01-group3   | 172.16.1.10/24| 172.16.1.2 | 172.16.1.12, 13 | group3.local |
| dhcp02-group3   | 172.16.1.11/24| 172.16.1.2 | 172.16.1.12, 13 | group3.local |

## Configuration files

| machine       |  file location | 
| ------------- | ---------------- | 
| dhcp01-group3 | [/etc/dhcp/dhcpd.conf](https://github.com/drewwbikk/GROUP3-Final-Project/blob/main/dhcp01/dhcpd.conf)|
| dhcp02-group3 | [/etc/dhcp/dhcpd.conf](https://github.com/drewwbikk/GROUP3-Final-Project/blob/main/dhcp02/dhcpd.conf)| 


There are two centos7 machines which are used to run the dhcp service, and since there are two machines present, this allows for redundant dhcp. So that if one of the dhcp servers goes offline, the other dhcp server will still give out ip addresses. First both the dhcp machines had their network settings configured using `nmtui` so that they reflect the settings in the [networking](https://github.com/drewwbikk/GROUP3-Final-Project/wiki/dhcp01-group3#networking) table above. 

Next dhcp was installed with the command 
```
yum install dhcp
```
Then the configuration files where edited accordingly. On dhcp01 the file looks the following screenshot. The configuration file is also located [here](https://github.com/drewwbikk/GROUP3-Final-Project/blob/main/dhcp02/dhcpd.conf)

![dhcp-1](https://i.ibb.co/LxgppJf/dhcpd-1.jpg)

Then on dhcp02, the configuration file looks like the following screenshot. The configuration file is also located [here](https://github.com/drewwbikk/GROUP3-Final-Project/blob/main/dhcp01/dhcpd.conf))

![dhcp-2](https://i.ibb.co/syyt8Cg/dhcpd-2.jpg)

dhcp is configured, but the firewall rules need to be updated and allow dhcp through as well as UDP port 647 

```
sudo firewall-cmd --add-service=dhcp --permanent
sudo firewall-cmd --add-port=647/udp --permanent
sudo firewall-cmd --reload
```
