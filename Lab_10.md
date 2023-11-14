# SYS255-Lab10-1 / Powershell Scripting

## `Notes and Instructions:`

## [Google Lab10-1](https://docs.google.com/document/d/1WHxibnubLYepDG8s-87uKMyL3SHftgq8A5Wh4GC_aSA/edit)

## Prerequisites:
> 
> * We will be using both your AD server, File Server, and WKS.

## Note:
> 
> * The notion of Windows vs Linux Administration roles is somewhat antiquated.  Tech pro’s in today's competitive workforce need to be familiar and multi-lingual in terms of scripting languages used on Linux and Windows platforms.  
> 
> * This week you will take a tour of the Windows side of scripting.


## Lab:

## `Invoking Powershell`
> 
> * The easiest way to start Powershell is to launch it from the start menu.  You can also type Powershell at the command prompt.  The following shows starting Powershell as a limited user and also from the command prompt.  Try both.  We will be using an unprivileged account on WKS unless otherwise specified. 
>
> Note: if you are logged in as an unprivileged user and you attempt to "run as" Administrator, you may be tripped up by a notification that the Administrator has blocked the application.  This is ok.  But if you want to change this behavior, go to the end of the lab and there is a solution there.
>
> Be logged in as Alice through the workstation VM
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/143b089b-010e-45dc-85f7-d80484a459cc)

## `Path, shortcuts, command completion, and history`
>
> You will find that many of your Linux bash shortcuts and commands will work in Powershell.  The Powershell designers have created "aliases" so that commands like ls, pwd, cd ~, history will all work on windows. Powershell is an object-oriented scripting language.  To access the path string from the environment object, note the first command in the illustration.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/4de21c15-c73c-461a-b59f-556cbcd5282a)
>
> `Write-Host:` This cmdlet is used to write customized messages to the console. It's primarily used for producing output that is meant to be seen by the user.
>
> `$env:Path:` This is a way to access environment variables in PowerShell. The Path environment variable typically contains a semicolon-separated list of directories that the system uses to locate executable files.
>
> Write-Host cmdlet is used to display output to the console. The statement Write-Host $env:Path is displaying the value of the Path environment variable.
>
> `cd:`stands for "Change Directory," and it is used to change the current working directory in the PowerShell session.
>
> `pwd:` stands for "Print Working Directory," and it is used to display the current working directory in the PowerShell session.

## `Looping`
>
> The following code sequence shows assignment of the $env:Path string to the $mypath variable, followed by the conversion of that path to an [array](https://docs.microsoft.com/en-us/powershell/scripting/learn/deep-dives/everything-about-arrays?view=powershell-7.1) using the [split](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_split?view=powershell-7.1) operator.  Once we have the array, we loop through it using the [Foreach](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_foreach?view=powershell-7.1) method.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/1a777ade-0f48-4b44-818a-1a80ce06cbe5)
>
> the statement $mypath = $env:Path is assigning the value of the Path environment variable to a variable named $mypath
>
> foreach($item in $mypath.split(';')) is a loop construct that iterates over each element produced by splitting the string stored in the variable $mypath

## `Aliasing and Get-ChildItem`
>
> The following screenshot further illustrates the object-oriented nature of Powershell.   The legacy dir and ls commands really point to a Powershell "[cmdlet](https://docs.microsoft.com/en-us/powershell/scripting/developer/cmdlet/cmdlet-overview?view=powershell-7.1)" called [Get-ChildItem](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem).  If the **object** contains **other objects**, it can be **enumerated** (To count or list one by one. For example, an enumerated data type defines a list of all possible values for a variable, and no other value can then be placed into it).
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/134fbe4b-ab05-4b39-b0ef-72bd92ce4b74)
>
> alias command is used to create aliases for cmdlets or other commands. An alias is essentially a shortcut or alternate name for a command. The statement alias dir is creating an alias for the Get-ChildItem cmdlet, which is used to retrieve the items in a specified location.
>
> alias | findstr Get-ChildItem is a command that retrieves information about aliases (using alias) and then filters the results to find aliases that contain the string "Get-ChildItem" (using findstr
>
> findstr command, which is similar to grep in Unix-like systems. It searches for lines that contain the specified string, in this case, "Get-ChildItem
>
> |: This is the pipeline operator, which passes the output of one command as input to another
>
> alias | findstr Get-ChildItem, you are looking for aliases that include the string "Get-ChildItem" in their definition. This can be useful if you want to see if there is an alias for the Get-ChildItem cmdlet or if you want to find aliases related to a specific cmdlet or command.
>
> ls Env: is a command that lists the environment variables. The ls command is an alias for Get-Item and is used to retrieve information about a specified item. In this case, Env: is a PowerShell drive that contains environment variables.

## `Create your own Alias`
>
> Here's a common alias used in Windows by those who grew up with Linux. Note the error when the Linux admin types in ifconfig. Setting the alias this way only lasts for the current session.  If you want one to be persistent, you need to research Powershell profiles. 
>
> **_His showed up the red, but the photo below it is mine as it didn't show the red_** 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/416768d1-3d17-4841-9ea1-146857146fd8)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/17d61f2b-c969-4299-8fbc-e9c2a6fc2ee4)

## `Deliverable 1.`  
>
> Create and demonstrate your own alias other than ifconfig.  Provide a screenshot of the alias creation syntax and execution.
>
> [Where I got the command and other cool things about Alias](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/set-alias?view=powershell-7.3)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/316097c7-dff5-47a9-b0b8-46f551ea1c93)
>
> Created a new alias that uses the name List and executes the Get-ChildItem command.

## `Creating a Script`
>
> Take the list of servers (servers.txt), and Powershell file(servers.ps1), you may wish to have windows explorer show file extensions.You will notice right away when executing the script via ./servers.ps1 that there is an error.  You have to configure windows to allow Powershell scripting.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/fafb5718-0f7f-4eee-8c0b-1fe6b0af1b8c)
>
> mkdir scripting ; cd scripting ; notepad servers.txt performs a sequence of actions in the following order:
> * `mkdir scripting:` This command creates a new directory (folder) named "scripting" in the current location.
> * `cd scripting:` This command changes the current working directory to the "scripting" directory that was just created.
> * `notepad servers.txt:` This command opens the Notepad text editor with a new or existing file named "servers.txt" in the "scripting" directory
>
> **_This image below is supposed to show what is in the file._**
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/369859b1-1413-4fcc-92a2-e6f377b7b90f)
>
> $servers = Get-Content .\servers.txt is assigning the content of the file "servers.txt" to a variable named $servers
>
> foreach($server in $servers) is the beginning of a foreach loop. This loop iterates over each item in the collection assigned to the variable $servers, and in each iteration, it temporarily assigns the current item to the variable $server
> * `foreach:` This is the keyword that starts a foreach loop.
> * `($server in $servers):` This part defines the loop. It says, "for each $server in the collection $servers, do the following."
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/287efa8b-2375-41b5-9145-db7edd82b121)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/36284691-34f5-45fa-9b5f-c4ceb78868cc)
>
>
> Adding script to the servers.ps1 notepad so it runs the same way as the server.txt file that I modified above. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f71204af-760a-4476-bad7-76a9237e78cf)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/ada49184-9075-430b-95a5-9b645b1051ae)

## `Deliverable 2.`
>
> Extend this script to ping each server in the list one time. Provide a screenshot showing the syntax and output of your script.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/b8632ef3-30ec-4b1a-9be5-eac2f0c77e21)


## `Parameters`
>
> The script, as created, has a flaw in that the path and file name of the servers.txt file are "hard-coded", as opposed to being dynamically passed in as a parameter.  Take a look at the following program, and then extend servers.ps1 to accept a file path as a parameter.
>
> First, make the params.ps1
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e110f811-74d5-45b3-a4ce-bfaf6decfa50)
> 
> First write out the script, it's gonna take whatever it pulls and turn it into a string called $thing
>
> Then it shows the command pulling the -listofthings from the .\servers.txt
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/5509c4ba-38fa-4ae2-9c6f-6b153005c7c8)
>
> Consider the following set of DNS Resolution Commands:
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/ca4433eb-03ca-4690-8ad3-6881c269fb25)


## `Deliverable 3.` 
>
> Write a script that takes two parameters that include the DNS response Type and a file with a list of hosts. Your output should look similar to the following.  You may need to conduct some research to see how to pass more than one parameter.  Provide a screenshot of your syntax and execution output.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/b63c7d8c-e678-480a-9740-77dc9580dc2c)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/169d05ba-f121-4292-a081-b2c7b1fc46fb)

> ## `Remote Powershell`
>
> Move over to your AD Server (Windows Server) and open up a Powershell prompt.  Though Windows does not natively support SSH for remote access, Powershell can be invoked remotely using PSSession.  Refer to the following screenshot.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/2d5345ef-63fe-4a3b-b576-8255aea0146b)

## `Deliverable 4.`  
>
> Provide a screenshot that shows a remote PS-Session and the command of your choice on FS01.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/459487f8-1b70-42ea-b6bb-dbe745d78f76)


## `Deliverable 5.`  
>
> [Some stuff about ScriptBlocks](https://www.educba.com/powershell-scriptblock/)
>
> The following command shows how one can just launch a command remotely without having an interactive session.  Explore the -ScriptBlock Option and provide a screenshot showing your own command launched on FS01.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/481c8341-7aae-4797-bc23-4a2b5252091d)

## `Deliverable 6.`
>
> Using Powershell on AD, figure out how to add a single user to Active Directory, and then how to add that user to a domain group that you create.  Provide a screenshot that shows the command syntax and execution w/ response.
>
> [New-ADUser](https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-aduser?view=windowsserver2022-ps)
>
> [How to Add User to Group in PowerShell with Add-ADGroupMember](https://lazyadmin.nl/powershell/add-user-to-group-add-adgroupmember/#:~:text=To%20add%20users%20to%20a,groups%20to%20an%20AD%20Group.)
>
> ### Before Steps: Run Powershell as Administrator 
>
> ### Step 1: Create a New User
>
> COMMAND:
> * New-ADUser -SamAccountName "LilyAccount" -Name "Lily" 
>
> `SamAccountName:`  Specifies the User Login Name
>
> `Name:` Specifies the full name of the user
>
> `AccountPassword:` Specifies the password for the new user
>
> `Surname:` Specifies the surname (last name) of the user
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/37f9b07f-bd4c-4454-99b8-83ded4367089)
>
> ### Step 2: Create a New ADGroup
>
> COMMAND: 
> * New-ADGroup -Name "LilyGroup -GroupScope "DomainLocal"
>
> `Name:` Specifics the common name of the group
>
> `GroupCatergory:` Specifies the category of the group
>
> `GroupScope:` Specifies the scope of the group
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/aaa3e3ca-fa08-4f83-b6a0-f820cd51c936)
>
> ### Step 3: Add New ADGroupMember
>
> COMMAND: 
>* Add-ADGroupMember -Identity "LilyGroup" -Members "LilyAccount"
>
> `Identity:` Specifies the group to which you want to add members
>
> `Members:` Specifies the users (or groups) wanting to add to the group. Can provide multiple members by separating them with commas.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/bca3d099-17fd-4bd6-8a15-b6c13e3d3a77)
>
> ### Step 4: Varify Member 
>
> COMMAND:
> * Get-ADGroupMember -Identity "LilyGroup"
>
> Varifies the group and displays:
> * `name`
> * `ObjectClass`
> * `ObjectGUID`
> * `SamAccountName`
> * `SID`
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/8c0807b2-ffda-4d04-b119-88ee7c49e144)
>
> ### The Entire Pic (Don't mind the red I spelled something wrong)
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/96a2e937-c376-4cad-9b26-c05f675238ef)

## `Deliverable 7:`  
>
> If you try the PS-Remoting commands against your workstation, it may fail due to firewall and other issues.  Research the problem and see if you can resolve them.  Take a screenshot of remote command invocation from AD to your workstation.
>
> ### Before Steps: Go back to WKS02 VM
>
> ### Check PowerShell Remoting Configuration:
>
> Ensure that PowerShell Remoting is enabled on the local machines. Can enable it by running the following commands in an elevated PowerShell session:
> * Enable-PSRemoting -Force
>
> ### Credentials and Permissions:
>
> Check to see if there are valid credentials and that the account and has the necessary permissions on the remote machine using the command:
> * Enter-PSSession -ComputerName WKS02-LILY
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/7a544cfc-e9b1-455d-9a5e-87dae1523ea4)



