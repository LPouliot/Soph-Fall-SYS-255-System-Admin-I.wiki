# SYS255-Lab01 / Environment Setup
## `Notes and Instructions:`

## [Google Lab01](https://docs.google.com/document/d/1cx9G23xzxEFD_VSWJkg8MYpTBypGLy762NFcIRmNWRU/edit#heading=h.23gysb7e448l)

### Step 1

> Figure out how to modify the settings of your fw01 VM, and make sure that the first network adapter is assigned to WAN and the second assigned to the LAN-yourname network as shown in the following figure. 
>
> Add a new network adapter (since you need two) in the Add New Device, click on the dot in order to add it
>
> Essentially, you have “cabled” your firewall VM’s 2x network adapters

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/4faf5e0d-d9e3-4491-8a33-7051313b5795)

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/2bd0a8d7-9687-4203-9a74-8cc9d0112061)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/a7cc3f0b-c412-4189-8ac8-5fb3d5fa73fb)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/240dbe5b-fbb2-4c3f-ba9c-e01fc39c523f)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e1eea377-7c26-4e4b-90c1-90729ba6be71)

> The default username and password for pfsense is listed in Default Passwords on our Home Page. 
> Use it when powering on the VM machine and then launching it. 
> Your WAN and LAN are either missing network configuration information or contain default IP addresses.  PfSense also assumes that the first interface is wired to your LAN, which is incorrect.

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/60f8e7b3-446e-414b-913d-5413b3635c46)


> To find the MAC Addresses 

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/b0de25bd-7b34-4f7c-8b1e-db0727eae463)

>To check and make sure that the MAC Addresses Match. For due diligence, double check the MAC addresses to match what vSphere displays above. In this example, we cabled the WAN network adapter on 00:50:56:B3:65:C0 in vSphere, which matches em0 in PfSense. 
> This is good as it means we cabled it correctly and PfSense sees the Network Adapter we want to use for WAN connectivity. The similar principle of matching MAC addresses applies to the LAN network adapter and its MAC address displaying in PfSense for em1. 
> If these MAC addresses do not match, then effectively you have miscabled the VM, and thus no network connectivity until that is resolved. 

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f1d5b9b2-f972-4977-8e33-da9247c661aa)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/ad29d170-ec22-4c98-b941-e6a271d7edec)

### Step 2: Set interface IP address

> The first interface em0 will be assigned to an WAN address that is documented in the course Network Assignments in Canvas. This interface represents the outside of your network.  Make sure to use your assigned IP address instead of the instructor IP address shown

> **USING THE WAN IP GIVEN TO ME IN NETWORK ASSIGNMENTS IN THE CANVAS** 

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/bfb0b6e1-a08d-42f3-966c-6630ee9f57f0)

> Select 2 to Set interface IP Address
> Select 1 again to pick the WAN interface
> Do not use DHCP for the WAN IPv4 address
> You are using a 24 bit subnet mask
> For the WAN, your upstream gateway is 10.0.17.2
> Use the gateway as your IPv4 name server as well
> We will not be using IPv6, respond no when asked about DHCP.
> Press <ENTER> to bypass IPv6 configuration

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/8baf84b0-419d-4597-86f4-60bba0a320aa)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/a07d874b-920e-4dcf-b356-5ccce96ed0c3)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/fee6b6b6-0f86-4c24-b838-981f500e8c5c)

> Basically do this process all over again but this time it is for LAN IPv4 address 
> Select 2 to pick the LAN interface
> We are not using DHCP
> Your LAN IP Address is 10.0.5.2.  This is the same for every student.
> You are using a 24 bit subnet mask
> You do not have an upstream LAN gateway (you are the gateway for the LAN).  Press <ENTER>
> No DHCP
> Press <ENTER> to bypass IPv6 configuration
> Do not enable a LAN DHCP Server
> Do not revert to HTTP

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/06de6258-47b3-442f-875c-ecab70d58077)

> **Use your assigned IP address 10.0.17.112 here for the WAN address, not the instructor's** 

### Windows 10 - wks01

> Use CTRL C to get out of a menu!

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/43a4d59d-c242-497f-a44f-86af7ba4908b)


> Your hostname/computer name should be set to wks01-yourfirstname. Which is right below the fw01-SYS one 

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/eb306b62-676e-43f0-a644-18ad0ea0fa58)

> Open the VM and have it running 

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/47cf5132-d08e-4c8e-9c44-dfc44b68ae11)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/6a96ed14-8631-4ae9-ae6d-97042c0f0aa9)

> Right-click on “This PC”
> Click “Properties”
> Click on “Change Settings”
> Click “Change” next to “To rename this computer…”
> Then type: wks01-yourfirstname
> Check “firstname” to your real first name.

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/de6f0514-f507-46e8-9494-a267d63b19e2)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/2cdb315b-d800-42e5-82bb-77edb1e79486)

> The Windows 10 desktop system (wks01) will display the champuser username which uses its default password (in Canvas). You will need to set up a new local administrator account, which you will use for the rest of the term.

> Here are [specific instructions](https://docs.google.com/document/d/1mnjUIZ1UqK6Klw2ZKlOs8Gf7nMETFqud6lb-eIyD2HE/edit?usp=sharing) on how to add a new local administrative user.


### wks01 New Local Account

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/23a38b32-d8d8-41e7-aa56-0cdea40dcc17)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f06100d9-3a0c-4ddc-a1ee-a0f5d78b054d)

> Add a new local user (note, added -loc), and don’t forget those password reminders

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f9b8eed3-0874-4917-899c-d57c4711c6fb)

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/7e463965-1615-417b-acfd-e4014743a7c8)

> **Password: Lily**
> Add your user to the local administrator's group.
>
> IT IS \ NOT / FOR SOME REASON

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/3c8668e0-e014-4aa7-9816-95733a96b58e)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/1387bd97-8f09-492e-9ccf-ac36f25a53cb)

> Logout and Login again

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/6928d6e7-0b2a-4cd8-842e-b010b65804b5)

> This should show the new local admin account with the new hostname

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/4d3334e0-6369-4e43-9647-fffdfb964e93)


> Make sure you have the following network configuration items taken care of 

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/865a97c4-6e1a-4819-9a39-993f4c292060)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/71854e3c-256f-4459-85eb-835ff54c32cd)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e887c1ef-2f6a-49d9-aad3-5721a03fdb8a)

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/4ab70a3a-f370-41b4-a1b2-b5419ed59dbd)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/7af28da8-5dd3-44bd-9d6d-018ee1b22241)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/33dd854b-cdf0-46f2-a904-d66e53427f21)


### fw01 gui configuration
> The following are screens where you need to change the default.
>
> * Skip over the wizard and leave the setting checked to override the DNS server on PPP/WAN
> * System Wizard: General Information
> * Hostname: fw1-yourfirstname
> * Domain: yourfirstname.local
> * Primary DNS: 8.8.8.8
> * System Wizard:  Configure WAN Interface
> * RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"
> * System / User Manager:  Set Root Password
> * Up to you. If you set it, then you need to remember it!


![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/63cd8db9-3388-4b75-984c-7c16233136b0)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/5b662e8b-5c78-43d2-9c55-dd4a2113b8fc)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/2bbad0b2-7ed6-4f93-9fa2-7bda77d1cf8d)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/67c84d91-df16-401a-b7a6-a8a92df3d497)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/21a79a4b-944b-4b54-b9fd-dbacd801ae60)


> **ADMIN PASSWORD: Lily**

### Deliverable 1:
> -c 1 means ping one time
> Select 8 to get a shell 
> The screenshot below shows a successful ping from fw01 to champlain.edu.

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/ae07f48b-0474-46da-be6c-98d8ac6e06e7)

### Deliverable 2: 
> On wks01, figure out how to invoke powershell. 
> commands:  whoami, hostname, ping -n 1 google.com and ipconfig
> -n 1 means ping one time 

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/d53acb85-a2ac-42ea-a508-840713ebf56f)

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/1e600a35-7260-44c1-acae-6b7d75bdf965)


### Deliverable 3:
> Screenshot showing successful navigation from wks01 to champlain.edu using chrome.  Make sure to get the Virtual Machine Name banner

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/497b18a3-e405-475c-8db8-d5f933dd1604)


### Deliverable 4:
> On wks01, research how to use the tracert command against champlain.edu with a maximum of three hops.  This command should illustrate how packets are being routed from your private LAN to your WAN Provide a screenshot showing your tracert command and hops 1-3.
> **USE -h to change the the maximum hops** 

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e96b5f6c-bd46-4942-a16b-1c9dd08ef5a4)
