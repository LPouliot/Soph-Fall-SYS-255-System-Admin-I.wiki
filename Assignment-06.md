# SYS255-Module 06 / DOOMS DAY

## `Notes and Instructions:`

## [Google Module05](https://docs.google.com/document/d/1HdWcVwDDBNjmlylWF_ujppBZXIuA_w4cyV2kuTrO1wA/edit#heading=h.igyyr6t9javx)

***

## **Deliverable 1:**

In the screenshot below, it shows that I have entered workstation using lily.pouliot-adm@lily.local and entered powershell. From there, I used whoami (looking for a named domain user account), ipconfig (looking for DHCP provided ip in the 150-175 range, correct gateway, DNS, domain as a properly named host), and tracert -h 3 champlain.edu (looking for first three hops through the LAN default gateway, the SYS255 default gateway and the CYBER.LOCAL default gateway) 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/b2d0a303-9aa2-4c7d-8af9-9f8919a699fa)


## **Deliverable 2:** 

The screenshot below displays an nslookup/PTR lookup of the IP addresses 10.0.5.2, 10.0.5.4, and 10.0.5.6. None of them are unknown and they display the correct server names
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/9ff0475d-ad82-4aae-8498-9aa6be87471c)



## **Deliverable 3:** 

The screenshot shows the Champlain.edu browsing page between WKS02, along with the banner at the top. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/1b36e7fc-2f85-4f49-a582-b9fa4ba2ef3e)



## **Deliverable 4:**

In the screenshot, it shows the command, Get-ADComputer -Filter "*", it shows the AD01 and WKS02 as logged in and as a named administrative user. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/8cab5c3e-55f3-42fd-9850-30a226764d21)
>
Looking at the screenshot below, it shows the named user using this command,  Get-ADGroup -Identity "Domain Users" -Property member, and shows the admin using this command, Get-ADGroup -Identity "Domain Admins" -Property member
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/e239c6d2-6b6f-45f3-9a4c-5463d6fdee29)



## **Deliverable 5:**  

In the screenshot below, it provides the DHCP02 banner and the commands sudo -i  to get to root, nslookup 10.0.5.6 to find the AD01-lily.lily.local (I changed the name to AD02 along with the other VM stations, and has worked for every other command prompt in the deliverables, except for this one), cat /var/log/messages | grep -i wks was also used as a command which is displayed below, which looks for indications that WKS02 received an IP address from DHCP02.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/8a05c0c4-717d-434d-83ed-b60f3a2866c0)


## **Deliverable 6:**

For the screenshot below, it shows that the reconfigure for the DHCP02 in DNS to have the 10.0.5.33 address and the A and PTR records in AD02 have been completed. It shows the completion through the ipconfig /renew and ipconfig /all command in the WKS02 workstation. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/f46dc8b5-df85-49d1-86aa-65b32db8c7df)


## **Deliverable 7:** 

The screenhot below displays the WKS02 running the command nslookup 10.0.5.33 as it shows that the PTR as been adjusted along with the A records for DHCP02. 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/1ba94539-7f35-44eb-b5ce-db25d1d78818)

