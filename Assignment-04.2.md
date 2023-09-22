# SYS255-Module 04 / Linux File Permissions 

## `Notes and Instructions:`

## [Google Module04.2](https://docs.google.com/document/d/1Rq6f_kxW1rLX2G0KxeNF8OsWDl9qsdqbPbRm5fSL_ZI/edit#heading=h.tmir6mzdfysa)

> An understanding of basic linux linux user, group and file permissions is necessary to build, deploy and secure linux systems.  
>
> This companion video and our friends at google should provide enough information for you to properly secure the /accounting and /management directories on dhcp01.
>
> Watch the [file permissions video](https://drive.google.com/open?id=1Ik1D2q3U1UK0SnsT51dQCxB-gfklBaPh) and create the users, directories and groups described in the video. 



>  ### Create a new user called Fred, and two new groups called Marketing and Management.
>
> * Bob and Fred should be in the Marketing Group.
> * Alice should be in the Management Group.

> ### Create directories /marketing and /management.
>
> Solve the following file access control issues:
> * 1) Only the marketing group should have access to a file you create called /marketing/newproducts.txt
> * 2) Bob and Fred should be able to see newproducts.txt, but only Fred should be able to modify the file (chown)
> * 3) Alice is the manager.  The new file, /management/bobreview.txt should only be accessible to Alice and the management group

***

> SSH to DHCP on wks01 
















