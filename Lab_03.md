# SYS255-Lab03 /

## `Notes and Instructions:`

## [Google Lab03](https://docs.google.com/document/d/1LGpXyvP85D9X7wkVn7n6JAXeOOywqpy_RI0hSMpja1k/edit#heading=h.4t7nt7wg2rro) 

### Networking dhcp01

> It is very rare that you will find an enterprise that is either fully Windows, Mac or Linux. You will likely find a heterogeneous environment where many different operating systems are leveraged to accomplish the organization's mission.  In this lab, you will configure an operating system called CentOS.  This particular operating system is open source and has been pre-built for you.  Your job will be to complete the configuration steps to make it useful and manageable in your growing enterprise.
> 
> Find dhcp01 Virtual Machine in your vsphere environment, & configure the network so that it is using your internal LAN segment. And don’t forget the Snapshot prior powering dhcp01 on, if you like to have a backup before changing configurations.

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/05b9fa0c-30fa-441e-b9ba-00d64c835472)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/eadda727-8eaa-4ecf-9cf4-3640b1be56e5)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/19109adc-b5a6-4a98-bf8d-81a984cd955b)

> Its default root password is with the other default passwords in Canvas.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/89393f06-7db8-4e3a-928e-852e93ef8244)
>
> https://sites.google.com/a/champlain.edu/cncs-wiki/home/operating-systems/linux/network-configuration describes the process of setting a hostname and IP address, though many students appreciate the nmtui application.  For those having trouble, the following [video tutorial](https://drive.google.com/file/d/159rkSPeDkNa1tEDCzLfifZNbSoiXVGUq/view?usp=sharing) shows the process of setting the networking configuration
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/7431fb18-9456-4ec7-8d21-b06777672232)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/055a32d6-d902-4fb5-a057-7f557b6a6c26)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/0d8dad2b-5790-4502-9a67-0edd34e61852)
>
> Press Enter
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/5f39fe84-9428-4542-8344-131513f2d719)\
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/ed38ff80-8c78-40a2-ad38-3727d313aab6)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/bfed9777-0161-4f6d-ac59-e1232c0f9b94)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/5f28e311-d4de-4329-bfa6-cde92869d753)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/8c5a8bb2-01ba-4fe4-ae79-d74c0746a923)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/748e0d8e-8d27-4609-9502-bfe07ef7b971)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/2bcdbd21-42d4-4496-9de4-ddcc6c526479)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/d9256e81-8bf6-4ab8-b9d5-2802c3c556cd)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/6cd9d4be-2ecb-471a-9230-9ae7f622d63e)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/dd4bfc6d-f166-4e0d-b234-c977ccf33677)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/db041d57-1ae4-4e5e-bf76-b1d596d677ce)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/638c9f25-a245-4765-b42d-2b7d944cf2c9)
>
> Password: lily
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/4d57ecb1-b98b-4022-9711-765ce3271a2d)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/feb3ab4b-5c45-46ce-aff9-11e8400a0cd6)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/6927554c-323e-4053-85b8-cdf3413fb3dd)








> dhcp01 network settings:
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/fe86e1e5-dcc4-45c1-bb62-b1a874610f51)
> 




