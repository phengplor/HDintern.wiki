Internship Project 1

At HD, we have a server (get server name) that hosts our lower dev environment websites. When we need to create a new site, we have to create the website in IIS, create the necessary bindings, and add an entry into out DNS pointing to the new site. We would like to have a script that will create the website, add bindings, and dns entries. 

Requirements:
Url for new sites should follow the convention {clientName}.beta.hansondodge.com
Script should be able to check for duplicate names and let the user know that a new name will have to be picked
Once the site is created, an entry should be added to the company’s internal DNS.
This script should live on the dev web server (Jon will get the name of the server).
Should be stored on open github repo


Should read up on:

IIS
Powershell
Internal DNS setup



Resources:
https://msdn.microsoft.com/en-us/library/ms525006(v=vs.90).aspx
https://gist.github.com/ifrahim/9231677

Next Steps (For 9/18)
All questions answered
Clear understanding of IIS, Powerscript, DNS infrastructure
Rough design of script (Pseudo code)



QUESTIONS


What is Apach? Is it used here at HD? 
