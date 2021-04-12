## Routing, settings up redundant ADDS, and joining users to domain

### machines setup

| hostname  | ip address and submask | gateway  |    dns  server | domain  |
| ----------| -----------------------| --------| ---------------| ------- |

## Routing
First the firewall needs to be setup. We made sure the first Network adapter is connected to the WAN, while the second network adapter is connected to the LAN. Next on fw-final, we set em0 to be connected to the WAN interface, while em1 to be connected to the LAN interface. Next, the interface ip's were set. The WAN ip was set to `10.0.17.12/24` and the LAN ip was set to `172.16.1.2/24`

![interfaces](https://user-images.githubusercontent.com/61421800/114427726-5ee7b380-9b89-11eb-90ff-0ffd9ff8a1fe.PNG)

  
## Setting up redundant ADDS

To setup redundant ADDS, setup 2 domain controllers. 
## Joining wks1 and wks2 to the domain


