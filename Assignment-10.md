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


## `Step 1: Normal set-up like any host in the infrastructure`
>
> web01 requirements:
> * IP: 10.0.5.9/24
> * Hostname: blog01-yourname
> * Named sudo user - Lily 
> * If needed password: Gu!nea032204(ove
> * Gateway: 10.0.5.2
> * DNS Server: 10.0.5.6
> * Search domains: lily.local

### Now adding blog01 to the ad01 
>
> Go to ad01 and write DNS Manager > lily.local > New Host (A or AAAA)
>
![image](https://github.com/LPouliot/Sophomore-Fall-SYS-255-02-Sysadmin-Net-Services-/assets/113251856/60e0cc36-feb7-4906-8796-5720e75daa14)
>
> Fill out the information, **don't forget to refresh!** Click Add Host
> * Name: blog01-lily
> * Fully domain name: blog1-lily.lily.local
> * IP address: 10.0.5.9
> Should then be in Reverse Lookup Zones


### Step Two: After that, install HTTP server, and Blog with **AD ACCOUNT**
>
>
> Picked [MediaWiki](https://en.wikipedia.org/wiki/MediaWiki) as the blogging or content management software installment.
>
> [There is a little installment page on this website.](https://www.mediawiki.org/wiki/MediaWiki) Make sure to be in the VM when this happens.
>




