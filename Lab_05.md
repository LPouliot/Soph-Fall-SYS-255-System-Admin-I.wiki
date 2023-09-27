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
> When creating accounts for other users, it is wise to allow them to create a new password at first login.  For purposes of the lab, you can clear this check mark.
>
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e7319dad-1d0b-4b20-b102-8a95dc7a747d)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/cd631ed0-f035-436f-a0f7-a429236101b1)











