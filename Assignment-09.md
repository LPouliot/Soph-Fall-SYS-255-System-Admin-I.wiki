# DCHP IS DOWN

## `Notes and Instructions:`

## [Google Module09](https://docs.google.com/document/d/1TamaZzPurmx8PbJB4gBksXwSpHmUF_shMU2DLnVRsSk/edit#heading=h.qn1zevreyh2)

***
### Problem 
> 
> The DHCP server had a catastrophic failure, having been stolen from the server room!
> 
> User workstation is unable to login to the domain.  Alice, the CIO, is very concerned and she needs it taken care of ASAP TODAY!!
> 
> Alice wants the DHCP deployed on a Windows member server, and it needs to work exactly the same way as the old DHCP server.

### HINT
>
> Temporarily assign a static IP address. Server role on FS01. Remote Management feature to manage FS01. 
>
> Static IP Add: 10.0.5.8 
>
> Gateway: 10.0.5.2
>
> DNS Server: 10.0.5.6
>
> Search domains: lily.local
>
> Subnet: 255.255.255.0 

### Labs:
>
> [Lab-4](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/wiki/Lab_04)


## In workstation as a Privileged User:
>
> Reestablishing the DHCP IP 
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/44fb9305-a229-4fcb-b064-5b8cdc1d4db8)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/95a9ba11-b1c7-4789-9ab0-f5c2dbea5720)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e2af41aa-e900-44f6-a3e2-e91b446c3c07)


### In Ad02 VM

> Head to Server Manager and click Manage > Add Roles and Features
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/77fa62e8-b752-4336-97f3-644a67560eb8)
>
> Steps to create the new Role and Feature
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/c032654e-b728-4211-a3d6-0e767facd5fd)
>
> In Server Selection: 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/a6d32528-2e77-4531-9437-2e4ffbb3e1fa)
>
> In Server Roles:
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/ffce84dd-b186-4354-b37f-413dadb5a542)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/6160a21b-66ac-42ed-9a8f-f991ada9e534)
>
> In Features: Looks like DHCP Is already installed
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/d5ec26fe-4097-4de9-9839-5ca93bcda848)
>
