## Demo videos

The following videos show:

* [Application deployed in util with ansible](https://drive.google.com/file/d/1fw4TtdrPt82_CtGGprIKqf5PD4EECtjk/view)
* [AD security group called linux-admins which can sudo in one Linux systems](https://drive.google.com/file/d/1xOlnmCK4dLvCRhLJWTEa8OkspuUTY98Q/view?t=10s)
* [Docker running an application](https://drive.google.com/file/d/1s5Qq5QICdni6k6u5m8axZbhl8E-wIRSv/view)
* [Domain policy to allow remote desktop between wks01 and wks02](https://drive.google.com/file/d/1xOlnmCK4dLvCRhLJWTEa8OkspuUTY98Q/view?t=3m29s)
* [Domain policy which applies a corporate wallpaper to wks01, wks02, and mgmt01](https://drive.google.com/file/d/1xOlnmCK4dLvCRhLJWTEa8OkspuUTY98Q/view?t=2m26s)
* [Domain policy which moves wks01 and wks02 users' home directories to DFS share](https://drive.google.com/file/d/1xOlnmCK4dLvCRhLJWTEa8OkspuUTY98Q/view?t=5m28s)
* [Ansible installing apt and yum packages to Linux machines](https://drive.google.com/file/d/1uySjkB0ZRao4m_x3zdoY3PESyzxSyL29/view)
* [Ansible creating local Linux users with passwords](https://drive.google.com/file/d/1y5TMLmHO5Irv8B4ILcYPF6k0tQpp4Ag_/view)
* [Ansible creating a windows domain user](https://drive.google.com/file/d/1uySjkB0ZRao4m_x3zdoY3PESyzxSyL29/view)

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

## Using Ansible to create Linux user with a password

Creating a linux user which can log in with a password requires for one package and one ansible collection to be installed. Run the following commands to install both.

```
ansible-galaxy install ansible.posix
sudo apt-get install -y whois
```
Next create the playbook file, so it looks similar to the screenshot below, but do not copy the password. [Here](https://github.com/drewwbikk/GROUP3-Final-Project/blob/main/mgmt02/ansible/roles/create_linux_users.yml) is a link to the playbook

![create_linux_user-syntax](https://user-images.githubusercontent.com/61421800/116788679-fea5ac80-aa78-11eb-9fd6-bb2c35157923.PNG)

For setting a password for a linux account it is not as simple as in a windows account as it can't be in plain text. Instead the password provided must be the hashed password. To do this use mkpasswd which needs to be installed to mgmt02 with the command

Then run the command below, and it will bring a prompt to enter the password for the account. Then it will append the encrypted password to the yml file, so it saves typing out every letter of the encrypted password.
```
mkpasswd --method=sha-512 >> roles/create_linux_users.yml
```

Now the playbook is ready, run the following command, notice the -K flag, this is important. Enter the password for the user deployer.

```
ansible-playbook -i inventory.txt roles/create_linux_users.yml -u deployer -K
```

![create_linux_user-run](https://user-images.githubusercontent.com/61421800/116788958-758f7500-aa7a-11eb-8b05-db0c277fe48a.PNG)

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

In DFS Management on mgmt01, create a new namespace called "Users"

Inside the namespace, create a "Users" folder, and add dfs01 and dfs02 as Folder Targets, and then create the replication group to sync them when prompted. 

On the primary replication member, edit the share permissions to match the screenshot below:

![share permissions](https://user-images.githubusercontent.com/70914096/116751411-fb0b1a80-a9d1-11eb-8e2a-32e479ccc891.png)

Now, create the Organizational Unit that will contain the Users and Computers you want to sync profiles on.

Select all users in the OU, and right-click, select Properties. In the Profile tab, set the profile path to: \\domain.name\users\users\%username%, as well as connect the Home folder to the same path, mapping a drive. 

![paths](https://user-images.githubusercontent.com/70914096/116751771-85ec1500-a9d2-11eb-8802-a73dce33d113.png)

Now, it's time to create the Group Policy Object. In the OU you created, create a Global Security group called "Folder Redirection Users" and add all users that will have roaming profiles as members. 

In Group Policy Management, create a new GPO and link it to your new OU, called "Folder Redirection Settings." In Security Filtering, add the Folder Redirection Users security group you created. It should look similar to this:

![gpo](https://user-images.githubusercontent.com/70914096/116752083-f85cf500-a9d2-11eb-85fa-891946fdee22.png)

Now, in the Delegation tab, ensure that Domain Computers and Authenticated users can read the GPO. 

Right-click the GPO, and edit it. Navigate to User Configuration -> Policies -> Windows Settings -> Folder Redirection.

Right-click on Documents, select Properties, and match the settings to the screenshot below:

![documents](https://user-images.githubusercontent.com/70914096/116752376-7c16e180-a9d3-11eb-995b-0c97f09412fd.png)

For Pictures, Music, and Videos, match the settings to the screenshot below:

![other items](https://user-images.githubusercontent.com/70914096/116752460-9bae0a00-a9d3-11eb-8445-6f92dc744c2f.png)

For all other items, match the settings to the screenshot below:

![other items 2](https://user-images.githubusercontent.com/70914096/116752716-fe070a80-a9d3-11eb-8c31-5ff1d6118bb8.png)

Once complete, log into one of the workstations, and files will start to be synced. Also, you will see a mapped user drive containing all of the user's files.

![mapped drive](https://user-images.githubusercontent.com/70914096/116752924-4c1c0e00-a9d4-11eb-9185-3e80bb97b333.png)

## Creating Domain Group Policy to set a corporate wallpaper

On mgmt01's Server Manager, navigate to Tools -> Group Policy Management. 

Right-click on the domain, and select "Create a GPO in this domain, and Link it here..." 

Name the GPO `desktop-wallpaper`. Then, under Security Filtering, remove all and add "Domain Users."

In the Delegation tab, click "Advanced" and add ensure that Read and Apply Group policy is checked "Allow" for Domain Users. For Domain Computers, ensure that Read is checked "Allow," and Apply Group Policy is checked "Deny."

Right-click on the GPO and Edit it. Navigate to User Configuration -> Policies -> Administrative Templates -> Desktop -> Desktop. Select Desktop Wallpaper.

![gpo path](https://user-images.githubusercontent.com/70914096/116750790-0447b780-a9d1-11eb-9d37-ab6b07f8dbbd.png)

Enable the policy and type the path of the wallpaper. If the wallpaper lives on a DFS share, like in the screenshot below, make sure that "Authenticated Users" have access to Read the share. 

![policy](https://user-images.githubusercontent.com/70914096/116750968-4cff7080-a9d1-11eb-8b6e-7597ff4fb041.png)

Apply all changes and sign into a workstation. You should see the wallpaper set!

## Creating Domain Group Policy to allow RDP between wks01 and wks02

Open Active Directory Users and Computers. Then, create a new Global Security Group called "RDP Group" that contains all users you wish to allow to use Remote Desktop Services. This Security Group should be located inside your created OU.

Then, open Group Policy Management. Inside the OU, create a new GPO called "rdp-allow." Set the Security Filtering to Domain Computers, and in Delegation, make sure Authenticated Users and Domain Users can read the policy.

Right-click and edit the GPO. There are a couple of different policies that need to be applied here. First, navigate to Computer Configuration -> Policies -> Administrative Templates -> Windows Components -> Remove Desktop Services -> Remote Desktop Session Host.

Click on Connections, and enable the policy "Allow users to connect remotely by using Remote Desktop Services."

Then, go back and click on Security, and enable the policy "Require user authentication for remote connections by using Network Level Authentication."

Now, navigate to Computer Configuration -> Preferences -> Control Panel Settings.

Right-click on Local Users and Groups and Create a new Local Group. 

Select Update as the Action. In the Group name dropdown, select Remote Desktop Users. Then, add your RDP Group security group to members. It should look similar to the following:

![rdp users](https://user-images.githubusercontent.com/70914096/116763937-4c74d300-a9ed-11eb-96d5-d70620cb8da7.png)

Now, apply the group policy and force group policy update on the applicable machines using `gpupdate /force` on Powershell as an Administrator.

From here, you should be able to use Remote Desktop to connect to other workstations.

Note: If roaming profiles are already configured, make sure to only have one active session per profile. Otherwise, roaming profiles will not be able to sync correctly to the DFS share.

## Creating Domain Security Group for Linux Sudo

In Active Directory Users and Computers, create a Global Security Group called `linux-admins`. Add all users you want to have sudo on domain-joined linux machines to this security group.

Add the linux-admins group to the sudoers file in linux by adding the following line to the sudoers file:

```
%DOMAIN.NAME\\linux-admins ALL=(ALL) ALL
```

It should look like the screenshot below:

![sudoers](https://user-images.githubusercontent.com/70914096/116325115-6913cf80-a78f-11eb-9149-022ad24851b6.png)

## Installing and Configuring OwnCloud

First, create a directory to store the necessary files. 

`mkdir my_owncloud`

Create a [docker-compose.yml](https://github.com/drewwbikk/GROUP3-Final-Project/blob/main/docker/docker-compose.yml) file, like the one linked. 

The key things in this docker-compose file to note are:

* ports: `8080:80` is the configuration that redirects port 8080 when browsing to the server to 80 when connected to the host. 

* database username and password: create a database username and password and use them at `<DATABASE USERNAME>` and `<DATABASE PASSWORD>`

To start the application, use the following command: 

`docker-compose up -d`

This command will start the application and `-d` will run the containers in the background.

Then, nagivate to `http://hostname:8080` and log into ownCloud with `admin/admin`.

![image](https://user-images.githubusercontent.com/61421800/116824194-ef952c00-ab56-11eb-93bd-da96f123b30c.png)


## Installing Redis with ansible on util
On mgmt02, install two roles from ansible galaxy
```
ansible-galaxy install geerlingguy.epel-repo -p /roles
ansible-galaxy install geerlingguy.redis -p /roles
```

Then create a playbook which looks like the following screenshot. The file is also located [here](https://github.com/drewwbikk/GROUP3-Final-Project/blob/main/mgmt02/ansible/roles/redis.yml)

![redis-yml-syntax](https://user-images.githubusercontent.com/61421800/116829589-83282600-ab72-11eb-8981-12e73bab6459.PNG)

Next run the playbook with the command

```
ansible-playbook -i inventory.txt roles/redis -u deployer -K
```
Then enter the password for the deployer user when prompted

![redis-playbook-run](https://user-images.githubusercontent.com/61421800/116829869-71e01900-ab74-11eb-8345-78aca1319186.PNG)

On util, redis is now installed.

![util-redis](https://user-images.githubusercontent.com/61421800/116829870-71e01900-ab74-11eb-9afd-b7302ba29dcb.PNG)





