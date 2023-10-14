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
>
> Log in to your AD Domain using -adm account via the Other user option.
>
> Hit ESC twice to change to "Other User" 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/c719b324-8046-423f-ba4d-d4ad1f70b300)


### Deliverable 1: Show the sconfig cmd after setting the network, computer name, update settings, and joining the AD domain. (example below)
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/08c7b052-786a-4101-83f9-adb729fcc801)


### Use RSAT to Manage FS01 via AD02
>
> On AD02, within the **R**emote **S**erver **A**dministration **T**ools **(RSAT)** Feature (which is **not** a Role), add File Service Tools _**and**_ File Server Resource Manager Tools. Make sure you are logged on to ad02 as your AD Domain named -adm user.
>
> Remote Administration in an enterprise environment would likely not be done on the Domain Controller, but rather a Domain Joined Workstation or Server with Remote Server Administration Tools installed.  We are doing to avoid the installation of another server and server administration tools.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/6dc741d7-c6b2-47b6-a3bd-c93127a421c9)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/5599cbdf-07be-412f-b18b-991e50c58e07)


### Add FS01 to All Servers
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/aea22450-d596-48d0-9530-e337d9b336d6)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/a304a9ac-9034-4d53-bcb1-89753fd586d5)


### Deliverable 2. Provide a screenshot that shows that from AD02, you have access to FS01 and AD02
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/ff21f909-0c9d-4f6e-8eba-6367ee21517c)


### On AD02, create the following OU Structure:
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/64277241-70d5-4ee2-9aab-d382c72c8248)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/6d768cb7-6ec7-4c0f-875f-9e6600d6e843)
>
> * Create a new Global security group (Sales-Users) in the Groups OU. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/d876ee08-bbfe-4a86-9428-16eab823db61)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/7d8437b9-445d-4fdb-8e44-11d29cdf2d9c)
>
> * Create two users (Bob and Alice) as standard domain users, in the new SYS255\Users OU
>
> Password: Gu!nea032204(ove  | **Uncheck the password renewal when they log in**
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/fb944f9a-5e23-4f94-b11a-db76da9e3723)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/0bbb237d-1949-4337-895f-c5550a5eb5ca)
>
> * Add Alice to the Sales-Users group
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/323d806b-795b-46b9-a4c1-402913d509d5)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/7acfbb14-6fb8-4a84-996b-4502fdfdd749)
>
> * (What's with the Alice and Bob Users?  See https://en.wikipedia.org/wiki/Alice_and_Bob) 


### Use RSAT to add to FS01 and create a Sales Users share
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/cd5f278d-a537-4cdd-ba57-9afe12db6ed4)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/4acce025-1037-4008-8c98-6a658a585e83)
>
> Although not necessary for simple share management and configuration, the Remote File Server Resource Management Tool is useful for more advanced configuration and is often installed alongside remote management for File Servers.>

### Run the following [Net Shell (netsh)](https://learn.microsoft.com/en-us/windows-server/networking/technologies/netsh/netsh) command on fs01 to open the firewall for managing the File Server
>
> COMMAND: netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/068de4a3-b069-4a07-b790-6b508ec9092f)

### On AD02, Connect to FS01 using File Server Resource Manager to test the command just ran above.  Make sure to select Files and Storage Services -> Servers.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/9f5e592a-0a77-489c-a435-22e1b4f39a1a)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/5d8ebb8b-ed0b-44c9-93a0-fd57667ff7af)


### Deliverable 3:  Take a screenshot of the FSRM and VM banner similar to that below:
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/958a5048-8e17-453d-9a94-cc75968dbb76)


### Create a new share on FS01 using [Server Manager](https://learn.microsoft.com/en-us/windows-server/administration/server-manager/server-manager)
>
> _**Note:**_ An extremely common issue you’ll encounter in MS Window environments are the differences between Local Permissions vs. Share Permissions: 
>
> * Local Permissions (also called NTFS Permissions): Permissions that are applied only Locally (and not Remotely) on the OS, and affects both Local (i.e. via keyboard) and Remote (i.e. via network) account access.
> 
> * Share Permissions: Permissions that are applied only Remotely (and not Locally) to the OS, and affects only Remote (i.e. via network shares) account access.
> 
> * If both Shared & Local Permissions are set, then MOST RESTRICTIVE PERMISSION WINS. #LeastPriledgeRules
>
> Decent [summary](https://blog.netwrix.com/2018/05/03/differences-between-share-and-ntfs-permissions/) here.
>
> Launch [Server Manager](https://learn.microsoft.com/en-us/windows-server/administration/server-manager/server-manager) and create a New Share
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/d4dd3a2d-0331-4d89-b766-d62841e0555b)
>
> Choose the SMB Quick Share option.
>
> Choose the fs01 server, and leave the Select by volume options alone.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/de6c9353-7289-46a2-a66c-cd7d26a814c1)
>
> Create a share named Sales, & take note of the **Local** and **Remote** paths to the share:
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/6ded6262-e7ff-44eb-b076-7973e6fc3b99)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/ca5ab304-9889-4286-8562-2ce7c50494bb)
>
> Then create 
>
> Next & Finish the remaining Configure Share Settings.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/bcfeb1ed-aef3-4af8-8da5-ffcbeeda136a)


### For Customized Permissions, assign the Sales-Users Group created earlier with Full Control Custom Permissions to the share.  Remove "Everyone access to the Share".
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/4ed55ac8-56e0-4818-ac53-6311b2f00575)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/9854901f-c953-429e-9428-cee3f1ec470c)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/bebdc770-47fe-4a17-9623-414bb37a52df)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/68cf3b3b-9677-4f05-924c-4d57f6b4092d)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/30d99821-bce3-45aa-9b70-aa933e84e800)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/3dea5c11-aa7f-49f2-be3b-96f799b978b8)

### Test access for Bob and Alice. 
### Deliverable 4:  Test access to the \\fs01-yourname\Sales while alternately logged into WSK02 as Bob and as Alice.  Provide screenshots showing that Alice can write and read from \\fs01\Sales and that Bob cannot.
>
> User: Alice , Pass: Gu!nea032204(ove
>
> User: Bob , Pass: Gu!nea032204(ove 

### Alice Can Read and Write:
>
> \\fs01-lily\Sales (To look it up on the Folder)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/1040a3df-d0fc-4036-9ea1-da8f190bc3f6)


### Bob Cannot Read nor Write:
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/696100f6-1982-4d6e-80d9-cdc95b5305ee)


## Deliverable 5.  Research and Create a Group Policy to Map the S:\ drive to the 
 \\FS01\Sales share for all users in the Sales-Users group, and then document this process in your tech-journal.  
Provide:
* Screenshot showing your successful gpresults
* Screenshot of the mapped drive
>
> Complete Guide: [Here](https://activedirectorypro.com/map-network-drives-with-group-policy/) 
>
> **Del Later** : [Mir-GIT](https://github.com/mirpag/Tech_Journal/wiki/Lab-07---Server-Core-&-Remote-Administrator-Tools#create-a-group-policy-to-map-the-s-drive-to-the-fs01sales-share-for-all-users-in-the-the-sales-users-group)
>
> First step: 
> * Head to Group Policy Management Console 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/97327da3-334f-47df-b378-76d811888dbb)
>
> Go to SYS-255 Users, Go to USERS,  Click on it to get the options, then click on Create a GPO in this domain, and Link it here. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/38994911-c608-4054-ba75-6280af559166)
>
> Name the new GPO. **Name:**  Sales Drive
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/962c3814-4966-479c-8d7d-4138a74354c1)
>
> To Configure the settings, On the GPO right click and select edit
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/a19a6924-9457-4f9b-afe2-355a095cbe7f)
>
> Navigate to User Configuration -> Preferences -> Windows Settings -> Drive Mappings
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/233e2908-e597-4e09-a825-87aa1c813c24)
>
> Right Click Drive Mappings, Select New – > Mapped Drive
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/a1e1ac83-581c-4b1d-9a00-94f13e19531f)
>
> Configure Drive Mapping Properties 
> * General Tab Settings
> * * In location put the path to the share/folder you want to map a drive to.
> * * Select a drive letter
> * * Choose Update for action
> * * Label as: This is optional but may be beneficial for users.
> * * Click Reconnect Drive
> * * Add Show This Drive
> * * Hit Apply
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/22e754df-9b8f-4b88-8531-813e3aa2b21a)
>
> In Common Tab Settings:
> * Select “Run in logged on users’s security context
> * Select Item-level Targeting
> * Click the Targeting Button
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/d2002a83-cae7-4346-9be5-f7be128d5aac)
>
> Select New Item AND Select **Security Group** then select the OU you want to target
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/283b0ccb-6f66-48e1-bbb5-8c90116c78cb)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/66ea3254-41e5-473e-ba16-86189a2a3d15)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/80d1a75f-2ade-4d06-b480-2f95b107effa)
>
> Hit okay and Apply and Ok again
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/391195e8-0185-4ec6-892b-cccff6ba8d41)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/556a932e-faf8-42d8-8a6f-96b4a1b4bb19)
>
>  Select New Item AND Select **Computer Name** then select then select Wks 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e4a16fbd-45b9-4c01-a808-ca7c6d827db3)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/80cdb4a8-78c6-437e-bd15-3ed00357fe9f)
>
> Hit OK, Apply, then OK again
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/84f3d4f8-898c-47d0-a227-ba28fcae51bf)
>
> Run gpupdate/force on command prompt 
>
> Restart the entire Workstation VM 
>
> Run gpupdate/force on command prompt 
>
> Then go to folder and check to see if the S Drive is there
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/41f5a7c0-492a-4d0e-96f1-76d43b8b3492)
>
> Use gpresult /r to check the results of the updates
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/90945d6a-d727-4158-846e-bcd5a6c031f6)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f8412892-60cc-47a8-8a09-a3465bad3ffd)
































