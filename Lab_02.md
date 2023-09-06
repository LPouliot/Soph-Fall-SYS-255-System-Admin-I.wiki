# SYS255-Lab02 / Server 2019, ADDS and DNS

## `Notes and Instructions:`

## [Google Lab02 ](https://docs.google.com/document/d/1UTSJ8Jc44DgDSgP-NFPdQYag-_mfDv8CA4FXQjoozd8/edit#heading=h.2ijma45asmp2)

## Prerequisites:

> ### You should have completed lab01, and WKS01 should be able to ping champlain.edu via the default gateway(fw01) at 10.0.5.2. If not, then best focus on this before moving forward.
>
> ## Any sizable environment needs a Domain Name Server (DNS) so that you don't need to manually associate IP addresses with hostnames.  In Windows environments, you will often find that the DNS Server and a directory lookup service called active directory are combined on one platform.  We will configure such a system on a Windows Server 2019 virtual machine that provides domain name and active directory services for the 10.0.5.0/24 network.


## Server 2019

> ### Find and edit the virtual machine properties for ad01 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/cc87e608-3225-476e-93d0-1f4b391058b9)


> ### Find and edit the virtual machine properties for ad01 by adjusting the network adapter
> 
> ### Server 2019 has already been installed for you. **Start the VM** and configure it as shown in the following instructions. Read -> Plan -> Do. 
>
> * ### Use default settings with the following exceptions
>
> * ### Product Key -> Do this later
>
> * ### Administrator Password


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
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/512e591b-aa1d-4b7f-a8f1-1b4ad6d2606c)

## DNS

> ### After installation and a lengthy reboot, you will find that your ad01 server's network configuration has changed somewhat.  Your DNS server now points to 127.0.0.1 (which is the local loopback adapter for ad01, i.e. it’s pointing back to itself), and DNS queries not handled locally are forwarded to fw01 which will in turn forward to its DNS Server.
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/71098e20-41a5-4d17-a543-a065dde9bc92)

## Adding a DNS Record

> ### The following commands run from ad01 show that we cannot access fw01 by name and only by IP address.  We are going to create a DNS record on our server such that anyone using ad01 as a DNS server (including itself) can resolve the domain name fw01.yourname.local to 10.0.5.2.
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/0bc54ac4-dbe5-45f8-8826-339aa852f0a6)

## DNS Manager

> ### Find and invoke DNS Manager from the Server Manager/DNS/AD01 context menu
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/d00f755e-39f8-4cb6-a3a2-8ec5c8138d97)

## Forward Lookup Zone - yourname.local

> ### Find and expand the forward lookup zone for your new domain
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/ee0022c5-1884-4f36-a46a-8920906d5d47)

> ### You should have an entry for ad01.yourname.  This allows you to ping ad01 by hostname and/or domain name.  We are going to add an entry for fw01
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/40d01e35-6406-40d0-9936-347304fb5567)

> ### When your host is added, the capability to resolve a host by its hostname is enabled.  The reverse is not true.  We cannot get a hostname by IP address until we create a reverse lookup zone.
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/42a70555-1153-425c-acce-5efce1486584)

## Reverse DNS

> ### Add a reverse primary lookup for all IP addresses in the 10.0.5.0/24 Network by selecting the New Zone options from the right-click context menu as shown below.  Use the defaults, and add a Network ID for 10.0.
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/59739ab2-c153-40eb-9933-816eb3b39c5d)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/41076e30-386e-4039-b497-0f6c5e320182)

> ### Create a new PTR record from the A record of fw01-yourname and ad01-yourname by unchecking, applying checking the update PTR record check box, and re-applying fw01's properties
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/545d2718-837b-4231-87d0-7d56767a2ea4)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/a09c4306-08a7-49ea-860e-65c739b2d21a)

> ### The reverse dns entry for fw01 and ad01 should now be in the 5.0.10 reverse lookup zone.  You may need to refresh the view:
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/347bb2bc-a234-4891-8194-6b14c8c9086a)

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/4be29c77-e40d-403f-af63-d0fa889ea0b4)

## Create Named Domain Users on ad01

> ### It is very easy to become confused between local accounts on either WKS1 and AD01 and domain accounts that are available on every system in the domain.  We are going to create a named domain administrator account as well as a named non-privileged user account.  
>
> ### Shared accounts like "Administrator" defeat the principle of accountability, and should be avoided after installation and configuration at all cost! 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/02ef7fe4-5030-4615-bcff-b8415555d7ce)

> ### On AD01, find the Active Directory Users and Computers option. Under the Domain's user folder, add a new User.
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e7a4c9a2-440f-4466-9400-8706056b7a90)

> ### This user (first.lastname-adm) will be a Domain Administrator and will have a distinct suffix (ADM) to show this.
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/968f96d2-bdf9-4ab2-8aac-a37cd563ecb4)

> ### Uncheck Username and Password  (Dots used were Gu!nea032204(love)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/49db9fd0-a7cf-475d-af9e-b06743dde58a)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/757cad4b-2cbe-4f6f-8bf6-1eaa57f7391f)

> ### Add this user to the Domain Admins Group
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/c3c2c4ae-e7cb-4a1e-bea0-a72f4305acac)

> ### Create a non-privileged account (Skip the addition to Domain Admins) for user first.lastname
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/116f8e71-9260-491d-a80d-00818e80b058)

> ### **From this point forward you will login using your AD first.lastname or first.lastname-adm accounts depending on the privileges you need, and not the local accounts.**
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/98e1b243-2356-41ee-ae45-c5f1dbe50b2f)


## Preparing wks01 to join yourname.local

> ### Set wks01's DNS to 10.0.5.5 (ad01's address), since our DNS has those 2 new A and PTR records created earlier

> ### **This is important:** Anytime you have a new system that needs to join the domain, it needs to refer to the domain’s DNS server.  This concept may trip you up in follow on assessments if you neglect this...
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e12197ef-85c0-4236-9b6f-d1b11438da19)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/03117736-4690-4292-9dae-cc916a1eb4be)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/5bd0f820-4474-4284-b292-1aa975257c44)

> ### Now that you are using your new DNS server, we can attempt to ping by hostname.  The following screen shows that you should be able to do a reverse lookup to fw01's PTR record using nslookup.  You can also ping by fully qualified hostname.  You cannot ping by the unqualified "fw01" hostname because we are not a domain joined system yet nor do we have a DNS suffix configured for yourname.local on wks01.
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/015ba9e9-f5e0-4579-957c-98f96f86a37e)

> ### Let’s ping the domain itself.
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/1a788774-e031-4528-ae73-354554ffd774)

## Joining WKS01 to your new domain

> ### If you haven't changed the hostname from the random assigned hostname, do so now.  Call it wks01-yourname. 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/d5b56f3b-1f84-4fd2-a488-7ae3f74de087)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/6be10386-ead7-4176-8055-ba9dffc76a29)

## Deliverable One: 
> ### On AD01, find the Active Directory Users and Computers App, and provide a screenshot showing that WKS01 has been successfully added to the domain.
> ### Though you may be tempted, do not add entries to "Computers" manually.  AD will add them automatically when a successful join has been made.
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f3a24457-d022-492f-bb30-92965993d460)

## Deliverable Two: 
> ### On AD01, select the two new users you have added and provide a screenshot.
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/4a74f93f-6821-44ec-b815-219fbea678e9)

> ### After the WKS01 has joined your Domain, we need to make sure we login to the system using our newly minted regular domain user credentials (and not the -adm account).  Make sure you are signing into your Domain and not the local workstation.
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/a3a96298-9426-4c0c-a632-a4b846080fd8)

## Deliverable 3.  
> ### From powershell or a command prompt on WKS01, provide the results of the following commands in one screenshot:
> * * ### nslookup 10.0.5.2 (this will perform a reverse dns query)
> * * ### nslookup fw01-yourname (this will query by host name)
> * * ### nslookup yourname.local (this will find the domain's DNS server)
> * * ### whoami (this will show that you are logged in as DOMAIN/User
> * * ### Hostname (this will show the name of your workstation)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/325501b7-54c8-4c0e-910f-83e498d170d4)

























