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
> Use systemctl start sshd (It is red because I forgot to do sudo -i along with the command) 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/5d846ed4-34b8-4ded-ab1a-c6f92f4258a3)
>
> Restart the file using the command below
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f40dff02-e95e-49d3-9ac1-f4501f695383)
>
> Now checking workstation to see if PUTTY can access web01 remotely. Should be able to log in as lily
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/410c5b74-f253-44db-8c2a-5ebd9eba8718)
>
> Should not be able to log in as root remotely 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/a256b1d2-533b-4cbe-8730-92f287243464)


## Deliverable 1.  Using PuTTY or SSH from AD02 to Web01, provide a screenshot that shows: 
>
> * Your console login as a named sudo user and your elevation to root.  The hostname should already be set. This implies that wks01 has network connectivity, you have downloaded PuTTY (you may need to work your way around the DHCP outage), and that you have properly configured DNS for web01.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/ecccfd90-6526-4857-a74c-47db3575b8d4)
>
> * nslookup to 10.0.5.4, grepping the hostname to target results.
> * ping to champlain.edu, grepping the string ‘packet’ to target results.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e28e761b-1bb9-45fd-abe8-5590757bc560)


### Running Apache
>
> Using yum, install the httpd package. [Some instructions](https://docs.oracle.com/en/operating-systems/oracle-linux/6/admin/install-apache.html)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/7bcc9d10-b74a-4ea4-8844-5b766da58ed1)
>
> Add ports 80/tcp & 443/tcp or HTTP and HTTPS defined services to your firewall permanently. [Some instructions](https://docs.oracle.com/en/operating-systems/oracle-linux/6/admin/install-apache.html)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/197b89f8-d787-450b-9b11-96c59d4ae392)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/1ffbb5bc-10d8-4e9f-b040-f5160d2a9797)
>
> Doing a test to make sure things went well
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/bd7dccb3-7734-41da-877b-5fbcb58c9362)
>
> Adding ports: firewall-cmd --add-port=80/tcp --permanent
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/975bdfd7-6f15-46e2-adc3-a7973ac6f4cc)
>
> Reaload firewall using the command: firewall-cmd --reload
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/fa391eda-9266-4ff6-9862-53bcad521403)


### Deliverable 2.  
>
> Provide the output of firewall-cmd --list-all
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/5ff1faf1-c611-4600-a103-40d7a1b1fd2b)


### Use systemctl to enable and start httpd.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/c94ca23a-58ca-4b57-afba-1af36b19e2b2)

### Deliverable 3.  
>
> Provide a screenshot showing wks browsing to web01 by hostname>
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/3c7e67e8-fe21-49e2-b513-adf4a95e71a8)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/7af363ad-7ae3-4b0b-b9c4-6d26d24c36a5)

### Scroll down and take a look at the message to Administrators.
>
> I had a bit of trouble looking for the exact commands so I checked Miranda's GitHub for some guidance 
>
> Go ahead and remove the welcome.conf file referenced in the message, and add a new file to /var/www/html/ called index.html. Add a welcome message including your hostname.
>
> Use the command: cd /var/www/html 
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/3baaf2fe-fa36-4dcd-9d69-9241e1e2c0de)
>
> Then the command: vi /var/www/html/index.html
>
> This allows you to access the file where you will input the HTML to add the new description for the website. PRESS I FOR INSERT
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/95ec79de-4dd1-48ef-ac8c-5248d492659a)
>
> HTML FORMAT:
`<HTML>`

`<HEAD>`

`<TITLE>`

`This is a title`

`</TITLE>`

`</HEAD>`

`<BODY>`

`<H1>`

`This is a header`

`</H1>`

`</BODY>`

`</HTML>`
>
>  When done, hit esc button,  :w and then :q, or :wq together at the same time
>
> Checking it using the command: cat /var/www/html/index.html
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/28f130f9-9859-4574-a0ab-676b9c0a93ca)
>
> Refresh the web page


### Deliverable 4.  
>
> Provide a screenshot similar to the one below, displaying VM name and browse by hostname.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/62bd896e-053e-4c6e-8aaf-db2e70bc9401)



### PHP
>
> Static content is useful, but today's web applications are powered by dynamic data and rendered via scripting languages such as [PHP](https://en.wikipedia.org/wiki/PHP).  You will need to restart httpd after installing PHP.
>
> Use the command: yum install -y php
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/d0ed4710-a368-4072-b5c2-5e0e0e95c6a3)
>
> Restart the httpd
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/54757106-19f3-4e4d-b5a4-69682402aa4f)


### Deliverable 5.  
>
> You can either use & modify the script shown below, or develop your own.  Provide a screenshot showing both the PHP code and how it is rendered similar to the screenshot below.  Make sure you access this site by hostname.
>
> The first thing I did was use the command: cd /var/www/html to enter the directory
>
> Then the command: vi /var/www/html/index/php  to enter the file and work with it
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/ecfbd24b-3786-4b67-9322-e4ab07c26944)
>
> In chrome, I used: http://web01-lily/index.pfp to access it. 
>
> [Website used to help understand pfp](https://www.php.net/manual/en/function.echo.php)
>
> [Another Website](https://www.pdq.com/blog/guide-to-loops-in-powershell/) This helps with understanding for-loops, since that's what this script is asking for.
>
> And it works!
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/a1f97cde-2995-42f6-8e20-6ec930446239)

### Linux Domain Join
>
> We are currently administering systems using multiple credential stores.  Each Linux system has their own Local credentials (/etc/passwd and /etc/shadow), while Windows has both Local accounts and centralized AD domain accounts.  We are going to leverage Windows ADDS to consolidate our future Linux accounts.

### Install realmd
>
> The ability to easily join a Linux system to a Windows Active Directory Domain is a huge win for centralized account management and security.  We are going to join our web01 server to yourname.local domain.
>
> Completely copy the command: sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f0743abb-f48b-4b88-9ca6-624fa5251fe8)

### Join the domain
>
> Note, if your time is not consistent across Windows and Linux, then you will likely have problems.  Time zones can sometimes be a problem. So best resolve this now.
>
> Enter the command: realm join --user=lily.pouliot-adm@lily.local lily.local
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f44e9869-87cb-4e52-ab90-d5f5b1b05d97)
>
> Then use the command: realm list
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/02e0e2ce-fd36-4de2-9ad2-0ddce92a3af0)
>
> Logout and login again as an AD Domain Named user.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/daee2897-53be-47b0-aaa8-c76074426dd3)


### Deliverable 6.
>
> Deliverable 6. Provide a screenshot showing a domain login via PuTTY or SSH to web01.  Issue the id, whoami and pwd commands. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/5e3c255e-bd62-4961-9dcb-de9b6e82a652)


### Deliverable 7.  
>
> The realm join operation should add web01 to Active Directory Users and Computers on the Domain Controller.  Provide a screenshot similar to the one below:
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/c2c3d5b9-077a-4e2f-a8b9-4ee802b20d79)

















