# SYS255-Lab12 / Automation

## `Notes and Instructions:`

## [Google Lab12](https://docs.google.com/document/d/10p24Kd_3ijueH72WaQTkndu6YQTa6J4M9Cv7G2oGyt4/edit#heading=h.jo3jmpw3l7xr)

## Notes:
>
> This week we will explore more advanced Desktop virtualization concepts while exploring how systems administration can be conducted at scale using automation tools such as Ansible. You have three new Linux VMs, where one will be used to control the other two through various means.
>
> `Had to change the AD-02 password to J@adeGu!nea22& since the last one expired`

## Initial Setup:
>
> You have 3 new Linux hosts in your environment, so let’s configure them similarly as you’ve done with previous new Linux hosts. For each system, make your named sudo user with the exact same name and password on each. Also, these are stand-alone hosts, and thus do not need to be joined to your AD domain. 
>
* 10.0.5.70 (hostname: clone1)
* 10.0.5.71 (hostname: clone2)
* 10.0.5.72 (hostname: clone3)
>
> `Used the` [Lab-8](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/wiki/Lab_08) `In order to follow the directions to make sure everything is properly installed`
>
To Login at the start:
* User: root
* Password: Ch@mpl@1n!22
>
Requirements:
* IP
* Hostname
* Named sudo user
* Gateway: 10.0.5.2
* DNS Server: 10.0.5.6
* Search domains: lily.local
* Username: clone
* Password: Gu!nea032204(ove
>
> `Don't forget to add it to the lily LAN network!`
>
> ### **Clone 1:**
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/15c95a46-03e8-4b26-92b3-249fb9000317)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/968dbde9-656a-4662-9c11-2b7d72939bf4)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/21621903-3444-4801-9934-9a80d3af148f)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/9915db6a-5d65-4c46-9983-8d28ac467897)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/6d9f9fc3-749b-4aeb-8f68-9bc08d84c0cc)
>
> ### **Clone 2:**
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/12b58062-4c1c-4ab4-bd1b-bc65f8a5c917)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/6283b134-74a8-4946-9cf4-d034644558de)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/b48e5708-4e1b-45de-aed4-b8d354ce3dd4)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/264fd40a-a8d9-4b86-a8f1-c0bbd9bb1526)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/fb830d0a-711f-47f1-9a6c-6e463d92f060)
>
> ### **Clone 3:**
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/86a0c5ff-dee6-4334-bb62-aeea4a53c160)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/04ee737a-1aa6-4aa8-b96c-53521ec5bcb2)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/ec597793-4b86-4dbc-8ed7-7606bd355429)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/297bf9c1-28d4-4e10-9e5f-21267392048b)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/8f006507-5889-4010-b259-64e8d4001021)
>
>
> Starting on AD, let’s do some testing via ssh into the clone1 to affirm connectivity and resolution across the clones. 

## `Deliverable 1. Perform multiple routine testing for connectivity and name resolution via 1-liners similar to the below screen:`
>
> Commands: 
> * ssh clone@clone01-lily 
> * whoami; hostname; hostname -i; nslookup ad02-lily | grep -i name; ping -c1 ad02-lily | grep "packets transmitted" 
>
> ### Clone 1:
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/2f83d466-a60e-4d26-aa2e-da6a3bb2aa43)
>
> ### Clone 2:
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/80ea10fe-a908-4557-88d1-e30b591c0b50)
>
> ### Clone 3:
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/b1fcca3b-51fb-44ef-b30f-26f280b0b890)



## `PSSH`
>
> Install both of the following yum packages on clone01 which assume ‘yes’ to any question prompted during installation:
> * epel-release
> * pssh
> 
> We are going to use a different authentication technique for SSH.  We will create an [RSA](https://en.wikipedia.org/wiki/RSA_(cryptosystem)) public and private key-pair, with the private key protected by a passphrase.  Make sure to use the default key names (id_rsa.pub and id_rsa).
>






