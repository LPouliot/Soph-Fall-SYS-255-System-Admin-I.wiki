# SYS255-Module 02 / A Deeper Look at DNS

## `Notes and Instructions:`

## [Google Module02 ](https://docs.google.com/document/d/1pTB4TCnPdObHLgVSv6-Ro8oENvIUTrq1LIA6sbSWKxc/edit#heading=h.75yruxynd154)

> ### Networking is key to systems administration.  In your previous classes (Network Fundamentals), you should have learned a bit about how DNS works and had the opportunity to use Wireshark.
>
> ### These skills should be part of your systems administration toolkit.  It's hard to debug a networking problem if you don't know what is going on under the hood.  
>
> ### DNS problems are the root of many systems administration challenges.  You may have experienced this when trying to join WKS01 to the domain.
>
> ### If you've forgotten some of these techniques, some self-study will be required to get on track

## Install Wireshark

> ### Log off and login to wks01 again as a named domain admin user, and install Wireshark on WKS01. 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/7c531def-b115-4094-911e-3a4482ff704f)

> ### Download Wireshark
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/d0025827-71c9-49f4-afce-658ff23ad7c5)

## Capture DNS Traffic
## Step Process

> ### 1) Open Wireshark

> ### 2) Open an elevated command prompt on wks01 (right-click over Command Prompt or Powershell App)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/5d85515c-47d8-4ecf-9208-f9ec725c92dc)

> ### 3) Release any Cached DNS records (Flushed) 
>
> **What does flush DNS do? Flushing DNS will clear any IP addresses or other DNS records from your cache. This can help resolve security, internet connectivity, and other issues.**
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/06f7baa2-0314-42e3-968c-bb2a26a36d74)

> ### 4) Begin a Capture in WIreshark on Ethernet0 (Hint: Look for the connection with network activity) 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/6e67aa40-e55a-4543-8f8e-59dcec98466f)

> * ### Use Case 1:  Ping a non-existent site **lily.abc.edu** (yourname_abc.edu) 
> * ### Use Case 2:  Ping an existing local host **fw01-lily** (fw01-yourname)
> * ### Use Case 3:  Ping an existing remote site **champlain.edu** (champlain.edu)

> ### 5) Stop and save the Capture.


  










