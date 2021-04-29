## Demo video

The following video shows:

*
*
* 

Video demonstration viewable [here](https://drive.google.com/file/d/1phaKZGeLxdt7DvOYMOt8hESE8RsLuZKR/view?usp=sharing).

Link to [RVTM](https://github.com/drewwbikk/GROUP3-Final-Project/wiki/RVTM) table

### Network Table

| Hostname        | IP & Subnet    | Gateway    | DNS Server      | Domain       |
| --------------- | -------------- | ---------- | --------------- | -----------  |
| dhcp01-group3   | 172.16.1.10/24 | 172.16.1.2 | 172.16.1.12, 13 | group3.local |
| dhcp02-group3   | 172.16.1.11/24 | 172.16.1.2 | 172.16.1.12, 13 | group3.local |
| mgmt02-group3   | 172.16.1.151/24| 172.16.1.2 | 172.16.1.12, 13 | group3.local |
| docker-group3   | 172.16.1.5/24  | 172.16.1.2 | 172.16.1.12, 13 | group3.local |
| util-group3     | 172.16.1.15/24 | 172.16.1.2 | 172.16.1.12, 13 | group3.local |
| dfs01-group3    | 172.16.1.98/24 | 172.16.1.2 | 172.16.1.12, 13 | group3.local |
| dfs02-group3    | 172.16.1.99/24 | 172.16.1.2 | 172.16.1.12, 13 | group3.local |
| wks01-group3    | DHCP           |            |                 |              |
| wks02-group3    | DHCP           |            |                 |              |


## Using Ansible to install yum packages and apt-get packages
Using an ansible playbook it is very simple to install yum packages on centos machines and apt-get packages on ubuntu machines. The [inventory.txt](https://github.com/drewwbikk/GROUP3-Final-Project/blob/main/mgmt02/ansible/updated-inventory.txt) was updated so that the ubuntu machines and centos machines are in their own separate group. 

![updated-inventory](https://user-images.githubusercontent.com/61421800/115905947-d98bbb00-a434-11eb-8002-7fa20247369e.PNG)

Next an ansible playbook was created. Below is a screenshot of the file. [Here](https://github.com/drewwbikk/GROUP3-Final-Project/blob/main/mgmt02/ansible/roles/install_packages.yml) is a link to the file syntax as well. 

![install_packages](https://user-images.githubusercontent.com/61421800/116141205-5f626d00-a6a6-11eb-9705-f3824121233c.PNG)

Before running the playbook, run the commands

```
eval $(ssh-agent)
ssh-add -t 14400
```
Next run the ansible command below, note the -K flag, also the user deployer was used again, which is a user created on all the linux machines.  The playbook was also placed in a folder called roles as well. When prompted for BECOME password enter deployer's password
```
ansible-playbook -i inventory.txt roles/install_packages.yml -u deployer -K
```

![ansible-install-packages](https://user-images.githubusercontent.com/61421800/116141125-43f76200-a6a6-11eb-9724-001c6d8b8bc4.PNG)


## Using Ansible to create Windows domain user
Adding a windows domain user with ansible is easy with the `community.windows.win_domain_user` plugin. This plugin is not installed by default. To install run the following command 

```
ansible-galaxy collection install community.windows
```

Next the playbook can be created to look like the screenshot below. Notice that for the password field, this is in plain-text. [Here](https://github.com/drewwbikk/GROUP3-Final-Project/blob/main/mgmt02/ansible/roles/create_windows_domain_user.yml) is a link to the playbook as well.

![create-windows-user](https://user-images.githubusercontent.com/61421800/116138616-080ecd80-a6a3-11eb-9135-6b285a7ff23d.PNG)

Before running the playbook run the commands
```
eval $(ssh-agent)
ssh-add -t 14400
```
Now the playbook can be run with the command
```
ansible-playbook -i inventory.txt roles/create_windows_domain_user.yml --ask-pass
```
![create-windows-user-run](https://user-images.githubusercontent.com/61421800/116139483-0c87b600-a6a4-11eb-91ba-81ceb7ff3188.PNG)

## Using Ansible to create Linux user which can be a SSH user or one with a password

Creating a linux user which can log in with a ssh key or a password requires for one package and one asnible collection to be installed. Run the following commands to install both.

```
ansible-galaxy install ansible.posix
sudo apt-get install -y whois
```
Next create the playbook file, so it looks similar to the screenshot below, but do not copy the password. 

![create_linux_user-syntax](https://user-images.githubusercontent.com/61421800/116488470-7351ce80-a860-11eb-9764-127baf4ce163.PNG)

For setting a password for a linux account it is not as simple as in a windows account as it can't be in plain text. Instead the password provided must be the hashed password. To do this use mkpasswd which needs to be installed to mgmt02 with the command

Then run the command below, and it will bring a prompt to enter the password for the account. Then it will append the encrypted password to the yml file, so it saves typing out every letter of the encrypted password.
```
mkpasswd --method=sha-512 >> roles/create_linux_users.yml
```

Now the playbook is ready, run the following command, notice the -K flag, this is important. Enter the password for the user deployer.

```
ansible-playbook -i inventory.txt roles/create_linux_users.yml -u deployer -K
```
![create_linux_user-run](https://user-images.githubusercontent.com/61421800/116488467-72b93800-a860-11eb-96fc-738440676619.PNG)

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

## Creating Domain Group Policy that moves wks01 and wks02 profiles to a DFS share

In DFS Management on mgmt01, create a new folder names R_Profiles.

Add dfs01 and dfs02 as Folder Targets, and create the replication group to sync them when prompted. 

Make the primary member dfs01 and select Full-Mesh.

help

## Creating Domain Group Policy to set a corporate wallpaper

pass

## Creating Domain Group Policy to allow RDP between wks01 and wks02

pass

## Creating Domain Security Group for Linux Sudo

Create the security group and add users you want to be linux admins. 

To add the linux-admins to the sudoers group in linux: add the following line to the sudoers file: 

```
%DOMAIN.NAME\\linux-admins ALL=(ALL) ALL
```

![sudoers](https://user-images.githubusercontent.com/70914096/116325115-6913cf80-a78f-11eb-9149-022ad24851b6.png)