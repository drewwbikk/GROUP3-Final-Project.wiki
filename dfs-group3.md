## Networking

For these machines, free IP addresses outside of the DHCP range were chosen. 

DFS01       172.16.1.98
DFS02       172.16.1.99

To change network settings, use the `sconfig` command.

After configuration, network settings should look similar to the screenshot below:

![net config](https://user-images.githubusercontent.com/70914096/116764647-bee6b280-a9ef-11eb-91ff-110892f549af.png)

## Joining dfs servers to Windows Domain

Using `sconfig`, select option 1 to join the server to the Domain. Enter the domain name and credentials for a Domain Admin, as shown below. 

![image](https://user-images.githubusercontent.com/70914096/116765034-47198780-a9f1-11eb-9349-f295c9094af7.png)

It will then prompt asking if you want to change the hostname, do this now. It will save you a restart. 

After the machine restarts, it is joined to the domain and can be controlled via [[mgmt01-group3]].