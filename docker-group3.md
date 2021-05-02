| Hostname        | IP & Subnet    | Gateway    | DNS Server      | Domain       |
| --------------- | -------------- | ---------- | --------------- | -----------  |
| docker-group3   | 172.16.1.5/24  | 172.16.1.2 | 172.16.1.12, 13 | group3.local |

configuration files

| file location | 
| ------------- |
| [/etc/hosts](https://github.com/drewwbikk/GROUP3-Final-Project/blob/main/docker/hosts) |
|  [/etc/cloud/cloud.cfg](https://github.com/drewwbikk/GROUP3-Final-Project/blob/main/docker/cloud.cfg)| 
| [/etc/netplan/00-installer-config.yaml](https://github.com/drewwbikk/GROUP3-Final-Project/blob/main/docker/00-installer-config.yaml)  | 

## Basic configuration 

docker-group3 is an ubuntu machine which will run docker. The user `group3-adm` was created as a named sudo user with the commands
```
sudo useradd group3-adm
sudo usermod sudo group3-adm
```
Next the hostname of docker was changed, and the files located at [/etc/hosts](https://github.com/drewwbikk/GROUP3-Final-Project/blob/main/docker/hosts) and [/etc/cloud/cloud.cfg](https://github.com/drewwbikk/GROUP3-Final-Project/blob/main/docker/cloud.cfg) were changed and preserve the new name of the machine. 

![dockrer-etc-hosts](https://user-images.githubusercontent.com/61421800/116122386-b6107c80-a68f-11eb-84cf-3514bb6ac08b.PNG)

![cloud-cfg](https://user-images.githubusercontent.com/61421800/114904375-cb5eee80-9de5-11eb-85cf-ce628e1e1f68.PNG)

Finally the command below was executed

```
hostnamectl set-hostname mgmt02-group3
```

To configure mgmt02's networking, the file located at [/etc/netplan/00-installer-config.yaml](https://github.com/drewwbikk/GROUP3-Final-Project/blob/main/docker/00-installer-config.yaml) was edited to reflect the screenshot below

![docker-netplan](https://user-images.githubusercontent.com/61421800/116123229-c117dc80-a690-11eb-8674-e9d77404f3f6.PNG)

Then the command below was run to apply the changes
```
sudo netplan apply
```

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