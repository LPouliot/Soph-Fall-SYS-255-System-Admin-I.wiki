# SYS255-Module 04 / Securing SSH  

## `Notes and Instructions:`

### [Google Module04.1](https://docs.google.com/document/d/1H5VJ-WX2uVwK4UovWLD7iJq6oOp164ni9YQN1_8BrWA/edit)

> Allowing remote access to a known user account like Administrator or Root is a terrible idea!  It allows an attacker to conduct an exhaustive attack using dictionaries of passwords against these known user accounts.  
>
> A security best practice is to disable Remote access as root.
> 
> Using your friends at Google DuckDuckGo, figure out how to disable SSH root user access to dhcp01 (Hint: this should involve a small edit to a single file).  Prove you have done this correctly by conducting a test via PuTTY or Powershell SSH on a Windows OS to remote onto dhcp01 using SSH via root.

> Found file on [How to Stop and Disable the SSH Server](https://www.ionos.com/help/server-cloud-infrastructure/getting-started/important-security-information-for-your-server/deactivating-the-ssh-root-login/)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/6312aa8d-cfa3-4b5b-89d9-65a4ecb8f451)

> Steps were taken in order to stop the SSH
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/66be5007-05db-4c9c-8697-85d35d1ffb58)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/988ed811-3c67-47a6-a756-130cfe0d0d9b)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/8d8bf4f7-e71b-4169-ac20-706ff5de57e1)
> 
> **Had to try and sign into root first in the dcp01-lily putty before signing in regularly. Savannah helped me out with finding the problem with why the "not met" was not showing up**
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/bc906f4a-de2f-443c-8db1-d72acbd42809)



> ### Deliverable 1: 
> Once you are convinced that root can no longer login, provide a screenshot that shows how this failure was captured in the logs:
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/7f102d4e-4a97-40b6-9fe2-7658095d3048)



> ### Deliverable 2:
> Figure out how to determine what root’s uid (user id) is.  What is it and based on the logs, what logic is used to prevent root's login?
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/c4d194b5-431a-46bd-81c7-e7327a7306eb)
>
> I have a theory that the root login being prevented means that users with a UID (User ID) of zero will be blocked from logging in, since it was be returned as false. 
 

> ### Deliverable 3:
> Provide a link to a tech-journal entry on how you secured SSH from remote root access on Centos.





