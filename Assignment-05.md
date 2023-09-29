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
> * [Group Policy Object GPO](https://www.techtarget.com/searchwindowsserver/definition/Group-Policy-Object#:~:text=Microsoft's%20Group%20Policy%20Object%20(GPO,Policy%20Management%20Console%20(GPMC)))


### **3.** 
### `Within a Windows Domain, why is it important that Domain Controllers replicate Active Directory information?`
>
> When using Active Directory, replication is used to keep data consistent between domain controllers. When anything is created, deleted, or modified in the domain controller, the change is replicated to the others. Without this change, the other domain controllers will be out of sync and it will cause problems for the users. 
>
> KCC is a built-in process that runs on all domain controllers and creates replication topology, (hub-and-spoke design, where branch domain controllers in multiple sites replicate with a small number of bridgehead servers in a hub site), for the Active Directory. The KCC adjusts the topology for the addition of new domain controllers, the removal of existing domain controllers, the movement of domain controllers to and from sites, changing costs and schedules, and domain controllers that are temporarily unavailable or in an error state. 


Links Used:
> * [Active Directory replication troubleshooting tips and tools](https://www.techtarget.com/searchwindowsserver/tip/Active-Directory-replication-troubleshooting-tips-and-tools#:~:text=Active%20Directory%20uses%20replication%20to,domain%20controllers%20in%20the%20domain.)
> * [Active Directory Replication Concepts](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/replication/active-directory-replication-concepts)




### **4.** 
### `What is the purpose of an Organizational Unit?`

 

### **5.** 
### `You have a group policy setup and want to test it on a particular account or computer before making changes everywhere? How could you accomplish this?`
