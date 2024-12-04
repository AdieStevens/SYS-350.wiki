## Overview

This week we will wipe our ESXi Host and install Windows Server 2019 (GUI) in its place.  You can run HyperV on Server Core but you still need another Windows Host to manage it.  We will therefore use the Desktop Experience.

## Booting the ISO & Installing Server 2019

1. Plugged a usb into computer
2. Opened Rufus and format the server 2019 iso from the x drive
3. Turned off my super
4. Plugged in my formatted usb
5. Turn back on my super via the KVMI Console
6. Spammed F11 and launched from usb

Then we created our password and we were in. The first thing I did was go to our windows search menu `win+r` and type `ncpa.cpl` which is a cool little short cut to our network adapters. 

I selected the adapter that was connect to my Server and changed the IPv4 Configurations to the following: 

![image](https://github.com/user-attachments/assets/53804819-7899-409e-bb6b-6a0cdce8aaa6)

Then went into sconfig, set up my timezone and set updates to manual. 

## Installing Hyper-V

To Install Hyper-V you want to go to **Server Manager -> Manage Roles and Features -> Click Hyper-V in Server Roles:**

![image](https://github.com/user-attachments/assets/b4cef19d-c99e-4ac7-b9b9-2d9a5124c6c3)

After this I left every other feature under the **Hyper-V** section as default then installed

## Creating V Switches in Hyper-V

**Creating WAN Switch**

In our **Hyper-V Manager** I selected my server then did the following: 

![image](https://github.com/user-attachments/assets/b58d35dc-76d7-43f9-ac76-d6c30dbe22e7)

![image](https://github.com/user-attachments/assets/8a87615e-ceab-4e54-915c-4d64726ac853)

Now I need to select which adapter this goes to and I want to select my ethernet8 which is the one physically connected to my server. However, I do not see that option here. So I went into ncpa.cpl clicked on “Ethernet 8” then selected properties and looked at the “Connect using:” section and saw this name: 

![image](https://github.com/user-attachments/assets/3292cb1f-ce92-463a-a493-eba10036505f)

**Creating LAN-Internal Switch**

Same thing as before but did the following: 

![image](https://github.com/user-attachments/assets/a45eba72-55f4-4101-b58d-0dc15dd704d6)

![image](https://github.com/user-attachments/assets/fb0bae37-9e69-4437-b05c-b19a16358fa7)

Now back in our Server Manager we can see all the details that have been configured so far: 

![image](https://github.com/user-attachments/assets/861d8a05-64a8-465b-9bac-91db59cfb132)

## Installing Windows Admin Center

I browsed to here https://aka.ms/WACDownload and ran the installer. After that I chose all the default settings for installation. 

![image](https://github.com/user-attachments/assets/572195fe-4e8f-438d-b26d-95e54f651e8f)

**Installing the Virtual Machines and Switches Extension in WAC**

Looks like it was already installed but if not you do: 

1. Settings
2. Gateway
3. Extensions
4. Available Extenstions
5. Search “Virtual Machines and switches”
6. Click install

To view your tools go to your server that you want to manage (superx). Then on the left side you can view your tools: 

![image](https://github.com/user-attachments/assets/a1714c93-dc34-44ff-b42b-bd9dfa653ea5)

## Hyper-V VMS: 

**Creating a HyperV pfsense VM:**

I got the pfsense iso from our class webserver. 

Go to hyperv manager then go here: 

![image](https://github.com/user-attachments/assets/6b8f8a14-5602-4bcb-b047-8fa3dd6b1120)

![image](https://github.com/user-attachments/assets/66117ea5-0d13-4328-a5af-78fc6108dd7c)

![image](https://github.com/user-attachments/assets/e853aa78-ca68-4d37-a735-550136c864bb)

Then follow along with the prompts selecting the pfsense iso we downloaded earlier (I did not take screenshots of the rest). 

Here are the final settings of my vm: 

![image](https://github.com/user-attachments/assets/d97f340a-0f90-4c7b-9334-7162243c0fab)

**IMPORTANT NOTE:** At first I did generation 1… Which led to all sorts of problems and my pfsense could not install properly. I did some research and pfsense needs generation 2 in order to work but you must disable secure boot. 

I then booted up this virtual machine and started the installation. For installation I chose all defaults. 

Then first I configured my interfaces to the following: 

![image](https://github.com/user-attachments/assets/44819d4a-ccbf-455e-be83-ffc505bd0da0)

Then next I created a new password for myself. 

**Creating a New Windows 11 VM**

Same thing as before but instead we are selecting our windows 11 ISO and using the following settings: 

![{70AAAA85-EFB7-410F-BFBB-3639E290D933}](https://github.com/user-attachments/assets/6ccdc7ad-360e-43ad-bdb4-4f5c3ccbfd64)

**NOTE:** This kept failing for me. I fixed it by changing the Network Adapter to my WAN Adapter, booted it back up then I was in the install manager. Once here I changed it back to my LAN and it worked just fine. 

**ALSO** if you get prompted to sign into windows you can hit `shift+f10` then when command prompt opens type `OOBE\BYPASSNRO` this will bypass any of the microsoft sign in options so you can get into your windows machine. 

After this you will be prompted to create a username and password. Once this is done you want to configure your internet settings, sense it is on your LAN Adapter I changed my static IPv4 settings to the following: 

**IPv4:** 10.0.5.20 

**Subnet:** 255.255.255.0

**Gateway:** 10.0.5.2

**DNS:** 192.168.4.4

**Alternative DNS:** 192.168.4.5

After that I had internet access: 

![{26E0FAC4-4236-46A6-AD89-4D700F1940BF}](https://github.com/user-attachments/assets/c0f20973-e6b2-42f4-9c9a-61c5edb0b3dd)

## Review: 

This lab was actually not too bad. Hyper-V Manager was super easy to work with, there was a couple hiccups here and there but all it look was a quick google search and my problems were solved. I am not going to review the problems I have again because any problems I had were addressed in my documentation above. 