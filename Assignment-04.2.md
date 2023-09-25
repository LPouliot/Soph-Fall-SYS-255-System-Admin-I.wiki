# SYS255-Module 04 / Linux File Permissions 

## `Notes and Instructions:`

## [Google Module04.2](https://docs.google.com/document/d/1Rq6f_kxW1rLX2G0KxeNF8OsWDl9qsdqbPbRm5fSL_ZI/edit#heading=h.tmir6mzdfysa)

> An understanding of basic linux linux user, group and file permissions is necessary to build, deploy and secure linux systems.  
>
> This companion video and our friends at google should provide enough information for you to properly secure the /accounting and /management directories on dhcp01.
>
> Watch the [file permissions video](https://drive.google.com/open?id=1Ik1D2q3U1UK0SnsT51dQCxB-gfklBaPh) and create the users, directories and groups described in the video. 



>  ### Create a new user called Fred, and two new groups called Marketing and Management.
>
> * Bob and Fred should be in the Marketing Group.
> * Alice should be in the Management Group.

> ### Create directories /marketing and /management.
>
> Solve the following file access control issues:
> * 1) Only the marketing group should have access to a file you create called /marketing/newproducts.txt
> * 2) Bob and Fred should be able to see newproducts.txt, but only Fred should be able to modify the file (chown)
> * 3) Alice is the manager.  The new file, /management/bobreview.txt should only be accessible to Alice and the management group

***

> ### SSH to DHCP on wks01 
>
> use command adduser
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/c9652a97-070f-49d5-9b7b-7bd0a4a0ea07)

> ### Giving Bob a password 
> 
> command passwd (bob as the password) 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/fc830d61-7a5b-4279-97dd-b202c37a4d16)
>
> Giving alive a passwd (alice is the password)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/1d4f2f95-5034-4b4f-a84f-8ebf825b7415)
>
> Giving fred a passwd (fred is the password)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/9be58dab-50ac-440c-8aaf-2284d6f36840)



> # Using ls 
>
> Using ls and /home lets you see all of the users!
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/8f6d8032-a9f6-4cc4-9e1f-5e2cae8f78b6)

> ### ls -ld
> 
> -ld command lets you see the permissions for a directory. Doing this command in the "bob" directory lets you see the permissions for that directory
>
> The first alice is the owner of the file, the second alice is the group the file is in
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/b720ef9b-7d14-44e2-95b2-dfd32e0d5e29)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/7a46ef1f-2eb3-4dd8-b380-cc40ac4b3832)


> ## More about file permissions
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/edd124b1-fc58-4889-a03f-d53e5c69a683)
>
> **D:** indicates the type of file in this case it is a directory >
>
> **rws:** the permissions for the owner of the file (which are read, write and execute)
>
> **first ---:** Indicate the permissions for the group
>
> **last ---:**  Indicate the permissions for "other". People who are not in the group and not the owner of the file. People don't set their other permissions correctly and people can easily gain access to things that should not be able to. 
>
> Good link used to [understand the permissions](https://www.pluralsight.com/blog/it-ops/linux-file permissions#:~:text=Change%20Linux%20file%20permissions%20with,also%20presents%20potential%20security%20risks.) (Thanks to Hanne who gave the link!) 


> ### Making the Groups and adding the new users 
>
> New group called Marketing and add fred and bob
> 
> usermod -a(append)G(Group) 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/35248083-c103-4ed1-8939-0feac65f13b0)
>
> New group called management and add alice
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/9ac3cb26-3e9a-4dd4-8f2c-c13e77cd1577)


> ### Directories 
>
> Create directory /marketing
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/9660f316-acfd-427d-87c7-3738812b100e)
>
> Create directory /management
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e6fadf96-afaf-4406-92cf-ef7052113d23)
>
> Using ls -l / to check the directories in the root were made
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/63a9b1be-58f5-4094-82ae-53885f2aa03d)


> ### Using Alice 
>
> Use su to reach alice, use cd ~ to get out of root and pwd to check your location
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/de21686a-c755-4e1f-aeec-a52b6a429ad0)
>
> Create an alice.txt file within the alice directory. do ls -l and not ls -1, I made that mistake before I corrected it 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/740ee4d1-86a8-4f9f-9a6d-fc9f40e3c13b)

> ## Check to see if user to bob can access the alice file. The access should be denied!
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/77ecb1cc-2462-4570-938c-b2eabcb093dc)


> ### Checking permissions in the Marketing group
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/d7fe1de3-0b25-4029-b123-3d69aa8c2a62)
>
> Make a file in accounting and then to see if alice has access to the file 
>
> Alice has access to the file, which is not what is wanted and it needs to be fixed.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/a8d1d130-5688-47ea-b772-bdcee695774a)


> ### Change Ownership of the Marketing Directory, so only fed and bob can access it
>
> changing it so that the group is marketing and not root
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/88c54d57-7159-401a-8264-ab2ec66d5004)
>
> Use chgrp to change the group, the goal is to apply the marketing group to the marketing directory
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/fd5cf0c5-2d11-4808-9353-06222ebef14d)
>
> Checking that the group has changed to marketing, the owner should still be root.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/351de4a5-6eba-40c8-8330-d998570f41c4)
>
> Checking to see if alice is able to write a file, alice should not be able to 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/bd0981bd-d41b-4484-a9e4-4a4f8e5e417d)


> ### Change the permissions so that the group is able to write in the marketing
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/71d8eb5d-4993-4b80-9cc5-7586da626034)
>
> Since fred is in the marketing group, he should be able to write a file to the directory
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/1708ad19-a3a7-4752-b438-80720b808d16)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/cd1f2284-cef2-450b-b16c-cfcaa5df70ee)
>
> Take away all other used permissions ( chmod o-rwx /marketing )
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/1d4f9574-2fdc-49f9-b59b-2641f0d0ba31)
>
> Use id to see where you are in the groups 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/759827d1-f2dd-46a5-93c7-22ef109819e9)


> ### Only the marketing group should have access to a file called /marketing/newproducts.txt
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/5af9f908-9b06-41ee-ad98-3d817f044d41)
>
> Alice cannot access these files since she is not in marketing
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/006020d1-50d3-4498-9465-c5f1ec3459b3)
>
> Bob should be able to see the file because he is in the marketing group
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/da93bd11-5a1c-4d17-bcc2-91b0e59d4491)
>
> Fred should be able to use the cat command as well
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/2aa1ca4b-588f-4cd6-8481-3b2155c568f4)


> ### Changing it so the marketing group can read, write, and execute the file, while others have no permissions. 
>
> Add permissions for the group 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/40025670-7f4b-4250-bdc9-620204b0910d)
>
> Denying access to other users
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/99fdb9bd-73dc-4b58-a53d-493f95cc599e)


> ### Adding something to the file so it is easy to read!
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/9c8a9e32-7dc8-445b-a31b-382cc1d9375a)
>
> Bob and Fred should be able to see this, but not Alice
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/133c6eba-a687-4c66-bd7b-7e026e0238d8)


> ### Bob and Fred should be able to new newproducts.txt but Fred can only modify 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/3310319f-8442-4886-a569-4cef054b5bdf)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/47206bda-7670-49c4-afb3-74c0362edbfe)


> ### Alice is manager, so she has to view the new file called /management/bobreview.txt. Only Alice and the management group can access 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/eadc61ff-4833-44cf-8fe6-9a3467667855)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/1bb35953-8a4f-4f30-b434-c01a2da30fcc)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/3cacb373-93a5-42ec-9918-199d8e1ff74f)
























