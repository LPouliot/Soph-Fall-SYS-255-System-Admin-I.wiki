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
> Static IP Add: 10.0.5.32 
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

### In Ad02 VM

> Head to Server Manager and click Manage > Add Roles and Features
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/77fa62e8-b752-4336-97f3-644a67560eb8)
>
> **Steps to create the new Role and Feature**
>
> In Installation Type:
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/c032654e-b728-4211-a3d6-0e767facd5fd)
>
> In Server Selection: 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/1af7f5fc-6fda-4dbc-b9e5-2166aa1ffed8)
>
> In Server Roles:
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/9ef968f7-07f4-4dec-bb57-47af02054686)
>
> In Features: 
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/a347a196-4c1e-4efc-988d-87f60a903b80)
>
> Confirm and Install
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/3ce5dbc0-2a86-422c-8d06-f9a9b2c3ee1c)
>
> Result:
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/ee16d2ad-1832-41cc-b5be-6d8a7f4e7a08)


### Post-Deployment Configuration
>
> On the top right, there will be a flag. Click on the Flag and "Complete deployment Configuration
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/4666efea-c3dc-4805-a81f-5321cf096e06)
>
> In Authorization: Continue with Admin credentials and Commit
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/42146038-21db-4e64-8071-4c7618dff1b6)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/07a0dcd8-c7be-41a3-a841-0ddc2c3416c3)
>
> Check DHCP to make sure it is connected to FS01-LILY
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f00a7bd3-3e4b-41de-ae73-d7f707e29e2e)


### Add another Feature 
>
> On the top right, Click on Manage > Add roles and features
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/29b8b46b-c5ec-4eea-9f99-11271a9d08ad)
>
> In Server Selection: saving to AD02 instead
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/b4b17adc-63b9-49fa-b256-c3eee2abcc7d)
>
> In Server Roles: Do not add anything and continue 
>
> In Features: Add the DHCP Server Tools 
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/bfb9cdf5-6de7-46cf-8b1b-5442a1d7d0d3)
>
> In Confirmation: Install
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/6119d4d0-d562-47ab-aa91-ecbcee6a480f)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/ba7a6d55-2186-4457-a242-ba7849216e08)


### Configure DHCP
>
> In the top right corner, select Tools > DHCP 
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/66daa89a-c808-4655-9886-1e20121d59aa)
>
> It will open up a new Window
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/8bd37004-05ec-4a85-9d6b-2db5fe563ab2)
>
> Action > Add Server
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/eaa79040-a8f5-4859-b4db-0dcf7ab72ab7)
>
> Add fs01-lily.lily.local
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/849d4010-4bd0-4b54-9b0e-02dbab0d9dab)
>
> Drop down to IPv4 > Select New Scope
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/84150b34-1261-4b7c-b3f3-0d3e97b0254e)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/02c1a762-e1c8-455c-be43-eac532bfe7f1)


### New Scope
>
> Name Scope name: lily-scope
>
> Description: Making a new scope 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/7152a7f1-c685-4e63-9741-7528d57cf992)
>
> Done in another lab: 
> * Start IP Add: 10.0.5.100
> * End IP Add: 10.0.5.150
> * Length: 24
> * Subnet Mask: 255.255.255.0
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/6d02ff01-fe89-4155-8c16-30e7bfe31bba)
>
> Add Exclusions and Delay: Hit Next do not add anything 
>
> Lease Duration: Leave as is and hit Next
> 
> Configure DHCP Options: Keep DHCP Options
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/9e46908f-a32d-456f-91a6-7646dc8699aa)
>
> Router (Default Gateway): 10.0.5.2  > Hit Add
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/ef4c15fe-0fc1-4386-b742-b359d7f2266b)
>
> Domain Name and DNS Servers: Leave the way it is and hit next
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e1dee91b-6aa1-4abd-aca7-f4992b8beef7)
>
> WINS Servers: Leave blank, hit Next
> 
> Activate Scope: Yes, I want to activate this scope now. AND HIT FINISH
>
> Restart Windows 

## In workstation as a Privileged User, Configure DHCP on the Workstation
>
> Reestablishing the DHCP IP 
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/44fb9305-a229-4fcb-b064-5b8cdc1d4db8)
>
> Change so Obtain an IP address and obtain and DNS server is AUTOMATIC
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/48222029-c3db-46f3-a21e-31ed8f80f62a)
>
> Go to Command prompt and renew the lease! Use: ipconfig /renew
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/b43996de-7fee-4ad2-aaa3-2ed535101455)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/bbe977ac-fb0a-45cd-95b3-bbb2500d332f)


### Deliverable 1.  
>
> Provide a screenshot of ipconfig /all from wks-assessment.  It should show that DHCP is now being provided by FS01 and all network parameters are consistent with those provided by the former dhcp01.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/5d33503a-98f7-437f-a7c0-f4162e89b7de)


### Deliverable 2.  
> Provide a screenshot of DHCP leases that include wks-assessment.
>
> Server Manager > DHCP > Right Click and hit DHCP Manager 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/75f07b6a-3302-47d2-940e-19a1ad15c77f)





