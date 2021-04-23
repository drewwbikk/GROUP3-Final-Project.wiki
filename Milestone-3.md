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
| wks01-group3    | DHCP           |            |                 |              |
| wks02-group3    | DHCP           |            |                 |              |


## Using Ansible to install yum packages and apt-get packages
Using an ansible playbook it is very simple to install yum packages on centos machines and apt-get packages on ubuntu machines. The [inventory.txt](https://github.com/drewwbikk/GROUP3-Final-Project/blob/main/mgmt02/updated-inventory.txt) was updated so that the ubuntu machines and centos machines are in their own separate group. 

![updated-inventory](https://user-images.githubusercontent.com/61421800/115905947-d98bbb00-a434-11eb-8002-7fa20247369e.PNG)

Next an ansible playbook was created. Below is a screenshot of the file. [Here](https://github.com/drewwbikk/GROUP3-Final-Project/blob/main/mgmt02/install_packages.yml) is a link to the file syntax as well. 

![install_packages](https://user-images.githubusercontent.com/61421800/115906777-fb397200-a435-11eb-8f50-4ecf97b7dbaa.PNG)

To run the playbook run the commands

```
eval $(ssh-agent)
ssh-add -t 14400
```
Next run the ansible command below, note the -K flag, also the user deployer was used again, which is a user created on all the linux machines.  The playbook was also placed in a folder called roles as well. When prompted for BECOME password enter deployer's password
```
ansible-playbook -i inventory.txt roles/install_packages.yml -u deployer -K
```

![ansible-install-packages](https://user-images.githubusercontent.com/61421800/115907582-16f14800-a437-11eb-9725-71b578c6a29f.PNG)

## Using Ansible to create Windows domain user

## Using Ansible to create Linux user which can be a SSH user or one with a password

