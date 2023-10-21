# Apache Logging

## `Notes and Instructions:`

## [Google Module08](https://docs.google.com/document/d/1ulUjlb8zlVznlZcUGpcJvHpCTNwW00095hx3JVG3ync/edit#heading=h.g1gh60g2j2xc)

***

### Tip
>
> Nearly every linux/unix service stores logs in the /var/log directory.  HTTPD is no exception.  HTTPD logs are stored in /var/log/httpd.  These logs are critical for both systems administration and security.


### Instructions
>
> Conduct and experiment similar to the one below (there is a photo of it) where the first search http://web01-yourname/?test=1 (this will be successful and easy to find in the logs) 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/a31928fe-c390-4b4e-aa54-fe357b476381)
>
>is followed by an http request to a non-existent resource http://web01-yourname/totallyexist.html.
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/ba096ec3-200f-46fb-91c6-40aef655874e)
>
> Now checking Poweshell and ssh(ing) into the web Vm to check: Which should be an error.
> 
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/89351272-b0f0-47b5-8e3f-e3e957fe3f25)


### Deliverable 1.  
>
> Provide a similar screenshot to the one below:
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/8a6ef80c-e99f-483e-8597-ac0afe696087)
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/2b48d1a5-4206-4127-afbb-7126260ba39e)


### Deliverable 2.  
>
> Research the Apache Logging Format. For each of YOUR log entries that reflect the **first successful (?test)**(GREEN) and then an **unsuccessful URL (totallyexist.html)**(RED) attempts, fill out a table similar to the one below.
>
> You must figure out which fields (space delimited are in your log).  There are 11 fields, and a couple has been completed for you & Apache has solid documentation:
>
> **Note:**  The field above that begins with GET has multiple fields within it.
>
> [Apache Logging Basics](https://www.loggly.com/ultimate-guide/apache-logging-basics/) 
>
> [Apache Access Log: A Detailed Introduction](https://www.sentinelone.com/blog/detailed-introduction-apache-access-log/)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/480351a2-21ad-44ca-9b41-b0fb1c787c1e)
>
> [Video Apache Web Server Access Log](https://www.youtube.com/watch?app=desktop&v=IsrjRtic5v8)
>
>
> We tried our best 
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/3f5c1f96-5377-467a-94b3-a6273cacbeb3)





