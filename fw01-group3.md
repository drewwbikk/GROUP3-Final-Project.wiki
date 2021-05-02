## Networking

| Hostname        | WAN           | LAN           | DNS Server  | Domain       |
| --------------- | ------------- | ------------- | ----------- | -----------  |
| fw01-group3     | 10.0.17.12/24 | 172.16.1.2/24 | 8.8.8.8     | group3.local |

### Configure pfsense on fw01

Configuring pfsense starts on fw01's command line.
* Assign WAN & LAN ports
* Assign WAN & LAN IP addresses
   * Be sure to also assign WAN gateway IP address

![interfaces](https://user-images.githubusercontent.com/70914096/116764071-c311d080-a9ed-11eb-86f1-0e1fce9ee0c4.png)

Configuration can then move to the GUI-Based web interface.
* Default credentials are admin/pfsense
* Reset the admin password
* Set the system hostname
* Set primary DNS (8.8.8.8 is Google's DNS and a good choice)