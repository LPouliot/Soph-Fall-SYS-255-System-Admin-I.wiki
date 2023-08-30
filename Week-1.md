## SYS255-Lab01
### Notes

### `Note One:`

### _Step 1_
Figure out how to modify the settings of your fw01 VM, and make sure that the first network adapter is assigned to WAN and the second assigned to the LAN-yourname network as shown in the following figure. 

Add a new network adapter (since you need two) in the Add New Device, click on the dot in order to add it

Essentially, you have “cabled” your firewall VM’s 2x network adapters

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/4faf5e0d-d9e3-4491-8a33-7051313b5795)

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/2bd0a8d7-9687-4203-9a74-8cc9d0112061)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/a7cc3f0b-c412-4189-8ac8-5fb3d5fa73fb)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/240dbe5b-fbb2-4c3f-ba9c-e01fc39c523f)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e1eea377-7c26-4e4b-90c1-90729ba6be71)



The default username and password for pfsense is listed in Default Passwords on our Home Page. Use it when powering on the VM machine and then launching it. Your WAN and LAN are either missing network configuration information or contain default IP addresses.  PfSense also assumes that the first interface is wired to your LAN, which is incorrect.

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/60f8e7b3-446e-414b-913d-5413b3635c46)


To find the MAC Addresses 

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/b0de25bd-7b34-4f7c-8b1e-db0727eae463)

To check and make sure that the MAC Addresses Match. For due diligence, double check the MAC addresses to match what vSphere displays above. In this example, we cabled the WAN network adapter on 00:50:56:B3:65:C0 in vSphere, which matches em0 in PfSense. This is good as it means we cabled it correctly and PfSense sees the Network Adapter we want to use for WAN connectivity. The similar principle of matching MAC addresses applies to the LAN network adapter and its MAC address displaying in PfSense for em1. If these MAC addresses do not match, then effectively you have miscabled the VM, and thus no network connectivity until that is resolved. 

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f1d5b9b2-f972-4977-8e33-da9247c661aa)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/ad29d170-ec22-4c98-b941-e6a271d7edec)

## _Step 2: Set interface IP address_

The first interface em0 will be assigned to an WAN address that is documented in the course Network Assignments in Canvas. This interface represents the outside of your network.  Make sure to use your assigned IP address instead of the instructor IP address shown

USING THE WAN IP GIVEN TO ME IN NETWORK ASSIGNMENTS IN THE CANVAS 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/bfb0b6e1-a08d-42f3-966c-6630ee9f57f0)


Select 2 to Set interface IP Address
Select 1 again to pick the WAN interface
Do not use DHCP for the WAN IPv4 address
You are using a 24 bit subnet mask
For the WAN, your upstream gateway is 10.0.17.2
Use the gateway as your IPv4 name server as well
We will not be using IPv6, respond no when asked about DHCP.
Press <ENTER> to bypass IPv6 configuration

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/8baf84b0-419d-4597-86f4-60bba0a320aa)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/a07d874b-920e-4dcf-b356-5ccce96ed0c3)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/fee6b6b6-0f86-4c24-b838-981f500e8c5c)

Basically do this process all over again but this time it is for LAN IPv4 address 
Select 2 to pick the LAN interface
We are not using DHCP
Your LAN IP Address is 10.0.5.2.  This is the same for every student.
You are using a 24 bit subnet mask
You do not have an upstream LAN gateway (you are the gateway for the LAN).  Press <ENTER>
No DHCP
Press <ENTER> to bypass IPv6 configuration
Do not enable a LAN DHCP Server
Do not revert to HTTP

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/06de6258-47b3-442f-875c-ecab70d58077)

**Use your assigned IP address 10.0.17.112 here for the WAN address, not the instructor's** 

### Windows 10 - wks01

Your hostname/computer name should be set to wks01-yourfirstname
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e6abf07c-2aeb-48ca-9ac2-89fbd22e0757)








