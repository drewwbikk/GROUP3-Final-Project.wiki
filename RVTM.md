

| Requirement | Description | Test |
| ----------- | ----------- | ---- |
| 1 | Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1| [Milestone 1 - 1:55](https://drive.google.com/file/d/1T8gJ3tBwQURR1fdLhkXLoaZ1A89C6VR9/view?t=1m55s) |
| 2 | DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1. | [Milestone 2 - 2:27](https://drive.google.com/file/d/1phaKZGeLxdt7DvOYMOt8hESE8RsLuZKR/view?t=2m27s) |
| 3 | MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems. | [Milestone 2 - 0:51](https://drive.google.com/file/d/1phaKZGeLxdt7DvOYMOt8hESE8RsLuZKR/view?t=51s) |
| 4 | Util will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util using an Ansible playbook. | [Util Ansible Demo](https://drive.google.com/file/d/1RW77KzW_ESXntDg11xWRihbM4SNiJ8bJ/view?usp=sharing) |
| 5 | MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all Windows systems to the domain and at least one of your Linux systems. | [Milestone 1 - 0:14](https://drive.google.com/file/d/1T8gJ3tBwQURR1fdLhkXLoaZ1A89C6VR9/view?t=14s), [Milestone 2 - 0:09](https://drive.google.com/file/d/1phaKZGeLxdt7DvOYMOt8hESE8RsLuZKR/view?t=9s), [Milestone 3.2 - 1:52](https://drive.google.com/file/d/1xOlnmCK4dLvCRhLJWTEa8OkspuUTY98Q/view?t=1m52s) |
| 6 | Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements). | [Milestone 3.2 - 0:10](https://drive.google.com/file/d/1xOlnmCK4dLvCRhLJWTEa8OkspuUTY98Q/view?t=10s) |
| 7 | Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!)| [Docker Demo](https://drive.google.com/file/d/12MvtgIiM_62vxWyNmBU9vFPLsLClY875/view?usp=sharing) |
| 8 | Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another. | [Milestone 3.2 - 3:29](https://drive.google.com/file/d/1xOlnmCK4dLvCRhLJWTEa8OkspuUTY98Q/view?t=3m29s) |
| 9 | Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1. | [Milestone 3.2 - 2:26](https://drive.google.com/file/d/1xOlnmCK4dLvCRhLJWTEa8OkspuUTY98Q/view?t=2m26s) | 
| 10 | Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share. | [Milestone 3.2 - 5:28](https://drive.google.com/file/d/1xOlnmCK4dLvCRhLJWTEa8OkspuUTY98Q/view?t=5m28s) |
| 11 | Use Ansible to install an apt-package.| [Milestone 3.3](https://drive.google.com/file/d/1uySjkB0ZRao4m_x3zdoY3PESyzxSyL29/view) |
| 12 | Use Ansible to install a yum package. | [Milestone 3.3](https://drive.google.com/file/d/1uySjkB0ZRao4m_x3zdoY3PESyzxSyL29/view) |
| 13 | Use Ansible to add a new Linux local user can be an SSH user or one with a password.| [Milestone 3.4](https://drive.google.com/file/d/1y5TMLmHO5Irv8B4ILcYPF6k0tQpp4Ag_/view)|
| 14 | Use Ansible to add a new Windows domain user. | [Milestone 3.5](https://drive.google.com/file/d/1nDMIfcSo-pBxsm0HZc5Nfim16pI9A10M/view)|

**Note:** All links in this table bring you to a the timestamp in the video(s) where these tests are performed. 