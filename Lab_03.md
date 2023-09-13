# SYS255-Lab03 / Linux

## `Notes and Instructions:`

## [Google Lab03](https://docs.google.com/document/d/1LGpXyvP85D9X7wkVn7n6JAXeOOywqpy_RI0hSMpja1k/edit#heading=h.4t7nt7wg2rro) 

### Networking dhcp01

> It is very rare that you will find an enterprise that is either fully Windows, Mac or Linux. You will likely find a heterogeneous environment where many different operating systems are leveraged to accomplish the organization's mission.  In this lab, you will configure an operating system called CentOS.  This particular operating system is open source and has been pre-built for you.  Your job will be to complete the configuration steps to make it useful and manageable in your growing enterprise.
> 
> Find dhcp01 Virtual Machine in your vsphere environment, & configure the network so that it is using your internal LAN segment. And don’t forget the Snapshot prior powering dhcp01 on, if you like to have a backup before changing configurations.

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/05b9fa0c-30fa-441e-b9ba-00d64c835472)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/eadda727-8eaa-4ecf-9cf4-3640b1be56e5)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/19109adc-b5a6-4a98-bf8d-81a984cd955b)

> Its default root password is with the other default passwords in Canvas.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/89393f06-7db8-4e3a-928e-852e93ef8244)
>
> https://sites.google.com/a/champlain.edu/cncs-wiki/home/operating-systems/linux/network-configuration describes the process of setting a hostname and IP address, though many students appreciate the nmtui application.  For those having trouble, the following [video tutorial](https://drive.google.com/file/d/159rkSPeDkNa1tEDCzLfifZNbSoiXVGUq/view?usp=sharing) shows the process of setting the networking configuration
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/7431fb18-9456-4ec7-8d21-b06777672232)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/055a32d6-d902-4fb5-a057-7f557b6a6c26)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/0d8dad2b-5790-4502-9a67-0edd34e61852)
>
> Press Enter
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/5f39fe84-9428-4542-8344-131513f2d719)\
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/ed38ff80-8c78-40a2-ad38-3727d313aab6)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/bfed9777-0161-4f6d-ac59-e1232c0f9b94)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/5f28e311-d4de-4329-bfa6-cde92869d753)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/8c5a8bb2-01ba-4fe4-ae79-d74c0746a923)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/748e0d8e-8d27-4609-9502-bfe07ef7b971)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/2bcdbd21-42d4-4496-9de4-ddcc6c526479)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/d9256e81-8bf6-4ab8-b9d5-2802c3c556cd)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/6cd9d4be-2ecb-471a-9230-9ae7f622d63e)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/dd4bfc6d-f166-4e0d-b234-c977ccf33677)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/db041d57-1ae4-4e5e-bf76-b1d596d677ce)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/638c9f25-a245-4765-b42d-2b7d944cf2c9)
>
> Password: lily
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/4d57ecb1-b98b-4022-9711-765ce3271a2d)


> dhcp01 network settings:
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/fe86e1e5-dcc4-45c1-bb62-b1a874610f51)
> 


### Adding a privileged user
> Figure out how to add a named user who is a member of the “[wheel](https://en.wikipedia.org/wiki/Wheel_(computing))” group (Linux’s local admin group on Centos).  Hint: The linked video above also shows how to do this.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/feb3ab4b-5c45-46ce-aff9-11e8400a0cd6)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/6927554c-323e-4053-85b8-cdf3413fb3dd)

### Deliverable 1
> Login as the named user (not root!) and attempt to ping google.com, ad01 and fw01.  Provide a screenshot similar to the one below that shows the three successful pings.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/8318042a-4ee6-4184-b22f-a9b946cfda51)

### DNS
>
> Take a look at last week's lab, and figure out how to add A and PTR records for dhcp01 to the DNS configuration on ad01.  Test this by issuing a ping from wks01 to dhcp01 using the undistinguished hostname.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e8363d20-b28c-4bb5-ab92-66f40d63b119)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f9c24478-8d81-4850-8ed2-c0e6925dcbe5)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/69ad6020-18c3-4d5e-aac6-c6cbb3815efb)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/a36102bd-0922-447a-ba88-8301723f8122)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/244200f3-88a4-4883-b9f1-028cdd9aa394)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/7ecac135-a58f-4492-a603-7025d7960301)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/c258ebda-8d40-45d9-bb27-56d4fbe05472)


### Deliverable 2
> Using WKS01, Provide a screenshot showing the successful ping using dhcp01's hostname only (leave off yourname.local).
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f14bf614-f6c1-4c76-9ae6-8e7aab324204)

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/83c38bf9-1f73-488c-9540-3a8f04cbb955)

### Remote Access from ad01
> Systems Administrators will typically manage linux systems remotely via SSH (Secure Shell).  An application called PuTTY was popular for this purpose and can still be optionally installed.  Fortunately, Windows 10 now ships with an SSH client and we’ll use this.
>


### Deliverable 3
> Provide a screenshot that shows a successful ssh session as your named Linux user from wks01:
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/c186190c-01b9-4751-a0da-305a08c097bc)



### Getting around and sudo
> When you login via SSH or locally, you land in the logged-in users home directory (~).  The pwd command shows you this.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f7b4b5b6-69b9-4d5c-a942-71583a3fcab2)
>
> Navigate up to the /home directory and list the contents
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/2d34d700-39d8-4bb8-a544-e012f6a00b46)
>
> Navigate up to the parent directory using a relative cd .. command. It is relative to where you are in the directory structure.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/bc01412e-9856-4f1b-9626-f8652f46a0c4)
>
> long listing of files and directories with ls -l.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/01c846fd-4148-452b-aaf1-571115c61c98)
>
> show the manual page indicating what each directory in the file hierarchy is used for.  man hier.  Read the description of the first level directories. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/47bfae9b-5bf1-452d-9a21-4b5b3ba968ea)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/99f6dbac-a1b7-4905-9316-3246c844d1e1)
>
> Create and navigate to a directory called sys255 in your home directory 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/bd8a20d2-4dc8-4b99-b047-06e6985b3be9)
>
> Try to install the "tree" package as the named non root user.  This should fail because your named account does not have privileges to install software.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/a24d7f9c-87e4-4cdd-80a9-e4a84dfb74a9)
>
> Elevate privileges using the sudo command.  This will only work if you set your named user to be an administrator.  The sudo command run this way will execute a single command as a privileged user then drop you back down to normal permissions.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/6b41e9fc-1d8a-43ff-864a-3155c7e1e72b)
>
> Show the groups your user has been assigned to.  In this case, the wheel group is analogous to the Administrator's group in Windows.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/0bc9cabe-a622-427c-bbc9-0d2b1670d36e)
>
> Become root for an extended time with sudo -i.  This is necessary if you have a lot to do in a privileged state, be sure to "exit" the root shell when you are done.  A second exit will probably close your SSH session.
>
> The whoami command will show what user you are logged in as.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/153887f7-cbb0-4d84-8ad0-03dda551b50a)


### History
> Sometimes it is useful to see the history of those things you've typed at the command line (this works in powershell too!).  Type history to see what commands have been typed.  

### Deliverable 4
> Provide the first 10 commands recorded in your history file:
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/ae1216c2-ae15-41df-a5b5-fc70e93f17c7)

### History 
> Hidden Files:  Go to your home directory and do a normal ls.  Follow that by the ls -la command.  This command lists those hidden files (those that start with a period.) View .bash_history (if it is missing, logout of ssh and log back in again).
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/51f63eb3-b6cf-478f-8c72-20baf1dcd756)
>
>  View .bash_history (if it is missing, logout of ssh and log back in again).
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/1382d3b7-00c1-4fe3-bf79-a202120a9419)


### Deliverable 5.  This is a two-part question:
> What security implications does this file represent?  List at least one pro and one con.  
> * Bash history is super useful as easy to recall the past commands used in the line instead of hitting the up arrow and remembering the order of every command used. However, due to bash history displaying all of the commands run from bash, someone logged into the machine can access and view all of the command history. 
>
> What command is used to clear bash history?
> *  ~/.bash_history will get rid of the bash history file, but in order to get rid of it in RAM too, running the -c command history will get rid of the file completely. 





















