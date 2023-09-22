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
> command passwd (bob as the passwd) 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/fc830d61-7a5b-4279-97dd-b202c37a4d16)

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
> D: indicates the type of file in this case it is a directory >
>
> rws: the permissions for the owner of the file (which are read, write and execute)
>
> first ---: Indicate the permissions for the group
>
> last ---:  Indicate the permissions for "other". People who are not in the group and not the owner of the file. People don't set their other permissions correctly and people can easily gain access to things that should not be able to. 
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
> 













