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
>
> An Organization Unit (OU0, is a construct used to represent an organization when those resources are separate from other resources from other, similar organizations. The main purpose for OUs is to control access to resources and create/ensure data splits/segreations. There are two types of OUs. The Business OU represents a financial institution or a branch of a department in a financial institution. ex: The queue into which an application puts messages to be processed by a particular service. A System OU is used to integrate resources that are needed only once regardless of how many OUs use the services. Ex: The configuration objects used to operate and administer services or the database table in which services store common processing data.  
> 
> There are benefits of using an OU to store similar objects to make it easy to access or administer them. OUs will always be contained within a single domain and can place sub-OUs within an OU to create a ranked structure. 


Links Used:
> * [Organizational unit](https://www.ibm.com/docs/en/ftmswsfz300?topic=concepts-organizational-unit)
> * [The structures and benefits of organizational units](https://www.windows-active-directory.com/the-structures-and-benefits-of-organizational-units.html#:~:text=You%20use%20an%20OU%20to,to%20create%20a%20hierarchical%20structure.)


### **5.** 
### `You have a group policy setup and want to test it on a particular account or computer before making changes everywhere? How could you accomplish this?`
>
> When testing a group policy setup, it is best to use a Test Environment and to have the permissions to access the test OU. Here are the steps:
> * GPO checked out for editing, go into the **Group Policy Management Console** and click **Group Policy Objects** in the domain in which the GPO is being managed. 
> * Click the checked-out copy of the GPO to be tested, the name will have **[AGPM]** beside it, if not then click **Action** and **Refresh**. Sort the names alphabetically and the [AGPM] GPO will show up at the top
> * Drag and drop GPO to test the OU
> * Click **OK** in the dialog box when it asks to create a link to the GPO in the test OU. 
> * When the test is complete, checking in the GPO automatically deletes the link to the checked-out copy of the GPO. 


Link Used:
> * [Test a GPO in a Separate Organizational Unit](https://learn.microsoft.com/en-us/microsoft-desktop-optimization-pack/agpm/test-a-gpo-in-a-separate-organizational-unit-agpm40)




