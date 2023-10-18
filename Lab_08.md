# SYS255-Lab08 / Apache Lab

## `Notes and Instructions:`

## [Google Lab08](https://docs.google.com/document/d/190AI8HZAuU9VDSAYYLVxd_kyi_7geey4iouPfsWWfqc/edit#heading=h.ok7cnz9eve7y)


### Objectives:
* Setup web01
* Install httpd
* Configure httpd
* Join web01 to AD domain

### web01 requirements:
* IP: 10.0.5.4/24
* Hostname: web01-yourname
* Named sudo user
* You know the rest
> What I added that I think we also need:
* Gateway: 10.0.5.2
* DNS Server: 10.0.5.6
* Search domains: lily.local 

### First Steps
>
> Don't forget to add it to the lily LAN network!
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/7cfd3b43-caf3-4b13-950b-74f40af55d5d)


### Logging into WB01 
### Used Lab 3 for this
>
> User: Root  
>
> Password: Ch@mpl@1n!22
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/dda308d0-e166-43b6-ba54-9fd5adc08474)
>
> Using nmtui > edit a connection > edit 
>
> IPv4 = Manual | THEN SHOW
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/77c32882-f0b6-480a-abf1-dd46cb5c377a)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/fa490d89-706a-43eb-ba3b-528fb273d322)
>
> Adding all of the requirements above:
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/6fe04c25-01d8-4ff6-b3a1-c0f5bcad535f)
>
> Then hit OK > Back
>
> Then Make a new Hostname: web01-lily
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/dc585606-2b08-45ec-99ca-448bbdbeeb38)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e2b00759-9ba6-4a03-a436-fad40ae89417)
>
> Hit OK > Clear > systemctl restart network 
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/d6647f42-f69b-4805-817b-7801b07843ea)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/4859b9c5-2235-444c-88d8-a4a52e7c4ccb)
>
> Checking to see if the changes saved using the command ifconfig
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/adab7c93-d198-41c0-90cb-50d0436a0787)
>
> Adding a User. The username will be: Lily and the password will be: Gu!nea032204(ove
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/0f16a908-ea24-4f8e-806f-f964c9217b92)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/71cf815b-7752-4463-bad1-ac04129b3db0)
>
> Adding a privileged user. The commands: usermod -aG wheel lily  
>
> This allows the member of the “[wheel](https://en.wikipedia.org/wiki/Wheel_(computing))” group (Linux’s local admin group on Centos)
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/2ef948c9-d6d1-4957-b594-d8caa713102f)
>
> Exiting and now testing the login as the new user. The new user and password are used here. 
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/50f82ea7-9983-48b5-a2fe-f75c4e9ce757)


### Now adding web01 to the ad01 
>
> Go to ad01 and write DNS Manager > lily.local > New Host (A or AAAA)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f24ac821-fdf9-466a-bab6-0760d0f278a4)
>
> Fill out the information, don't forget to refresh!
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/3b01d1ed-276e-4e69-8f1d-07380b43950c)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/c4b0c7f1-f00c-4b03-8469-22bdbbc9c68d)


### SSH Security
### Used Assignment 4.1 for this
### Make sure you are signed in as Adm account (lily.pouliot-adm)
>
> CentOS and other Redhat-based Linux servers ship with SSH turned on.  This combined with a known "root" user who is able to attempt login remotely presents a security flaw that must be addressed by the systems administrator before the system is accessible over the internet.  The typical solution involves explicitly preventing root from logging in via the sshd_config file.
>
> Disable remote root ssh access within the PermitRootLogin no flag in  /etc/ssh/sshd_config file. 
>
> Use the command vi /etc/ssh/sshd_config
>
> Press i to insert 
>
> scroll down until you see this block of commands and write: **No** :on #PermitRootLogin and get rid of the #
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/2792e52f-a4bb-40db-bad0-897e8881ee6a)
>
> Press the esc button to get out of insert
>
> Press :w to write and :q to quit OR :wq just to do both at the same time
>
> Restart the file using the command below
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f40dff02-e95e-49d3-9ac1-f4501f695383)
>
> Use systemctl start sshd
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/5d846ed4-34b8-4ded-ab1a-c6f92f4258a3)
>
> Then systemctl restart sshd
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/0dbd2754-f353-45d7-8f25-43ae55ac4bac)





















