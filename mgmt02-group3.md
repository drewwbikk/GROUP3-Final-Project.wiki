## Networking

| Hostname        | IP & Subnet    | Gateway    | DNS Server      | Domain       |
| --------------- | -------------- | ---------- | --------------- | -----------  |
| mgmt02-group3   | 172.16.1.151/24| 172.16.1.2 | 172.16.1.12, 13 | group3.local |

## Basic configuration

mgmt01 is an ubuntu machine which will manage all the linux based machines. The user `group3-adm` was created as a named sudo user with the commands
```
sudo useradd group3-adm
sudo usermod sudo group3-adm
```
Next the hostname of mgmt02 was changed, and the files located at [/etc/hosts](https://github.com/drewwbikk/GROUP3-Final-Project/blob/main/mgmt02/hosts) and [/etc/cloud/cloud.cfg](https://github.com/drewwbikk/GROUP3-Final-Project/blob/main/mgmt02/cloud.cfg) were changed and preserve the new name of the machine. 

![mgmt02-configured](https://user-images.githubusercontent.com/61421800/114904391-d023a280-9de5-11eb-8eed-5b7cefc9eb89.PNG)
![cloud-cfg](https://user-images.githubusercontent.com/61421800/114904375-cb5eee80-9de5-11eb-85cf-ce628e1e1f68.PNG)

Finally the command below was executed

```
hostnamectl set-hostname mgmt02-group3
```

To configure mgmt02's networking, the file located at [/etc/netplan/00-installer-config.yaml](https://github.com/drewwbikk/GROUP3-Final-Project/blob/main/mgmt02/00-installer-config.yaml) was edited to reflect the screenshot below

![netplan](https://user-images.githubusercontent.com/61421800/114904767-30b2df80-9de6-11eb-9c4f-291f3eefbfcc.PNG)

Then the command below was run to apply the changes
```
sudo netplan apply
```

## Features/programs installed 

Since mgmt02 primary role is to manage the other machines ansible was installed on mgmt02. With ansible it can allow for a single command to be run on multiple machines.

## Configuring ansible

Ansible was installed on mgmt02 to a allow ansible commands to be run on multiple systems. Ansible and some packages were installed with the command
```
sudo apt install ansible sshpass python3-paramiko
```
To verify installation check the version of ansible

```
ansible --version
```
![ansible-version](https://user-images.githubusercontent.com/61421800/115466117-9d224a00-a1fd-11eb-8e44-6627115a6950.PNG)


Next create a file which will contain all the hosts to run ansible commands. Groups can also be specified so a certain ansible command will only run for certain hosts.  

![inventory-tx](https://user-images.githubusercontent.com/61421800/115471211-9992c100-a205-11eb-9c13-5c50ecc19508.PNG)


## Managing Linux/CentOS machines with ansible

For all the machines to be managed, we also created a sudo user called deployer which will run the ansible commands. 

First an RSA key must be generated on mgmt02. When prompted enter a secure password
```
ssh-keygen -t rsa
```

![generating rsa key](https://user-images.githubusercontent.com/61421800/115471636-4bca8880-a206-11eb-8cf9-8731b17bcfeb.PNG)

After the key must be copied to all the desired linux/CentOS machines

```
ssh-copyid -i /home/gropu3-adm/.ssh/id_rsa.pub [user]@[enter machine name]
```

Then to run commands first run commands
```
eval $(ssh-agent)
ssh-add -t 14400
```

Then the ansible commands can be run, make sure the inventory.txt file contains all the machines to run commands on with ansible. 

![linux-ping](https://user-images.githubusercontent.com/61421800/115472076-0fe3f300-a207-11eb-87e0-b027df1cae9d.PNG)

## Managing Windows machines with ansible
For windows make sure OpenSSH is running on the machines for dc01 and dc02 it was not enabled, to enable the service, run the commands:
```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
```
Next set the powershell to be the default shell for SSH
```
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```
Next ssh from mgmt02 to all the windows machines and accept the ssh key, use the following syntax 
```
ssh user@domain@computer
```
Update the inventory file again, and now ansible commands can be sent to all the windows machines.

![windows-ping](https://user-images.githubusercontent.com/61421800/115473120-21c69580-a209-11eb-9fd1-9c6aabfe1bd1.PNG)


