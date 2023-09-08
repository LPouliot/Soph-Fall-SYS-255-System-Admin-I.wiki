# SYS255-Module 02 / A Deeper Look at DNS

## `Notes and Instructions:`

## [Google Module02 ](https://docs.google.com/document/d/1pTB4TCnPdObHLgVSv6-Ro8oENvIUTrq1LIA6sbSWKxc/edit#heading=h.75yruxynd154)

> ### Networking is key to systems administration.  In your previous classes (Network Fundamentals), you should have learned a bit about how DNS works and had the opportunity to use Wireshark.
>
> ### These skills should be part of your systems administration toolkit.  It's hard to debug a networking problem if you don't know what is going on under the hood.  
>
> ### DNS problems are the root of many systems administration challenges.  You may have experienced this when trying to join WKS01 to the domain.
>
> ### If you've forgotten some of these techniques, some self-study will be required to get on track

## Install Wireshark

> ### Log off and login to wks01 again as a named domain admin user, and install Wireshark on WKS01.
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/9f143467-a881-40c5-a711-0b27af70443e)

> ### Download Wireshark 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/3decefb9-10b6-49e2-8f06-92c884bd2573)

## Capture DNS Traffic
## Step-by-step 

> ### 1) Open Wireshark 

> ### 2) Open an elevated command prompt on wks01 (right-click over Command Prompt or Powershell App)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/04d71c43-18ee-4559-a264-7eb8fa130b0f)

> ### 3) Release any Cached DNS records
> ### What does flush DNS do? Flushing DNS will clear any IP addresses or other DNS records from your cache. This can help resolve security, internet connectivity, and other issues.
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/8231c423-bd13-4a20-8a2c-3041aacd61ef)

> ### 4) Begin a Capture in WIreshark on Ethernet0 / Hint: Look for the connection with network activity
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/c25db996-0e18-4abf-997d-f7bf139d42a3)

> * ### Use Case 1:  Ping a non-existent site **lily.abc.edu** (yourname.abc.edu)
> * * ### **It says that lily_abc.edu doesn't work but lily.abc.edu does**
> * ### Use Case 2:  Ping an existing local host **fw01-lily** (fw01-yourname)
> * ### Use Case 3:  Ping an existing remote site **chamapin.edu** (champlain.edu)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/ad6f81db-0575-4ce2-973a-03008117676c)

> ### 5) Stop and save the Capture.

> ### `Tip One`
>
> ### To find the ports and destinations, you can go to "statistics" then "ipv4" or "ipv6" depending of your network, then "destinations and ports". It will give you the most used port and protocol. Then you can just apply a filter by entering something like TCP.
> 
> ### Or just go to User Data Protocol in the left corner 


> ### Which servers contain the list of authoritative name servers for the top-level domains?
>
> A root name server is a name server for the root zone of the Domain Name System (DNS) of the Internet. It directly answers requests for records in the root zone and answers other requests by returning a list of the authoritative name servers for the appropriate top-level domain (TLD).


> ### `Websites Used`
>
> * ### [Authoritative Name Server,](https://www.baeldung.com/cs/dns-authoritative-server-ip)  
>
> * ### [Authoritative servers](https://www.ibm.com/docs/en/zos/2.4.0?topic=servers-authoritative), 
> 
> * ### [authoritative and recursive DNS nameservers](https://umbrella.cisco.com/blog/what-is-the-difference-between-authoritative-and-recursive-dns-nameservers#:~:text=This%20type%20of%20DNS%20server,specific%20websites%20can%20be%20found.)
> 
> * ### [What is DNS](https://www.varonis.com/blog/what-is-dns#:~:text=DNS%20recursor%3A%20The%20DNS%20recursor,server%20for%20the%20root%20zone.),
> 
> * ### [What's The Difference?](https://ns1.com/resources/whats-the-difference-authoritative-and-recursive-dns-explained#:~:text=Recursive%20DNS%20exists%20primarily%20to,resources%20they%20most%20frequently%20use.)
>
> * ### [DNS Record Types](https://www.site24x7.com/learn/dns-record-types.html), 
>
> * ### [What are DNS Records?](https://constellix.com/news/dns-record-types-cheat-sheet)




