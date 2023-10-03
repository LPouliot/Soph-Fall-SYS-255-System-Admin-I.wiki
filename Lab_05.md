# SYS255-Lab05 / AD-DS / Group Policy

## `Notes and Instructions:`

## [Google Lab05](https://docs.google.com/document/d/1MH7rgI3qLM_mO1Tpb3BvzfHZgKp2jXtEgaHyiuyfjB4/edit#heading=h.o4vpv673fhq)


### Objectives:
>
> * Create an organizational unit (OU) in our domain.
> * Create a group policy that enforces various options.
> * Apply settings to the groups and computers in the newly created OU.

### Pre-requisites:
>
> * Lab 4 is complete and is in a happy place.

### Achtung: 
>
> Watch this lab’s firm Due Date. As mentioned in class, the current VM infrastructure will be deleted, and be replaced with newer VMs just prior to the next class for the Assessment. Additionally, since this is a lighter lab, there are no extensions.


### OU Structure Creation
>
> Open up Active Directory Users and Computers (Which is in the ad01-SYS VM
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/0173cd0a-5075-4331-9c2d-7dde156beaef)
>
>
The first thing we want to do is create an organizational unit called "SYS255",& within this OU we will add child OU's for Accounts, Computers, and Groups.>
>
Although the default installation of ADDS provides a structure for Users and Computers, we are adding our own to distinguish the objects we add from those that are included by default.
>
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/7ca83d9e-2168-42ff-b752-c2bb95cf1c17)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/ce4d5853-8f9c-4000-9a67-c14589f1c6db)
>
>
> Here's the completed structure shown below: We are adding Accounts, Computers, and Groups into the folder. Press SYS255 when creating the new folder 
>
> If you make one by mistake, go to view, down to the folder you want to get rid of, hit properties, then object, and uncheck the protected object from accidental deletion, then hit apply and OK.
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/69393530-e5f4-47b6-963e-e219ad05e36d)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/2061f681-d1f3-4268-ad5b-432f7b1a7396)
>
>
> Notice that now this is created, we can right-click and create users, groups, and other domain objects in Active Directory>
>
> All of these objects are defined by what's known as the [Schema](https://learn.microsoft.com/en-us/windows/win32/ad/active-directory-schema), which can be thought of as an instruction sheet/map listing all available pieces in AD. In this case, the schema objects make up a distributed database.
>
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/d1054035-85fb-4e48-925f-f29b2caee968)


### Create Users and Groups
>
> Within the SYS255\Accounts OU, create users Alice, Bob and Charlie
>
> When creating accounts for other users, it is wise to allow them to create a new password at first login.  For purposes of the lab, you can clear this check mark. ALL THE PASSWORDS ARE J@adeGu!nea22&
>
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e41ab01c-bcfe-4a42-8b40-2448c289edb8)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e7319dad-1d0b-4b20-b102-8a95dc7a747d)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/cd631ed0-f035-436f-a0f7-a429236101b1)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/d93fcd43-4fe1-4778-aac6-8ec0e7f92b9d)
>
>
> Drag WKS01 from the yourname.local\Computers Folder to the SYS255\Computers OU.  This will allow us to treat SYS255 OU Computers differently than others.
>
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/4368f9e1-70ee-4424-a152-c093b3b44774)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/c4826453-3ffa-4d84-8474-b65c1cc03fdf)
>
>
> Within the SYS255\Groups OU, add a global security group called custom-desktop with users Alice and Bob (not Charlie) as members. HIT APPLY AND THEN OK
>
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/61502fdd-79fa-49c7-bd52-515a7ccd0a94)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/1175565a-df0b-4960-a2eb-5541e7fbff1f)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/8ea4ab16-ceac-45bf-afa4-0ed507497781)
>
>
> BEST PRACTICE FOR GROUPS: Many times, organizations will have a number of groups defined in their AD domain. For this reason, it is a best practice to have a naming convention that purposefully describes what the groups do.
>
> A lot of times, groups allow or disallow users permission to folders and resources on the network. For this reason, a commonly found group membership is in the form of something like this:
>
> * DepartmentName_RW_ACL or GP_WindowsIESettings_ACL. 
>
> This gives administrators an idea of what the group is for, and who may need to be a member.


### Group Policy - User
>
> Now, let’s create a group policy that defines some User level settings:
>
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/fe61f4bc-474a-473d-8843-2b2fe1d9b376)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/cd0dc283-70ef-4f0e-aece-2bb0946bb698)
>
>
> The following screenshot illustrates the relationship between the OU's created in Active Directory and the Policy hierarchy shown in the Group Policy Management window.  The big takeaway is that the group policy window does not show the contents of an OU like accounts and computers, but allows you to apply policy to them.
>
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/c8264444-aa2b-4936-b399-6350233d3743)
>
>
> Notice how there is already a **Default Domain Policy.** This is what controls that pesky default password expiration and complexity requirements. 
>
>
> Weak Administrator credentials are the root cause for many security breaches!  While the default password complexity rules are good, one should only increase security of credentials.


### Creating a User Policy
>
> Select the SYS255 OU and create a new group policy object (GPO) called sys255-desktop. Once created, right-click on the object and select Edit.
>
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e9c2828b-52fa-448e-bcef-14893281c533)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/a9cf7681-d0d8-4af6-9105-7c38a84e418b)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/987aeca5-a901-4836-9cb6-b48d1cf9384a)
>
>
> Now, this SYS255-desktop Group Policy should only apply to those users in this OU who are members of the custom-desktop security group.  You set this using the security filters section of the group policy.  By default, All Authenticated Users have access to apply and read group policy, we will restrict this through the following steps.
>
>
> **Step 1.** Add the custom-desktop group created earlier to the Security Filter
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f8b81f3d-103a-4a0f-9db1-5b531669dfd2)
>
>
> **Step 2.** Remove Authenticated Users from the Security Filter
>
> For more information on this error message which was a source of consternation among Windows Admins back in 2016, see https://go.microsoft.com/fwlink?linkid=843010
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/3ee2d76e-9877-4654-b851-0abd3373ed91)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/b2d0d219-7b91-433c-9b71-470b9d2ce00e)
>
>
> **Step 3.** Add Domain Computers
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/34113ffa-5118-42a7-8ad2-389aacca7aed)
>
>
> **Step 4.**  Delegation tab -> Advanced (Uncheck Apply Group Policy, Select Deny)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/900ba03b-9c0a-46ba-a93a-1969507d4de9)
>
>
> **STEP 5:** Add Domain Computers again because it gets deleted for some reason before exiting. **UPDATE:** You need to hit Deny on the other list right beside allow and then you won't have to get it open again since it will not be deleted.
>
>
> Once we have defined who this policy applies to, we are now ready to author what the group policy does.
>
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/7bdb4ed3-6c02-4132-862a-c18e51886af4)
>
>
> This is the bulk of the group policy editor on a Windows server where we can define computer and user settings. Remember: COMPUTER settings are applied when workstations turn on, where USER settings apply after users login. 
>
> There are a handful of settings here that we can define and really control the experience of the workstation in this domain. This is commonly used to control things such as, but not limited to: desktop backgrounds, browser settings, password policies, network shares, printers, redirected folders, Microsoft Bitlocker, application allowed list policies, logon scripts, etc.



## Nuking the Recycle Bin
>
> Your users are revolting against the Recycle Bin, so let’s remove it. 
>
> Open up the Wks01 workstation, but we are not using it yet
>
> Find the Remove Recycle Bin icon setting under User Configuration, and click Edit Policy Setting in the group policy editor.
>
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/770e2076-5c83-4c1a-9282-2d5fb7cd7e9a)
>
>
> Enable the Remove Recycle Bin Icon from Desktop setting. Note: Frequently in AD GPO settings, its wording can be tricky, where you enable/allow the removal of a feature/function. Click Apply. Ok, and close the Group Policy editor.
>
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/8c1716d9-e32a-411b-b1b6-1ec3d7fca045)


### Deliverable 1.  
>
> Login to WKS01 as Alice, and your desktop should not include the Recycle Bin.  Provide a screenshot showing both your VM name, the lack of Recycle Bin, and the results of gpresult /r (using Alice's account)
>
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/91526519-50c4-4c65-94d9-8f909f5d7703)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f36b7297-d5d3-4d05-884c-53ac1f290427)



### Creating a Computer Policy
>
> Unlike User policies that are associated with the logged on user, Computer policies are applied before login and affect the entire system and thus any logged in users.


### Disable Last Login
>
> The default display of previously logged on users is widely considered a security vulnerability, particularly in shared systems.  The next policy will turn off the default display of previously logged in users:
>
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/1a655050-9f01-40fb-9959-0af9c5531081)
>
>
> Create and Link a new GPO within the SYS255\Computers OU called DisableLastLogin.
>
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/bda5c605-59c2-40ec-8655-bfaa26c840e6)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/cea00381-df7a-4814-99a0-84f1f48141b3)
>
>
> The Security Filter on this policy should be applied to Domain Computers (not Authenticated Users) similar to earlier.  Then edit the policy so that the "Do not display last user name" is enabled.
>
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/94a04cf8-94b8-4547-8871-d09499cfda84)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/d07421c1-1da3-44f3-9ec3-2bdce1742a56)
>
> Hit Apply and OK
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/ec61e970-d0d9-49b4-b90b-f9f89eb02d61)


### Deliverable 2:  On WKS01, from an elevated domain administrative command prompt, issue the following commands:
> * gpupdate /force
> * gpresult /scope computer /r  
> Provide a screenshot showing the DisableLastLogin Policy was applied.
>
> Even though you may be logged into WKS01 as the -adm AD power account, you still need to elevate your command prompt or powershell session to “Run as Administrator”.  Try right-clicking over the shortcut for command or powershell.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e73fa7ac-1582-4a74-a660-b480b90d38a5)
>
> USERNAME: LILY\Administrator 
>
> PASSWORD: Gu!nea032204(ove 
> 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/52e41a37-7b68-45d2-b03d-8438ec9a416a)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/78544a45-c195-4328-9405-def1a0a4a306)


### Deliverable 3.  
>
> Sign out of WKS01, and provide a screenshot showing the changes to the login screen.  You should no longer see evidence of the last user who had logged in.
>
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/b3873051-0114-43f8-b7b9-000e8f95a094)


### Deliverable 4: 
>
> For your Tech Journal Entry - Create a detailed plan of how to prepare for next week’s assessment. This plan should include a Current Network Diagram (example tool: https://app.diagrams.net) containing at least devices, hostnames, IPs, services, and “cabling”.
>
>
> Every step should be recorded in the lab, what I could do is take every lab and create one massive document so I don't have to switch between lab after lab. (This will also include any extra steps I took or any problems I took care of during the lab). I can also make a separate document that holds all passwords, users, IPs, and other important things that will be used throughout the lab.
>
> To get some help: https://github.com/mirpag/Tech_Journal/wiki/Assessment-1 






