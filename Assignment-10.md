# Linux Assessment Research and Rehearsal Notes

### Notes and Instructions:
>
> We are telling you exactly what this assessment will look like. With proper research and rehearsal, there is no reason to not do decisively well on this assessment.  Properly rehearsed, this assessment should take approximately 30 minutes.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/bbfc2d6e-66dd-4ab0-9da4-eb9e1b915d2a)
>
> When you come in next week, web02 will be gone and will be replaced by blog01.  
>
> Your job will be to configure a new server and [install blogging or content management software](https://en.wikipedia.org/wiki/List_of_content_management_systems) of your choice on it.
>
> Submit your deliverables within 24 hours of the end of this class for a possible 100%.

## Rehearsal tasks
>
> * Practice and document installing blogging or content management software on web02, or in your own virtual environment (local VMs?)
> * Achtung: Web02 will go away the morning of your assessment
> * Normal setup like any host in your infrastructure, with an IP under .11
> * After joining AD domain, install HTTP server, and Blog w/ AD account
> * Demonstrate your working blog


## Steps:
>
> [I used Lab8 for for the set-up. Link just in case something happens](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/wiki/Lab_08)

## `Step 1: Normal set-up like any host in the infrastructure`

### blog01 requirements:
>
> * IP: 10.0.5.10/24
> * Hostname: blog01-yourname
> * Named sudo user - Lily 
> * If needed password: Gu!nea032204(ove
> * Gateway: 10.0.5.2
> * DNS Server: 10.0.5.6
> * Search domains: lily.local
>
> When first logging in: 
> * User: Root
> * Password: Ch@mpl@1n!22
>
> Use nmtui 
>
> Adding a privileged user. The commands: usermod -aG wheel lily
>
> This allows the member of the “[wheel](https://en.wikipedia.org/wiki/Wheel_(computing))” group (Linux’s local admin group on Centos)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/2c1bb776-ddf5-47bc-8ab4-355069da65c4)
> 
> Exiting and now testing the login as the new user. The new user and password are used here.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e6e4b268-c6c1-44aa-82c7-214897b331e5)



### Now adding blog01 to the ad01 
>
> Go to ad01 and write DNS Manager > lily.local > New Host (A or AAAA)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/60e0cc36-feb7-4906-8796-5720e75daa14)
>
> Fill out the information, **don't forget to refresh!** Click Add Host
> * Name: blog01-lily
> * Fully domain name: blog1-lily.lily.local
> * IP address: 10.0.5.10
> Should then be in Reverse Lookup Zones

### SSH Security | GO BACK TO BLOG01-LILY
>
> Disable remote root ssh access within the PermitRootLogin no flag in /etc/ssh/sshd_config file.
>
> Use the command vi /etc/ssh/sshd_config
>
> Press i to insert
>
> scroll down until you see this block of commands and write: No :on #PermitRootLogin and get rid of the #
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/9610a2a5-c46a-4087-8de6-5909816d97d0)
>
> Press the esc button to get out of insert
>
> Press :w to write and :q to quit OR :wq just to do both at the same time
>
> Use sudo -i systemctl start sshd (It is red because I forgot to do sudo -i along with the command)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/a7249770-4dcd-4192-83f3-4845dc79b2c6)
>
> Restart the file using the command below
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/06e5306a-70a6-4a3d-ae60-7a73462974c7)
>
> Now checking workstation to see if PUTTY can access blog01 remotely. Should be able to log in as lily. Do blog01-lily
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/b1142f2a-e961-42a3-94a3-4d502a2ebbdf)
>
> Should NOT be able to log in as root remotely
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/9f91c5db-933b-4e80-beeb-afbfb86ec960)
>
> To check to see it works: ssh lily@blog01-lily 
>
> Then go to workstation and nslookup to 10.0.5.4, grepping the hostname to target results.
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/97ad74c1-8453-44bc-912d-0e90c1fafd74)



## Step 2:  Install Blog and Add it (installing HTTP is part of the steps) 
## PICKED: WordPress 

### A helpful Guide
>
> [A guide](https://molly-shapiro-portfolio.gitbook.io/home/class-documentation/systems-administration-i/linux-assessment)
>

### Installing LAMP Stack 
>
> [Helpful guide in installing LAMP Stack](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-centos-7)
>
> Right afterword: use sudo yum update

### Installing Appache:
>
> Using yum, install the httpd package. [Some instructions if needed](https://docs.oracle.com/en/operating-systems/oracle-linux/6/admin/install-apache.html)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e0bd023e-293c-47b6-8643-77d43ed84dd6)
>
> Add ports 80/tcp & 443/tcp or HTTP and HTTPS defined services to your firewall permanently. [Some instructions if needed](https://docs.oracle.com/en/operating-systems/oracle-linux/6/admin/install-apache.html)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/3be2b19c-3225-4d6e-bec2-a0696a427ba1)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/7cd5eb00-3266-405d-969e-ef7d175ac8cc)
>
> Doing a test to make sure things went well
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/8605c500-f443-4774-879d-ecfed93484d9)
>
> Adding ports: firewall-cmd --add-port=80/tcp --permanent
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/3bb83f7b-b65e-4e31-8206-747bbafbee06)
>
> Reaload firewall using the command: firewall-cmd --reload
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/41342b1c-2008-4be7-a2f6-ff15a3c2fc10)


### Installing PHP 7 (need to be part of WordPress) 
>
> yum install -y yum-utils epel-release
>
> yum install -y http://rpms.remirepo.net/enterprise/remi-release-7.rpm
>
> yum-config-manager ––enable remi–php73
> 
> yum install php php-common php-opcache php-mcrypt php-cli php-gd php-curl php-mysql –y


### Installing MariaDB (MYSQL) (need to be part of WordPress)
>
> yum install mariadb-server
>
> systemctl start mariadb
>
> systemctl enable mariadb


### After the set-up installments, now can install WordPress.
>
> [helpful site for setup](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-on-centos-7)
>
> yum install -y wget unzip nano
>
> wget https://wordpress.org/latest.zip
>
> unzip latest.zip 
>
> rm -r /var/www/html
>
> mv wordpress /var/www/html

### Make MySQL Database
>
> mysql -u root
> * CREATE DATABASE ;
> * GRANT ALL ON .* to 'username'@localhost identified by 'apassword';
> * FLUSH PRIVILEGES;
> * exit;
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/d6fb46b7-e0de-4a6e-83e9-c382bce92eb7)


### End SQL
>
> =setenforce 0
>
> chown -R apache:apache /var/www/html
> 
> cp /var/www/wp-config-sample.php /var/www/wp-config.php
> 
> nano /var/www/html/wp-config.php
> 
> fill in SQL details (db name, user name, password) WHICH IS FOUND IN THE OTHER INFO BELOW
>
> systemctl restart httpd 

### Go to http://your_ip/ and set up WordPress

![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/0a7b13ce-343d-4c6a-9b5c-723e87ce7cb1)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/1ee5d70c-6514-4961-a35c-2cd5f4c1df7c)



### Other Information
>
> [his has step-by-step instructions on WordPress too.](https://developer.wordpress.org/advanced-administration/before-install/howto-install/#step-1-download-and-extract)
>
> DB_NAME
> * The name of the database you created for WordPress in Step 2.
> * lily_database
>
> DB_USER
> * The username you created for WordPress in Step 2.
> * lily.pouliot
>
> DB_PASSWORD
> * The password you chose for the WordPress username in Step 2.
> * Gu!nea032204(ove
>
> DB_HOST
> * The hostname you determined in Step 2 (usually localhost, but not always; see [some possible DB_HOST values](https://developer.wordpress.org/advanced-administration/wordpress/wp-config/#set-database-host)). If a port, socket, or pipe is necessary, append a colon (:) and then the relevant information to the hostname.
> * lily.local
>
> DB_CHARSET
> * The database character set, normally should not be changed (see [Editing wp-config.php](https://developer.wordpress.org/advanced-administration/wordpress/wp-config/)).
>
> DB_COLLATE
> * The database collation should normally be left blank (see [Editing wp-config.php](https://developer.wordpress.org/advanced-administration/wordpress/wp-config/)).





