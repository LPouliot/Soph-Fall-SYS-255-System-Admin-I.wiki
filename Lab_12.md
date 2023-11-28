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
> * * Command: sudo yum install epel-release
> * pssh
> * * Command: sudo yum install pssh
> 
> We are going to use a different authentication technique for SSH.  We will create an [RSA](https://en.wikipedia.org/wiki/RSA_(cryptosystem)) public and private key-pair, with the private key protected by a passphrase. Make sure to use the default key names (id_rsa.pub and id_rsa).
>
> `Passphrase is: Gu!nea032204(ove`
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/9a87f8d1-b86f-4186-9b81-fbd8ca7a4381)
>
> We are going to push the public component of this keypair (id_rsa.pub) to our accounts on clone2 and clone3.
>
> Copying the key to clone02-lily
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/21421239-3514-481f-80b8-c91c9c6806a4)
>
> Copying the key to clone03-lily
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/47a3e410-9a68-4d28-bfe0-63c8b073ce1b)
>
> When a public key is copied via ssh-copy-id, it shows up on the remote system here:
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/329b46c3-c86f-4643-8715-c7867ba99527)
>
> Although protected by a passphrase, the private key if revealed will compromise the security of the associated account.  This becomes particularly important when that account is used for multiple servers. `The private key should always be protected!`


## `Deliverable 2.  ssh into either clone2 or clone3 using your ssh key.  The passphrase you enter is only for unlocking your local private key on clone1, as opposed to logging into the remote system itself.  Provide a screenshot that shows the prompt for your passphrase as well as the login into clone2 or 3 that does not ask for a password.`
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/cf0e9dd7-830e-4cde-8be8-2f62460c4ad5)


## `ssh-agent`
>
> Far too many administrators create ssh keys that are not protected by a passphrase.  This is analogous to leaving the keys to your Porsche laying around.  They do this because they still need to type in a passphrase to unlock the keys if they are so protected.  We will balance the security provided with a passphrase against the convenience of a totally passwordless solution by "caching" the passphrase in memory for an hour using the ssh-agent program.
>
> The following screenshot shows how to load the ssh-agent if it is not already loaded (note the rarely used back-ticks, above Tab) followed by adding the private key for 1 hour.  The subsequent ssh into clone3 does not prompt for a password.  Logout of clone3 with exit and login to clone2.
>
* eval `ssh-agent` 
* ssh-add -t 1h 
* ssh clone02-lily
* exit 
* ssh clone03-lily


## `Deliverable 3.  Provide a screenshot showing passwordless login to clone2 or 3 after having loaded the ssh-agent and private key.`
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e17d7587-abba-41b8-b2a9-ec6287c9bc6a)


## `/etc/sudoers`
>
> On both clone2 and clone3, adjust /etc/sudoers so that the highlighted line is uncommented:
>
> This allows elevation to root without retyping a password if the current user is in the wheel group and is a common configuration.
>
> `Do control X > y > and hit enter` 
>
> ### Clone 2:
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/5809c8fd-2942-4ca2-acc5-ce261effe894)
>
> ### Clone 3:
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/4c120012-4105-4f74-b396-708f026585b3)

## `Deliverable 4.  Provide a screenshot similar to the one below that shows passwordless access to clone2 or clone3 and elevation to root without retyping a password.`
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/dbbc06df-4832-4321-ac95-a0b7b3822aa7)

## `Deliverable 5.  Review the man page for pssh and construct a pssh hosts file containing your clone2 and clone3. Then execute the following non-privileged and privileged commands displaying inline standard output & errors as each host completes.  Provide screenshots showing the command and [SUCCESS OUTPUT] for all four commands:`
>
* uptime
* uname -a
* sudo yum -y install tree
* tree /etc/yum.repos.d/
>
> create a host file called hosts.txt and open the file in nano and put the hostnames in the file
>
> nano hosts.txt
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/84defc12-1b6d-409c-9917-f85914421c96)
>
> Due to having trouble, I turned to Hannelore's notes as a guide. She figured out how to get rid of the failures, which involved the two commands:
>
> * eval `ssh-agent` (`` in between ssh-agent)
> * ssh-add -t 1h 
>
> In every used ssh, a new session is started. The ssh-agent is essentially what handles the pass key when speaking to the clones. pssh does not have the capacity to ask for a passphrase, so the ssh-agent needs to be enabled to be able to use pssh, since ssh-agent will handle authenticating and making sure I am who I say I am with the passphrase.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/3cb97d56-990f-4176-944a-ffbddfd5e8a8)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/ff33159a-e180-4632-95e7-e5dd00f0fbcd)

## `Ansible`

## `Deliverable 6.  Install the ansible package using yum on just clone1.  Once installed, conduct the following test that walks through all hosts in your hosts file, and runs a module called ping against them.  Take a screenshot similar to the one below that shows a ping and pong response from clone2 and clone3.`
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e6ffce14-ac14-4ed7-a53d-5e83007abbd9)
>
> Command: nano host.txt
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/985aff05-0d0f-4eb8-80c9-0e5bd3600062)
>
> I noticed it was not working, so I did a quick test and noticed that it needed to be refreshed once again with using the same commands as above
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/7545ce3e-ff52-47bd-b16f-0605708d5b62)
>
> Command: ansible all -i hosts.txt -m ping 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/880b61b2-088a-4507-aa85-8234ade8903c)


## `Ansible and sudo`
>
> Consider the following screenshot.  As you should recall, the /etc/passwd file is readable by everyone and the /etc/shadow file (which contains hashed passwords) is only readable by root.  Notice the success on tailing the /etc/passwd file and subsequent failure on /etc/shadow.  This is resolved by telling Ansible that the user associated with the ssh public key at the other end of the connection is a sudoer user (-b).
>
> Command: sudo yum install ansible

## `Deliverable 7.  Provide a screenshot similar to the one below.`
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/fce418a4-b905-40ff-bc56-06f3e4ed5452)

## `Deliverable 8.  Figure out how to add an arbitrary port to the firewall using Ansible. Show the commands used, their success, and then issue another command to list those ports as shown in the following screenshot (8080/tcp in the example).`
>
> [Refrences](https://docs.ansible.com/ansible/2.8/reference_appendices/YAMLSyntax.html)
> 
> An arbitrary port (also an Ephemeral Port) means that the specific port number doesn't have a predefined or standardized use (such as HTTP - 80)
>
> Had help from Savannah and Hanne in class for this problem: 
>
> Command: ansible all -b -i host.txt -a "firewall-cmd --add-port=8080/tcp
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/78eaf78c-a01f-484c-b9da-0054853290a3)
>
> This is used to show that the ports have been changed. Command: ansible all -b -i host.txt -a "firewall-cmd --list-all"
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/ec78d2fd-b8b4-4278-a902-fbd72769a705)

## `The Ansible Playbook`
>
> On clone01, create a directory called “Nginx”.
> * Command: mkdir Nginx
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f8a60b11-0b12-4ed0-8a90-41b2777f9b74)
>
> Within that directory, wget the following file: wget https://gist.githubusercontent.com/icasimpan/803955c7d43e847ce12ff9422c1cbbc4/raw/c1753594e638590ac4d54e685dd3ae1ee1d9f40a/nginx-centos7.yml
>
> (If you are typing the link by hand, you might consider PuTTY from your CYBER.LOCAL workstation).
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/94868d4c-5305-4f8e-ba7e-41d4d5fdb7a0)
>
> Make the SYS-255 modifications shown below to that file:
> * Note: the trailing '-' in the screenshot above is shown in vi, not the actual file.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/c5d23b21-da76-4517-8ad1-ee5a62c2958f)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/464200bc-8963-4089-8f70-a94778fe2e1d)
>
> Created a new HTML file in the Nginx directory 
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/a4940f7e-1e85-4e6e-9dfd-ae475a3c3fd6)


## Running the Playbook
>
> Consider the following screenshot.  Your account’s 1-hour of ssh-agent time has expired, so the private key needed to be reloaded.  After executing the script, the curl command was used to validate that nginx was serving the index.html that was copied from the local directory.

## `Deliverable 9.  Provide a screenshot that shows a successful playbook run followed by curls to the index page for clone2 and clone3.`
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/56100242-2a80-434a-91ad-41b350dade42)
>
Commands:
* ansible-playbook nginx-centos7.yml -i ../hosts.txt
* curl clone02-lily
* curl clone03-lily
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/5a012822-44dd-48b8-b00e-d51f3f164000)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/adb302e9-1502-480f-bdc5-7d138cf7d346)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/c90e0f8e-49b1-4163-ba7c-f0cc557fe21a)














