# SYS255-Module 03 / Linux

## `Notes and Instructions:`

### [Google Module03](https://docs.google.com/document/d/1vYW1Aee8WXW0N4EXmXUFy194yinQUggp9__lIt81HVE/edit)


### **List five common Linux directories and briefly state their purpose:**
>
> What is a directory in Linux?: 
> * In Linux, most of the operations are performed on files, for example, text files or images. Directories (folders) are used to help you organize your files. Think of directories like folders in a file cabinet. They have names, just like files, but their function is to contain other files, and other directories. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/6f8218ad-2d98-45e3-9324-6d5d967c6aa2)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/d6b1b430-e263-4b18-bc20-02669e9e1036)
>
> /home = This is the home directory, it is the default directory and holds the user's personal files.
>
> /var = This directory takes care of the files that change sizes and files that have been added, removed, or changed during operation. 
>
> /bin = The bin contains user binaries or files that can be executable into shell commands such as cd, cp. 
>
> /opt = Optional, or third-party software, or mainly anything that is downloaded and isn't part of the core software system ends up here 
>
> /ect = The etc directory works with system configuration files like log files, or any files required to boot up the software system 
>
> [Website Used](https://www.geeksforgeeks.org/linux-directory-structure/) 


### **Which command would you use to change directories to /etc/sysconfig/network-scripts/?  Provide a screenshot of the command and a listing of the contents of that directory:**
>
> The command and cd were used to enter the correct root directory while ls was used right afterward to list out the contents.
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/40953003-e231-4394-8b12-6ac1c36372ea)
> 
> [Website Used](https://www.geeksforgeeks.org/ls-command-in-linux/) 


### **Figure out how to create a directory called "assignment" within your /home/yourname/sys255 directory.  What command would you use to copy the /etc/hosts file to your new directory?  Provide a screenshot of the tree command executed from your home directory:**
>
> The cd command was used in order to reach the right directory (The sys255 one) and then the mkdir command was used in order to create a directory called assignment. 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/1addb63e-a5af-4057-bf9e-8c0dc5bc9bb7)
>
>
> The pwd command is to see where I am currently in the directory. The cp command copied the host file into the assignment directory, then the cd command was used once again to enter the directory. I then checked using the ls command to see where I was in the host file that was copied.  
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/4c7627e7-6595-482f-80d7-b207d9146d2a)
>
>
> The tree command, which was downloaded earlier in the labs, was able to show the directories and where the assignment was, which is right in between sys255 and hosts
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/9afbc778-e0a1-4acc-84f2-a5e2f99b59f2)
>
> [Website Used](https://www.geeksforgeeks.org/mkdir-command-in-linux-with-examples/)
>
> [Website Used](https://www.geeksforgeeks.org/pwd-command-in-linux-with-examples/)
> 
> [Website Used](https://www.geeksforgeeks.org/cp-command-linux-examples/) 
>
> [Website Used](https://www.geeksforgeeks.org/tree-command-unixlinux/)


### **What are the two major text editors used in Linux?  Provide a screenshot of ~/sys255/assignment/hosts in each of these editors (two screenshots):**
>
> The two major text editors used in Linxux are Vim and Nano. One of these tools can be used, but they both are used to write scripts, configuration files, and create a virtual host. 
>
> Vim comes from the successor Vi, and is now called Vi improved. A lot of people who are experienced with Linux use Vim as it can be challenging to learn. Vim is used to, write, and save documents through the command line through commands or inserts. Nano is a bit newer than Vim, but this text editor is simpler and easier to use. 
>
> **Using Vim:**
>
> This command is to open the host file in Vim editor 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/ca1f7392-170c-4744-91e0-683e6b285f54)
>
> This is the Vim editing open, and using :q! is to get out, along with some other commands Vim uses
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/b0dedb86-87a6-467f-8bd3-ee00d1cee01a)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/326f2b43-42bd-44fc-80a1-0675542bddbc)
>
> 
> **Using Nano:**
>
> typed nano into the command line to reach this file, along with a Nano cheat sheet. using ctrl X helps get out of Nano.  
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/7f798192-abb5-4989-b35b-531965d4b7eb)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/8e69af42-f545-45ae-afe5-e745393ee17e)
>
> [Website Used](https://docs.rackspace.com/docs/command-line-text-editors-in-linux#:~:text=There%20are%20two%20command%2Dline,a%20quick%20note%20for%20yourself.)


### **Which file contains a list of user accounts in Linux?  Use the cat command to provide a screenshot of the contents of this file:**
>
> Using cd and /etc to enter the correct directory as etc holds all of the directory files. the cat command displays all data from the file for the user. 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/b724b456-78c7-4ea2-84a8-90722063296e)
>
> [Website Used](https://www.geeksforgeeks.org/cat-command-in-linux-with-examples/)
>
> [Website Used](https://unix.stackexchange.com/questions/272715/what-does-the-cd-etc-command-do#:~:text=This%20command%20cd%20%2Fetc%20changes,the%20user%20to%20the%20root.) 

### **Which command would you use to create a user account named champlain and set its password:**
>
> The command useradd allows me to create a new champlain account. Including sudo in the command overrides any admin problems so I can use commands without any roadblocks.
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/714a6452-67b0-48a9-9572-a31c37c9868d)
>
> First, sudo su needed to be added in order to enter champlain, since it kept denying entry. The command passwd allows me to include a password for the new user, which will also be called lily360.
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/337d7ee8-2f9a-4dae-8125-84a55fd9af47)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/a0049d82-0f75-467c-842c-215b4b7aa8d1)
>
> [Website Used](https://www.geeksforgeeks.org/useradd-command-in-linux-with-examples/)
>
> [Website Used](https://www.geeksforgeeks.org/passwd-command-in-linux-with-examples/)
>
> [Website Used](https://www.atatus.com/blog/essential-guide-to-sudo-and-su-in-linux/#:~:text=su%20command%20in%20linux%20prompts,privileges%20for%20a%20specific%20command.)


### **Which command is used to search for words or files as a pipe ("|") after a command (example: command : ______ search).  Provide a screenshot where you search the concatenated (cat) output of the file from #5 for your username:**
>
> To search for words or files as a pipe, grep will be used. It helps find text-matching in single or grouped files. ex: ( cat passwd | grep login )
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/94600712-9451-4d77-84d1-f410f337b49d)
>
> [Website Used](https://www.geeksforgeeks.org/grep-command-in-unixlinux/)


### **In your own words, please list out the process for setting a static IP address on CentOS Linux  (you did this in the lab and it is documented in the video and the wiki links)  Provide a link to your tech journal article:** 
>
> [Link to the Linux Lab](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/wiki/Lab_03)
>
> **Steps:**
> * Type nmtui, this allows the user into the Network Manager TUI
> * Press enter on Edit a connection 
> * Press enter again to select the right ethernet (the 192 one) 
> * The IPv4 address needs to be switched to manual
> * Manually add the address, DNS server, gateway, and search domains
> * Change the hostname to dhcp01-(name) 
> * Exit and restart the system
> * Use the ifconfig command to check if everything was configured 

### **What is a shell in Linux?:** 
>
> A shell in Linux is a user program. It provides an interface for the user to use an operating system service. It is like a translator/interpreter, where it converts human-readable comments to something the kernel, (the computer's operating system) will understand. The two types of shell are the Command Line Shell and the Graphical Line Shell.  
>
> [Website Used](https://www.geeksforgeeks.org/introduction-linux-shell-shell-scripting/)


### **What is the difference between su and sudo -i: **
>
> Sudo gives a user permission to execute commands with administrative rights, adding su allows commands with the rights of another user. When it comes to adding -i with sudo, then the user is asking for a session, which runs more than one command as root. 
>
> [Websites Used](https://www.atatus.com/blog/essential-guide-to-sudo-and-su-in-linux/#:~:text=su%20command%20in%20linux%20allows,the%20privileges%20of%20another%20user.) 

### **You know parts of the command you want to use to accomplish something, yet need to know more about the command and what options there are first. Where can you look in Linux to find additional information about a specific command?.  Provide a screenshot where you find more information about the "tree" command:** 
> 
> By applying the command **man** along with the command that wants to be looked up, (for this question it would be tree), this will allow the user to know more about the command and what options are there. 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/d922dece-3197-4157-8738-c859cd707cc3)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/b97e14a5-cad6-4a53-bffb-b929aa2a237a)
>
> [Website Used](https://www.geeksforgeeks.org/man-command-in-linux-with-examples/)

### **What command would you use (be specific) to find out who is logged into the computer right now.  Provide a screenshot.:** 
>
> The command **who** lets the user see who is logged into the computer right now
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/c6428473-d194-40c1-91f1-cf4d401f4adb)
> 
> [Website Used](https://www.geeksforgeeks.org/who-command-in-linux/)



