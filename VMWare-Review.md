## Lab Overview

**Goal:** the goal is to build the following network: 

![image](https://github.com/user-attachments/assets/81acc162-0ca7-4ff0-b962-9cca466bb99c)

**NOTE:** This lab was an overview of what we have learned. Most of this documentation will be refering to previous labs we have done. 


**Network Chart:**

| **Name**         | **Address**   |
|------------------|---------------|
| LAN              | 10.0.17.2      |
| DMZ              | 10.0.18.2      |
| MGMT             | 10.0.19.2      |
| web01-adie       | 10.0.18.11     |
| web02-adie       | 10.0.18.12     |
| backup01-adie    | 10.0.19.11     |
| monitor01-adie   | 10.0.19.12     |


## Adding DMZ and MGMT Networks on Host

I did this part following part 3 of our [Hypervisor Setup](https://github.com/AdieStevens/SYS-350/wiki/Hypervisor-Setup) Lab

Then went over to vcenter hit edit on my fw01-adie settings and added them as network adapters: 

![image](https://github.com/user-attachments/assets/8605a185-2cc2-4e1b-8ad7-12b42fa73495)

Then went back into my pfsense console and typed option 1 to confirm I have **em2** and **em3**

![image](https://github.com/user-attachments/assets/bcc27248-6025-4f2e-ae70-59fbee803526)

When configuring these firewalls I followed this 
[part 4](https://github.com/AdieStevens/SYS-350/wiki/Hypervisor-Setup) of the hypervisor setup

Then here are my newly created interfaces: 

![image](https://github.com/user-attachments/assets/b39dedd1-4cec-4a11-ad60-6fcda99cbcc1)

## Cloning Rocky Template to 2 New servers: 

**We want to do the following with these two new servers**

**1. Cloning:**

I followed [part 2](https://github.com/AdieStevens/SYS-350/wiki/Nested-Virtualization-and-Templates#part-2-templates-convert-vm-to-template--then-clone) of our Nest Virtualization and Templates lab. 

**2. Place on DMZ Network:**

Just did this after vm was deployed by editing settings and changing network adapter from **350 internal** to **dmz-350**

**3. Configure Apporpiate IP addresses/settings**

You can find my addresses in my network chart at the beginning of this documentation. I did this while deploying

**4. Install Apache:**

**BEFORE** I could install apache I had to create a DMZ firewall rule to allow traffic to the internet because by default new opt1 adapters block all traffic. 

![image](https://github.com/user-attachments/assets/1600ba6e-ef0f-4b34-925c-c3328b59235c)

After this was done I ran the following: 


```
#Install apache
sudo dnf update -y
sudo dnf install httpd -y
sudo systemctl enable httpd
sudo systemctl start httpd
sudo systemctl status httpd 

#Configure Webpage
cd /var/www/html
sudo vi index.html
# Then just type my name and hostname

#Configure Firewall
Sudo firewall-cmd –permanent –add-service=http
Sudo firewall-cmd –permanent –add-service=https
Sudo firewall-cmd –reload
```

Then I followed these EXACT same steps for web02-adie just changing the IP address by 1

## Clone Ubuntu Template for 2 New servers

This was super easy. I just followed the steps above, again from [here](https://github.com/AdieStevens/SYS-350/wiki/Nested-Virtualization-and-Templates#part-2-templates-convert-vm-to-template--then-clone). However, no need for internet access yet so I just gave them there respective IP addresses and hostnames then I was all set. 

## Configure Firewall Settings:

**For our firewall settings we want to create the following rules:**

* Allow both DMZ and MGMT to access the Internet

* Allow MGMT and LAN to access DMZ 

* But, not vice versa (DMZ should not be able to initiate connections to MGMT and LAN)

* Allow web (80,443) from anywhere to DMZ

Here is what each network adapters rules looked like:

**LAN:**

![image](https://github.com/user-attachments/assets/5726a2cd-1ab4-4e71-a9cc-f80c96d9e3af)

**MGMT:**

![image](https://github.com/user-attachments/assets/7d9971e6-2fec-4522-9125-ada0708e9d75)

**DMZ:**

![image](https://github.com/user-attachments/assets/45f02f3f-f42b-496b-bbe3-c9a415e2a8bc)

**IMPORTANT FIREWALL NOTE:**

ORDER DOES MATTER. Make sure you put any blocking rules above allow rules. 

## User / Roles

For this last section I did the following:


1. In AD Created two new groups - webdev & sysadmin

2. Put 2 users in each of those groups:

**webdev:** Bob & Charlie
**sysadmin:** Alice & Max 

3. Created two new folders called "sysadmin" and "webdev" then I put the new vms created in their respective folder: 

![image](https://github.com/user-attachments/assets/78c6d644-e709-410c-88f9-f27e95fd3260)

4. Created vcenter role that webdev group can only access web01 and web02. 

Did this by following this Task 2, Part 2 of this [lab](https://github.com/AdieStevens/SYS-350/wiki/Storage-and-Roles#task-2---part-2)

5. Created vcenter permission that sysadmin group can only access web01, web02, monitor01 and backup01. 

Did the same thing as above 

## Review

This lab was not bad but I did run into a few issues: 

**1. New networks did not have internet connectivity:** 

By default the two new networks I added (MGMT & DMZ) did not have internet connectivity. This took me awhile to figure out why but it was because when adding new opt1 & 2 adapters they block all traffic. To get around this I just created a new rule in pfsense to allow all traffic. 

**2. Not able to sign into vcenter**

I had to reboot my server and when I did it left my AD. To fix this I just had to follow the indentity sources part of this [lab](https://github.com/AdieStevens/SYS-350/wiki/AD,-VCenter-and-SSO-Intergration). Then I rejoined my AD and I was able to log back into vcenter. 

**3. Licensing Issue:**

License expired halfway through lab. Pretty self explanatory how that would cause issues. 



