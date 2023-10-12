# SYS255-Lab07 / 

## `Notes and Instructions:`

## [Google Lab07](https://docs.google.com/document/d/1rIn1KooPIOXg7L9RtdQxRpNNoPLiL3z0hkEPvwYSYxA/edit#heading=h.qg0tbd3bytvz)


### Objectives:
>
> * Setup a Windows 2019 Server Core machine to act as a file server.  Use the command line to perform usual local tasks (change the IP, change the server name, etc).  
> * Connect to the new server FS01 from AD02 using RSAT and add File Services.

### Prerequisites:
>
> * Completed Week 06 Assessment (we will build off the existing assessment lab framework for most of the remainder of the term).

### Note: 
>
> * This lab is the first lab in the second half of our course. From this point, it’s time to level up, and as such we will be providing fewer detailed steps going forward. This will require you to use your existing experience and to research items on your own, preparing you for the industry

### Time:
>
> * It is very important that _**all**_ your Windows systems are on the same timezone and have accurate time with respect to one another.  Windows authentication is _**sensitive to differences in time**_. Your assigned VMs have this set, but this is not always the case.  Redmond, WA (home of Microsoft) is in the Pacific Standard Time zone.

### FS01 Requirements
>
> FIRST THING: Actions > Edit savings 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/38103bbf-eb84-402e-98b3-ea83590d3313)
>
> * hostname = FS01-firstname
> * Domain = yourdomain.local ([FQDN](https://en.wikipedia.org/wiki/Fully_qualified_domain_name) = fs01-firstname.yourdomain.local)
> * IP = 10.0.5.8
> * Gateway & DNS IP’s
> * Join the server to your AD domain, after new OS is configured as previous OS’s
> * Connect to new server from ad02 using RSAT and add the File Services Role
> * Create a security group
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/0b5e788a-ba66-4ca0-a6a5-a0e6825b082b)
>
> You will be prompted to setup a username and password. This is the Local Administrator for this server (and not the AD Domain Admin, since it is not joined to your AD Domain yet). Note: be sure to document the userid and password you create.
>
> **Password:** Gu!nea032204(ove
>
>Set the IP address settings and the Server name using the command line: sconfig.  The following screenshot shows what your network configuration and sconfig status should look like.
>
> _( You may notice that your file server receives a DHCP IP address initially (if your Assessment went well). Remember DHCP services are typically for client systems like workstations, laptops and mobile devices.  Well-known services on servers need a static IP address (one that does not change). )_
>
> Selecting 8 (Network Settings) out of the **sconfig** options and then 1
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/6e03b982-123a-4f6e-a4ff-71e56ae084c9)
>
> Setting Network Address to 10.0.5.8
> Subnet Mask: 255.255.255.0
> Default Gateway (Firewall): 10.0.5.2
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f4178e7a-74fe-4e40-b197-c741d28756b3)
>
> DNS IP (AD01): 10.0.5.6 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/c04cf9d9-0460-4d6a-9c5d-39fae840c86a)
>
> Using **sconfig** 
>
> This is before I made any changes to the Server Configuration. I pressed TWO to change the computer's name.
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/33fcd051-7fe3-41f0-b42d-35a1d4a35a30)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f19b218d-7ba7-42e9-b59c-2c0e63ab797b)
>
> Now that it is restarted and changed:
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/286f479c-60c2-481f-ba52-1f25562d8597)
>
> After changing the server name, reboot the server and then join your Active Directory Domain using sconfig's Domain/Workgroup option (it might sit there for a couple minutes)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/607c4f5a-74ce-4ca3-b302-999b055adeff)


















