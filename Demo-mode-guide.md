# Demo mode guide
If you want to test ePlanif, and you don't want install a full system, you can run in demo local mode.

>Note: This mode is for demo/test purpose only, it is not designed for production environments

First, you need to install client side application using [documentation](./Installation-guide). You don't need to install server side components.

Then navigate to installation folder and run program ***ePlanifServerHost.exe***

![](Images/demomode1.png)

A console window appears containing application's logs.

Now you can launch an use ePlanif client as described into the [documentation](./User-guide).
When you click on the connect button, enter ***localhost*** as the server IP adress. Please note that:
* Reporting feature is not revelant in demo mode
* Demo mode works *in memory*. So all changes are not persisted when you close console application