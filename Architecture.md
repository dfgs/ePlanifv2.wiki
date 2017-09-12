# ePlanif architecture

ePlanif is a distributed planning system. It is composed of:
* One of more clients. Today client is a desktop application (using Windows Presentation Framework)
* One server

Clients connect to the server using a Windows Communication Service.

![](Images/archi01.png)

ePlanif server hosts several components:
* A windows service (actual WCF service)
* A microsoft SQL server in order to host application data and user preferences
* Optionaly, a microsoft SQL reporting server in order to provide reporting functionalities

>Note: ePlanif can be tested in local/demo mode. See [Demo mode guide](Demo-mode-guide.md) for more details

# Flow matrix

If you have firewall in your network, you need to open the flow belows:

Source        | Destination     | Port     | Description
--------------|-----------------|----------|---------
 clients vlan | server's adress | 8523/tcp | WCF service
 clients vlan | server's adress | 80/tcp | Depends of your current SQL reporting installation