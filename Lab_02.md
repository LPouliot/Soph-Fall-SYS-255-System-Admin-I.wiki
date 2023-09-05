# SYS255-Lab02 / Server 2019, ADDS and DNS

## `Notes and Instructions:`

## [Google Lab02 ](https://docs.google.com/document/d/1UTSJ8Jc44DgDSgP-NFPdQYag-_mfDv8CA4FXQjoozd8/edit#heading=h.2ijma45asmp2)

## Prerequisites:

> ### You should have completed lab01, and WKS01 should be able to ping champlain.edu via the default gateway(fw01) at 10.0.5.2. If not, then best focus on this before moving forward.
>
> Any sizable environment needs a Domain Name Server (DNS) so that you don't need to manually associate IP addresses with hostnames.  In Windows environments, you will often find that the DNS Server and a directory lookup service called active directory are combined on one platform.  We will configure such a system on a Windows Server 2019 virtual machine that provides domain name and active directory services for the 10.0.5.0/24 network.


## Server 2019

> ### Find and edit the virtual machine properties for ad01 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/cc87e608-3225-476e-93d0-1f4b391058b9)


> Find and edit the virtual machine properties for ad01 by adjusting the network adapter
> 
> Server 2019 has already been installed for you. **Start the VM** and configure it as shown in the following instructions. Read -> Plan -> Do. 
>
> * Use default settings with the following exceptions
>
> * Product Key -> Do this later
>
> * Administrator Password


> ### **Make sure that the Administrator password you provide for ad01's local administrator is a strong password, and that you remember it, otherwise you will need to change it later or do a reinstallation.**  

> ### **This local password will end up being the Domain Administrator's password!** 
> ### Gu!nea032204(ove 


## Host and Network Configuration

> ### If it is not already running, find and invoke the server manager from the start menu
> ### Ignore prompts for installation of the server admin center, this is something that will be explored in subsequent courses.

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/3dbeedb2-4692-4317-a42c-71ec097cf3bc)

> ### The Local Server Manager is probably the easiest way to begin the configuration changes
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/b9a47d95-4c7c-4e69-a621-9f831a197a86)

> ### Another way to change Ethernet adapter options for IPv4 properties is via the network icon on the bottom-right in the task bar. 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/bdb4f7e3-c772-4fba-ba71-318c9b24896e)

> ### Set the following:
> ### IP Address:  10.0.5.5
> ### Netmask: 255.255.255.0
> ### Gateway 10.0.5.2 (Make sure fw01 is running).
> ### DNS 10.0.5.2

> ### Steps: 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/7ab4125c-28b8-45ad-b761-41a96fbe08d4)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/293c9bce-9364-46a6-84f0-1ee2260b7e67)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/0eebb3fe-f66b-40d2-90c2-067fa883d6b1)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/29022a40-7910-4c13-9b90-ae7dd2ff2a74)

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/5489e26f-e30c-431a-896c-8d0162792982)

> ### After all of that, Restart 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/dea7b3f3-b7be-4399-ae82-ac251ba935b5)
 
> ### After reboot, it should look like this 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f4674e73-99bd-4314-98f0-32502871ad08)

 > ### Change the name to ad01-Lily
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/fe8c7692-6e4f-4bca-b85d-d48d012e0516)


## Check Networking

> ### Using a command or powershell prompt, double check that your hostname has been set and that you have external connectivity
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/dcc96458-3bc9-465f-bf64-e08cdb80a591)
> ### Make sure WAN and LAN is configured correctly (1st Lab) just to make sure they are correct, especially when the firewall doesn't know where to go when pinging Ex: google 


## Installing the ADDS Role

> ### Open Server Manager.  From the Manage menu, Select Add Roles and Features
> ### Select Active Directory Domain Services->Add Features.  Pick Active Directory Domain Services
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/38a2b97e-6165-46b7-905d-c0e5aa7f2346)

> ### Choose the restart destination server option, and select yes on the confirmation dialog.  
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/3198fecf-ec0d-41b9-8da7-b0c8685b08d8)


## Promotion

> ### After installation, we need to configure our server to be the primary domain controller for our domain (yourname.local).  Select the link to Promote this server to a domain controller.  Make absolutely sure you have set the hostname before moving forward with promoting this system.
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/68237859-fa09-46ec-a915-388bfbe0d0a5)

> ### We are going to create a new forest.  Name this forest yourname.local, where yourname is your first name.
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/25dc63a8-059b-4851-8dba-561825891ff9)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/2fa34ec5-ed86-4eec-a60e-7592d7fd776f)

> ### Enter a DSRM password.  This password is used to recover the directory in case of error.  You would use it in production if things went terribly wrong. **PASSWORD: Gu!nea032204(ove** 

## DNS Error

> ### Because we gave our environment a .local top level domain(TLD), an error is indicated during installation.  Valid top level domains are domains like .com, .gov, .edu, .net.  Because this is an internal domain, we will leave it as is.

> ### Installation will take a few minutes and a reboot.  When you log back in, you will be logging in as the Domain Administrator (with credentials in Active Directory) as opposed to the Local Administrator (credentials stored locally within Windows OS credentials & not in AD domain credentials).

> ### Pro Tip: This frequently trips up newer admins, the difference between the 2 admin accounts since they both have “Administrator” as their account name. 

> ### Please note this difference: Domain Admins have power over items within an AD domain, whereas Local Admins have power over items within the singular installed OS and not within AD. 

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/5b43e339-2bee-4372-961a-920bd44e2446)



















