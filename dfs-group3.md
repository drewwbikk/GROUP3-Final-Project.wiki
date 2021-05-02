## Networking

| Hostname        | IP & Subnet    | Gateway    | DNS Server      | Domain       |
| --------------- | -------------- | ---------- | --------------- | -----------  |
| dfs01-group3    | 172.16.1.98/24 | 172.16.1.2 | 172.16.1.12, 13 | group3.local |
| dfs02-group3    | 172.16.1.99/24 | 172.16.1.2 | 172.16.1.12, 13 | group3.local |

For these machines, free IP addresses outside of the DHCP range were chosen. 

DFS01       172.16.1.98
DFS02       172.16.1.99

To change network settings, use the `sconfig` command.

After configuration, network settings should look similar to the screenshot below:

![net config](https://user-images.githubusercontent.com/70914096/116764647-bee6b280-a9ef-11eb-91ff-110892f549af.png)

Note: Be sure to set Windows Update Settings to Manual, to avoid random restarts and excess load on the server.

## Joining dfs servers to Windows Domain

Using `sconfig`, select option 1 to join the server to the Domain. Enter the domain name and credentials for a Domain Admin, as shown below. 

![image](https://user-images.githubusercontent.com/70914096/116765034-47198780-a9f1-11eb-9349-f295c9094af7.png)

It will then prompt asking if you want to change the hostname, do this now. It will save you a restart. 

After the machine restarts, it is joined to the domain and can be controlled via [[mgmt01-group3]].

## Creating a DFS share

Install the File Server role on dfs01 and dfs02.

Via Computer Management on dfs01, create a new Share named ‘dfs01’ with a folder path of C:\dfs01 which allows Admins full access & others read-only access.

![new share](https://user-images.githubusercontent.com/70914096/116173198-27751d00-a6da-11eb-9a8b-3d2dbc04cbf4.png)

Do the same on dfs02, changing the server and path names where appropriate.

Install DFS Management Tools feature as a Remote Server Administration Tool for File Services on mgmt01. 

Add the DFS Namespace and DFS Replication server roles for File and Storage Services on mgmt01. 

Add DFS Replication server role to both dfs01 and dfs02. Open the DFS Management Console under File & Storage Services on mgmt01.

Create a new DFS Namespace on mgmt01, making it a namespace server.

Name the namespace “dfsshare”, editing the share permissions to allow all users read & write to a local path of C:\DFSRoots\dfshare for a domain-based namespace.

![namespace](https://user-images.githubusercontent.com/70914096/116173433-93f01c00-a6da-11eb-8ff0-a3b100e6f183.png)

Select a domain-based namespace to create. When finished, your domain-based DFS Namespace should look like the following:

![namespace server](https://user-images.githubusercontent.com/70914096/116173555-cf8ae600-a6da-11eb-8509-52d4413d2a65.png)