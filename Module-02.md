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

## Deliverables 

> ### 1) In your capture, what are the destination IP addresses, ports and protocols for DNS traffic?


> ### 2) Perform some basic research.  Does DNS ever use a protocol different than the one found in Deliverable 1?  If so, why?


> ### 3) Figure out how to create a display filter showing only DNS traffic, provide a screenshot that shows at least six DNS packets.


> ### 4) For use case 1, what are the authoritative name servers for the .edu top level domain?


> ### 5) For use case 1, Provide a screenshot that shows the reply code from your .edu lookup (note this will be part of the flags field)


> ### 6) For use case 2, provide a screenshot showing the Answer's section of the DNS response for the fw01-yourname query.


> ### 7) For use case 3, what server responds to the dns request for champlain.edu, & is it authoritative?


> ### 8) What are the different types of DNS Records?  Provide a brief description of each in your own words. There are dozens of DNS record types, so discuss the more common ones (< 10 of them) but more than (CNAME,A,PTR) discussed in class.





