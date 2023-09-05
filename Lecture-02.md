![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/6388077d-4f25-4e8e-a570-02b53134e575)

> Introduce the need for a centralized user and computer database.  Ask the students to discuss what it would take to share files between each of their machines.  Talk about the security implications of not giving users their own userid’s and passwords.  Using the following examples or others to demonstrate the complexity of local user account management: 
> * 2 users/machines sharing resources requires 4 accounts (2 per machine)  
> * 10  users/machines sharing resources requires 100 accounts ( 10 per machine) 
> * 100 users/machines sharing resources requires 10000 accounts ( 100 per machine) 
>
> AD allows for the simplification 1 account per user and 1 per computer.


![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/9c0ef0a7-7611-4b49-93c1-97b05daf60fc)


![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/276b2628-5703-44de-bac4-7666425d5c04)

> Domain Name System: A method that allows humans to interact with computers via a name rather than an IP. 
> 
> FQDN 
> 
> Root servers begin the hierarchy, with the TLD’s (COM, ORG, NET, EDU, etc)  Of course there are now a bunch of options for other TLD’s ( info, auto, rocks etc..) 
> 
> From the TLD Name Servers are known for the next level. In this diagram that would be the Microsoft DNS servers.  These DNS servers may then have referrals to subdomains such as mydomain.
> 
> There are three types of DNS queries (Iterative, recursive and Inversive)  
> 
> http://www.tech-faq.com/understanding-dns-queries-and-lookups.html gives a great explination of DNS queries.


