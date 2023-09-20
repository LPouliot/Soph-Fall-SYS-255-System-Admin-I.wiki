# SYS255-Lab04 / 

## `Notes and Instructions:`

## [Google Lab04]()

> Have you ever had to manually configure an IP address when connecting to a wifi or cellular network?  Of course not! Behind the scenes, DHCP has been taking care of you. This lab will illustrate how DHCP works and why it is a core service in any network with clients.

### Objectives:
> Install and configure Linux DHCP service on dhcp01.yourname.local.

### Prerequisites:
> Lab 3 is complete, and the environment is in a happy state. 

### SSH from AD01 -> DHCP01:
> Disable IE Enhanced Security Configuration
>
> Use either PuTTY (which you download + install) or Powershell SSH from AD01 to access your CentOS server from now on!  This allows you to copy/paste from your Windows system (you can login into Canvas from here).  You can open up multiple windows should you wish.
>
> Note: Powershell SSH is somewhat newer, and you may experience occasional keyboard issues.  If this is the case, move to PuTTY.  In order to pull down PuTTY from the internet, you will want to disable IE Enhanced Security Configuration on Server Manager as shown below:
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f2ea499e-ad6f-4c99-b46f-c39aa70998cb)
>
> ### Install PuTTY -  Used workstation to download PuTTY 
>
> https://vcenter02.cyber.local/ui/webconsole.html?vmId=vm-13358&vmName=wks01-SYS-255-02-lily.pouliot&numMksConnections=0&serverGuid=b51ddd20-3627-4d65-b230-236dec025423&locale=en-US
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/7d6c7afd-0c7f-4fdf-ab9a-4aac2ff26c5d)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/72aad876-6abc-40e6-a1fd-4c37e4392e73)
> 
>
> ### Connect via PuTTY
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/0fc7ab53-a424-4483-a78f-a3c187e88be7)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/69dc6bd6-2aa0-416e-857b-21ef849bde27)
>
> 
> ### Install DHCP Services
> We are going to use the yum update manager to install DHCP on this server with your elevated user. 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e7fe2088-ec61-4283-8154-454bea6bfecb)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/4bbc9452-3be7-4454-ba70-1c0b64a753b3)
>
>
> ### Configuring DHCP Services
> Become the system user for a brief period of time using the sudo -i command, and then open the dhcp configuration file using the vi or nano text editor (nano may be easier, but at some point you will need to learn vim so we will use it).
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/89585425-e8f3-42f8-9026-493371f38022)
>
> Typing very carefully, enter the following into your new file below the comments (# denotes a comment).  Change the domain-name to yourname.local.
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/069649f6-1d49-4905-aaa1-e3cc7aa2a3db)
>
>
> When you think you are done, write [changes](https://www.computerhope.com/unix/uvi.htm) to save and quit vi. 
> ** PRESS EESC AND WRITE :W TO SAVE AND QUIT**
> **Then do :q to quit**
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f3673c7c-d810-47ea-b750-4e073e7fdbe0)
>
> ### Starting DHCP Services
> Whenever you change or create a service configuration file, you generally need to start or restart the service involved.  This fact trips up many Linux administrators! 
> 
> The [systemd](https://www.linux.com/training-tutorials/understanding-and-using-systemd/) control program systemctl is how you start, stop and status services. 
> 
> To start dhcp, type the following as root: systemctl start dhcpd
>
> Start dhcpd and check its status (Fun fact: the dhcpD means it’s a [Daemon](https://en.wikipedia.org/wiki/Daemon_(computing)), which is Linux speak for Service).  Note any errors and check the syntax of dhcpd.conf accordingly.
>
> It keeps showing an error 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/499c1eb5-48f4-42ff-b6e4-a45b751f3682)
>
> Config file is messed up so this is how to fix it:
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/93e2a128-8a05-41d2-adf6-361df04b069b)




