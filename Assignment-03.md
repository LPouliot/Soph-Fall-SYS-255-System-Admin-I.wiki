# SYS255-Module 03 / Linux

## `Notes and Instructions:`

### [Google Module03](https://docs.google.com/document/d/1vYW1Aee8WXW0N4EXmXUFy194yinQUggp9__lIt81HVE/edit)


> ### List five common Linux directories and briefly state their purpose: 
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


> ### Which command would you use to change directories to /etc/sysconfig/network-scripts/?  Provide a screenshot of the command and a listing of the contents of that directory: 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/40953003-e231-4394-8b12-6ac1c36372ea)
>
> The command and cd were used to enter the correct root directory while ls was used right afterward to list out the contents.
> 
> [Website Used](https://www.geeksforgeeks.org/ls-command-in-linux/) 


> ### Figure out how to create a directory called "assignment" within your /home/yourname/sys255 directory.  What command would you use to copy the /etc/hosts file to your new directory?  Provide a screenshot of the tree command executed from your home directory: 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/1addb63e-a5af-4057-bf9e-8c0dc5bc9bb7)
>
> The cd command was used in order to reach the right directory (The sys255 one) and then the mkdir command was used in order to create a directory called assignment. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/4c7627e7-6595-482f-80d7-b207d9146d2a)
>
> The pwd command is to see where I am currently in the directory. The cp command copied the host file into the assignment directory, then the cd command was used once again to enter the directory. I then checked using the ls command to see where I was in the host file that was copied.  
>
> [Website Used](https://www.geeksforgeeks.org/mkdir-command-in-linux-with-examples/)
>
> [Website Used](https://www.geeksforgeeks.org/pwd-command-in-linux-with-examples/)
> 
> [Website Used](https://www.geeksforgeeks.org/cp-command-linux-examples/) 


> ### What are the two major text editors used in Linux?  Provide a screenshot of ~/sys255/assignment/hosts in each of these editors (two screenshots):
>
> 



Which file contains a list of user accounts in Linux?  Use the cat command to provide a screenshot of the contents of this file: 


Which command would you use to create a user account named champlain and set its password: 


Which command is used to search for words or files as a pipe ("|") after a command (example: command : ______ search).  Provide a screenshot where you search the concatenated (cat) output of the file from #5 for your username: 


In your own words, please list out the process for setting a static IP address on CentOS Linux  (you did this in the lab and it is documented in the video and the wiki links)  Provide a link to your tech journal article:  


What is a shell in Linux?: 


What is the difference between su and sudo -i: 


You know parts of the command you want to use to accomplish something, yet need to know more about the command and what options there are first. Where can you look in Linux to find additional information about a specific command?.  Provide a screenshot where you find more information about the "tree" command: 


What command would you use (be specific) to find out who is logged into the computer right now.  Provide a screenshot.: 

