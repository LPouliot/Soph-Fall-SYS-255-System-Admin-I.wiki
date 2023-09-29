# SYS255-Module 05 / ADDS & Group Policy

## `Notes and Instructions:`

## [Google Module05](https://docs.google.com/document/d/1XJsqCczxkYGqjMnz4VK2qgGpTpjuxOeDLKf-XNIiZU0/edit)

***

### **1.** 
### `In dealing with Group Policy, what are two commands and their use for verifying and troubleshooting group policies applied by a Domain Controller?`
>
> If the user wants to verify group policies, they must log into the domain machine using the administrator and use the gpresult.exe or gpresult/r command. With the gpresult.exe command, the OS can locate group policies applied on the computer. It can also see the redirected folders and registry settings. With the gpresult/r command, it can be used to view the output of the group policy object settings applied to the computer. It will display the set of policies for the desktop and the user account, (such as OS configuration, OS version, User profile, and site name). 
>
> When trying to troubleshoot group policies, they can refresh local and Administrator group policy settings by using gpupdate/force command. The full command is gupdate/force/target:computer or /target:user when the user wants to troubleshoot a certain user or computer setting. 

Links used: 
> * [How To Use GPResult Command To Check Group Policy](https://www.softwaretestinghelp.com/gpresult-command/#:~:text=By%20executing%20the%20command%20gpresult,the%20command%3A%20%E2%80%9Cgpresult%20%2F%3F%E2%80%9D) 
> * [Applying Group Policy troubleshooting guidance](https://learn.microsoft.com/en-us/troubleshoot/windows-server/group-policy/applying-group-policy-troubleshooting-guidance)


### **2.** 
### `When are COMPUTER group policy settings applied, and when are USER group policy settings applied.`
>
> GPO, Group Policy Object, the collection of settings for what a system will look like and behave for groups of users, applies group policy and user policy differently.
>
> A GROUP policy of a GPO is applied during boot. 
>
> A USER policy of a GPO is applied at user login. 

Links Used:
> * [Group Policy Object Processing Order](https://itconnect.uw.edu/tools-services-support/it-systems-infrastructure/msinf/other-help/windows-domain-setup/group-policy-object-processing-order/#:~:text=GPOs%20can%20contain%20both%20computer,is%20applied%20at%20user%20login.)
> * [Group Policy Object (GPO)](https://www.techtarget.com/searchwindowsserver/definition/Group-Policy-Object#:~:text=Microsoft's%20Group%20Policy%20Object%20(GPO,Policy%20Management%20Console%20(GPMC).)


### **3.** 
### `Within a Windows Domain, why is it important that Domain Controllers replicate Active Directory information?`

 

### **4.** 
### `What is the purpose of an Organizational Unit?`

 

### **5.** 
### `You have a group policy setup and want to test it on a particular account or computer before making changes everywhere? How could you accomplish this?`
