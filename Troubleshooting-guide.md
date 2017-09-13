# Troubleshooting guide
This page will help you to fix common issues
## Server side troubleshooting
* Check into windows services that ***ePlanif server*** is running
![](Images/install8.png)
* Look at user logon name, and check that this user is granted to connect to sql server. Check [installation guide](./Installation-guide) for more details.
* Check that SQL service is running as well
* From command line, run command: 

```dos
netstat -an | find "8523"
```

If service is running properly, you should see similar result:
```dos
  TCP    0.0.0.0:8523        0.0.0.0:0           LISTENING
  TCP    [::]:8523           [::]:0              LISTENING
  ```
  * You can check server logs in folder ***C:\ProgramData\ePlanifServer***
  ## Client side troubleshooting
* Check that server is reacheable. From command line run command below
```dos
telnet my_server_ip 8523
```
Replace ***my_server_ip*** by the IP adress of your server. This command should return a black screen. If any error message is returned you may have a network or server issue.
* From client, show the log messages panel by clicking on the button bellow

  ![](Images/troubleshoot1.png)
  
  Check into the bottom panel, any error message.
  ## It is still not working !
  Open an issue on github project's page, or send me an email (including server logs and a detailled description of the issue) at [ePlanif.software@gmail.com](mailto:ePlanif.software@gmail.com)