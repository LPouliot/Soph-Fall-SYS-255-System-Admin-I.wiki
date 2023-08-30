## SYS255-Lab01
### Notes

### `Note One:`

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

To check and make sure that the MAC Addresses Match

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f1d5b9b2-f972-4977-8e33-da9247c661aa)


