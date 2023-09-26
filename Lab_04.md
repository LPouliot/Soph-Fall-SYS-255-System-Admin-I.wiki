# SYS255-Lab04 / DHCP

## `Notes and Instructions:`

## [Google Lab04](https://docs.google.com/document/d/1sa6SPNnnRyo67gfTsXDvxFX7JVqkoyXkxj4Dw8T4vXs/edit#heading=h.hnx53mdtezxg)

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


> ### Install PuTTY -  Used workstation to download PuTTY 
>
> https://vcenter02.cyber.local/ui/webconsole.html?vmId=vm-13358&vmName=wks01-SYS-255-02-lily.pouliot&numMksConnections=0&serverGuid=b51ddd20-3627-4d65-b230-236dec025423&locale=en-US
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/7d6c7afd-0c7f-4fdf-ab9a-4aac2ff26c5d)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/72aad876-6abc-40e6-a1fd-4c37e4392e73)
>

> ### Connect via PuTTY
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/0fc7ab53-a424-4483-a78f-a3c187e88be7)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/69dc6bd6-2aa0-416e-857b-21ef849bde27)


> ### Install DHCP Services
> We are going to use the yum update manager to install DHCP on this server with your elevated user. 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e7fe2088-ec61-4283-8154-454bea6bfecb)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/4bbc9452-3be7-4454-ba70-1c0b64a753b3)


> ### Configuring DHCP Services
> Become the system user for a brief period of time using the sudo -i command, and then open the dhcp configuration file using the vi or nano text editor (nano may be easier, but at some point you will need to learn vim so we will use it).
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/89585425-e8f3-42f8-9026-493371f38022)
>
> Typing very carefully, enter the following into your new file below the comments (# denotes a comment).  Change the domain-name to yourname.local.
>
>
> When you think you are done, write [changes](https://www.computerhope.com/unix/uvi.htm) to save and quit vi. 
>
> **PRESS EESC AND WRITE :W TO SAVE AND QUIT**
>
> **Then do :q to quit**
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/42bd2cb6-aa73-4e0f-aeb5-e1ab2ea3dcc1)


> ### Starting DHCP Services
> Whenever you change or create a service configuration file, you generally need to start or restart the service involved.  This fact trips up many Linux administrators! 
> 
> The [systemd](https://www.linux.com/training-tutorials/understanding-and-using-systemd/) control program systemctl is how you start, stop and status services. 
> 
> To start dhcp, type the following as root: systemctl start dhcpd
>
(https://en.wikipedia.org/wiki/Daemon_(computing)), which is Linux speak for Service).  Note any errors and check the syntax of dhcpd.conf accordingly.
>
> It keeps showing an error 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/499c1eb5-48f4-42ff-b6e4-a45b751f3682)
>
> Config file is messed up so this is how to fix it:
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/93e2a128-8a05-41d2-adf6-361df04b069b)
>
> Now it worked!
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/0acd95eb-2ee3-4e7f-8b1a-01717f3e0bc1)
>
> Start dhcpd and check its status (Fun fact: the dhcpD means it’s a [Daemon](https://en.wikipedia.org/wiki/Daemon_(computing)), which is Linux speak for Service).  Note any errors and check the syntax of dhcpd.conf accordingly. 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/dbfeb035-a992-4075-9216-7ed025cf6890)


> ### Enabling the service to start at boot.
> 
> Forgetting to enable a service to start on boot will cause the service to fail when the system is rebooted.  Remember this if a service worked fine one day and does not after a reboot.  
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/14fb510d-af30-4ea0-b10a-b9510bcaeaed)


> ### Configuring the Firewall to allow incoming DHCP requests
> 
> The default configuration on CentOS is to enable the firewall and allow both ICMP and SSH requests in.  The DHCP server will not work until we enable the firewall.  
>
> We will be using firewalld and the firewall-cmd utility to make this happen.  The “firewall-cmd --list-all” option shows the default firewall that allows dhcpv6-client (not to be confused with dhcp server) and ssh.  We will add the dhcp service (as opposed to its ports).
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/717515ba-89a8-4d8b-b6c0-e323b4273ea1)
>
> The following syntax adds the ports associated with dhcp permanently.  The --permanent flag is important.  If you fail to add this, the next time you reboot, your changes will be lost.  Make sure you reload the firewall to invoke the change.  List all the rules and make sure your dhcp service has been added.
>
> Don't forget the --permanent flag, nor forget to reload the firewall! 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e16162de-1c60-4899-9719-334bda4d46ec)
>
> Type exit to leave your elevated state and exit again to exit PuTTY.
>
> **( I accidentally exited out before taking a screenshot )**
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/97085bad-ebd0-4768-a415-636d32161394)


> ### Windows 10 DHCP Client
> 
> As a privileged user, you will now re-configure networking on WKS01 to use dynamic addressing rather than static addresses.
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/019705b3-ae2f-470d-b08e-49e55bf5094f)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/b49ca2cd-8af1-4f02-92bd-7941f33418f2)

> ### Deliverable 1.  
> Take a snapshot of the results of ipconfig /all.  Note the DHCP server of 10.0.5.3 should be there, your IP address should be the first IP address in the scope you set earlier.  Your domain name, netmask and gateway should also be set correctly.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/3dce370e-f74b-4fb4-bd77-51526d52881a)


> ### Deliverable 2.  
> Log back into dhcp01 and find the DHCP log associated with wks01's request for DHCP information.  Take a snapshot similar to the one below.  The IP address, the workstation name, the layer 2 address should all match between deliverables 1 and 2.
>
> The following command below looks complex, but let's break it down:
>
> * sudo = raises our privileges because /var/log/messages is owned by the root user.
> * cat = writes the file /var/log/messages to the screen
> * | = Called ‘pipe’, & sends the output of the previous command to the next command
> * grep wks01-yourname = filters input for the string ‘wks01-yourname’.
>
> **Accidently wrote my workstation name as wk01-lily NOT wks01-lily**
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/bd45aec7-8f49-4d3f-9569-1d36468ca64b)


> ### Wireshark
>
> Run a capture session against WKS01's Ethernet0 adapter.
>
> As an administrative power user (-adm), release the current DHCP release and then renew it on WKS01.  Your objective: Capture the four DHCP messages between client and server.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/0c6afc27-b3fd-4850-85a1-1e8d5d451825)

>
> You release your current DHCP release using the following command: ipconfig /release
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f683425f-39ad-42aa-8ccb-0a2c19675f86)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/bce3021d-7210-494c-be9d-b6119d359add)
>
> Stop the capture and create a Wireshark display filter that shows UDP traffic sourced or destined to port 67.  Browse each of the four messages to get a handle on source, destination addresses (layer 2 & layer 3) and ports and the sequence of messages used to provide WKS01 another leased IP address.


> ### Deliverable 3.  
> Provide a screenshot similar to the one below that shows the 4 Key DHCP Messages.
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/4e9a5a6f-f0a1-4faf-8d30-58dc8d5c44c2)

> ### Leveling Up


> ### Deliverable 4. 
> Figure out how to change the default lease time given to dhcp clients to 1 hour with a max lease time of four hours. Provide a screenshot displaying the new configuration, along with the shot confirming the change.
>
> Instructions from [this website](https://linuxhint.com/dhcp_server_centos8/)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/c815265e-5bad-4564-b015-e24258b83293)
>
> Deliverable:
>
!
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e7d9703d-0f91-49e8-a1da-05d791a7c194)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/52abc61f-0e5c-417d-93c2-b683ad7bbcd7)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/407fa333-ef06-42cd-a59f-6f69cde6e711)

> ### Deliverable 5. 
> Tech Journal Entry - Explore 3 other items related to DHCP, and dig into their related Wireshark captured packets.
>
> When a DHCP operates, it splits into four phases, the server discovery, IP lease offer, IP lease request, and IP lease acknowledgment. 
>
> The server discovery works with a device that needs an IP address broadcast a DHCP Discover message to the network for the DHCP server to find it. This allows them to find serives through a router. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/c9fcbe46-2d3b-47c1-b9f5-532f11082b5e)

>
> The DHCP IP lease offer is a temporary assignment of an IP address to a device on the network. It informs the client that it is available. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/fb70c539-bd95-485c-900c-6a959274f5dd)
>
> The DHCP IP lease request is also an temporary assignment of an IP address to a device on a network. But sends out a request for an IP address, which is then picked up by the DHCP server. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/4ee4cca2-ad66-4cac-83ef-e1ffa3c7dcf3)
>
> The DHCP Acknowledgement, or ACK, is a message sent by the DHCP server that acknowledge the DCHP request from a client. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/83f0282a-c875-4ab1-81e8-7fd1ed427fe3)










