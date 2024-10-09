# Lab Overview

This is a 2 Part Lab:
* Part 1 is nesting ESXi Hosts as VMs on our existing ESXi physical host (superX)
* Part 2 is creating and using Templates for Ubuntu 22.04 and Rocky 8
* The 2 Parts are not really related!

# Part 1: Nested Virtualization

## Step 1: DNS Entries on ad350

Create DNS and PTR records for the following systems
1. nested1: 10.0.17.20
2. nested2: 10.0.17.30
3. nested3: 10.0.17.40

I did this through **Server Manager -> Tools -> DNS** then just added the A records to my forest and select **Create Assoicated PTR**

To verify: 

![{00CE2051-B075-4436-960C-62235555EF8D}](https://github.com/user-attachments/assets/1b53c9ac-2021-4aca-a752-35f58cbdf8f9)


## Step 2: ESXi Auto-Start

Using ESXi web console, make sure that fw01, mgmt, ad and vcenter autostart in that order
1. Under actions for the VMs - Enable Autostart in the order listed
2. Then, go to Host-Manage-System-Autostart
     * Edit Settings - Enable Autostart on Host
     * Verify order is correct: 

![{9A70D335-09A2-48D0-BA62-DD8188520AA8}](https://github.com/user-attachments/assets/ba3faaaa-dfb7-47f5-b075-8fc4586a7ecb)

## Step 3: 3 ESXi Virtual Appliances

**You can install the ESXi appliance using an OVA template file.**

To deploy an OVF template you can do this by right clicking your host and clicking **"Deploy OVF Template" **

![{940919E9-B3BB-440F-BB67-2EF08B881BA9}](https://github.com/user-attachments/assets/10f11ecc-8864-4ef6-9417-c93fe2178fba)

In vcenter, this can be done by pointing to an OVA file via URL of our class server:

`http://192.168.3.132/esxi.ova`

**However**, this did not work for me. So instead I had to manually download this .ova file from `http://192.168.3.132` because I kept getting a **403** error. 

Final Review should look like this: 

![{C2B1F07E-2C11-46BA-AFA6-954DD903AC54}](https://github.com/user-attachments/assets/a2e8bfcf-f175-402b-a3a7-1c5bc6dcbefe)

Now we copy these **SAME** exact steps but for nested 2 & 3 only chaning the **hostname** and **IPv4 address **

**NOTE:** In order to make nested virtual networking work, you will need to hunt down and tweak the vSwitch settings for 350-Internal as shown below. (From ESXi Host Site - Networking- 350-Internal- Edit Settings- Security

![{275B3800-1695-4024-8F4D-763D06EA0D61}](https://github.com/user-attachments/assets/3ef2c508-f716-487e-a70f-76dc07ae7244)

**Next,** we had to add nested1,2,3 to your sys350 datacenter

First this did not work for me because they were not connected to our 350 network. Had to just power them on, wait for them to connect, and to verify they were connected I pinged there hostnames. 

Then I could add them to the sys350 datacenter: 

![{FD94353C-C857-46AF-B6FF-079382B59412}](https://github.com/user-attachments/assets/a4495489-82e8-433e-91f5-8b062538ced3)

After the hostname prompt I kept everything on default making sure lockdown mode was **disabled**

This is what it should look like after adding them to your sys350 datacenter: 

![{AD038E5E-C8C5-4DCE-B1D6-F80173C28A4C}](https://github.com/user-attachments/assets/376129b2-61f3-4f74-aa8d-f4aabfa6189b)

# Part 2: Templates (convert VM to Template- then Clone!)

## Step 1: Configure DHCP on your 350-Internal Network: 

I personally did this through pfsense on **mgmt:**

1. Browse to LAN IP `10.0.17.2` (remember your credentials!)

2. Then go here: 

![{ECEB7D2E-FA47-4AEB-87DC-C922ACE36C76}](https://github.com/user-attachments/assets/b82a5507-80dc-4d26-9645-43a0c85aa4fd)


**EVERYTHING** was left blank except the following: 

1. Range: `10.0.17.100 - 10.0.17.245`
2. DNS: `10.0.17.4`
3. Check on "Enable DHCP server on LAN interface" 

## Step 2: Create an Ubuntu VM

Here I created a new virtual machine like I usually do. For Ubuntu I left the setup all default **except** the following: 

1. Expand Hard Disk and select - Thin Provision
2. CD - Point to ubuntu iso on your database

Then powered on. Followed the default installation and set up an account called "deployer"

From here if you go into terminal and do `ip addr` you can see that we got an IP from our DHCP

Next we want to install Perl and VMtools. **NOTE:** This is not very straight forward in ubuntu. In order to do I did the following: 

1. Installing VMtools from vcenter onto my ubuntu box
2. Went into ubuntu terminal 
3. `Sudo tar -zxvf “/media/deployer/VMware Tools?VMwareTools-10.3.24-18733523.tar.gz” -C /tmp`
4. `Cd /tmp/vmware-tools-distrib`
5. `Sudo ./vmware-install.pl`
6. Select all **default** options
7. `sudo apt-get update`
8. `sudo apt install perl`
9. Restarted VM to make sure VM-Tools were installed 
10. Powered down
11. Remove CD -> point to host device 
12. Took a snapshot

## Step 3: Conversion of VM to a template

Right-click on the powered down ubuntu VM and select **Template -> Convert to Template**

![image](https://github.com/user-attachments/assets/acf9fc59-3f99-4665-80ad-f9dab12ce1ec)

Next go to "VM Customization Specifications" in shortcuts 

In here I did the following (If I do not mention it in this list I left it default): 

**Name:** Ubuntu-20.04-Specification

**Target guest OS:** Linux

**Classification:** Check off "Enter a name in the Clone/Deploy Wizard" 

**Domain:** adie.local 

**Time Zone:** America / New York / UTC 

**Network:** Select Manual -> changed IPv4 to "Prompt user"

**DNS:** 10.0.17.4

**Overview: **

![image](https://github.com/user-attachments/assets/e40278db-ce2e-4c35-b1b7-06b7c24f0e13)

## Step 4: Create New VM from Template: 

**This was pretty straight-forward**

1. Created a VM from Template called Ubuntu-01-adie using my Ubuntu 22.04 template

2. When deploying select "Customize the Operating System" -> Picked my "Ubuntu-22.04-Specifications"

3. You will then be prompted for Computer name and IPv4 address 

4. You can see in task below when it is completed: 

![image](https://github.com/user-attachments/assets/0e79dc68-1546-466c-b9d8-3ce891417131)

## Step 5: Create a Rocky VM -> Template -> Cloned VM

So you are now doing the same thing as before but with Rocky. It is pretty straight forward pretty much do all the defaults **BUT AGAIN** thin provision hard disk and point to Rocky ISO

**NOTE:** Rocky installation is a little different, but its pretty common sense. Create root password, user and select your hard disk as your drive on which to install from. 

Install vmware tools through vcenter 

Then go into your Rocky box and run the command: 

`sudo yum install open-vm-tools`

`reboot` just to ensure vmware tools are installed

Poweroff -> remove cd -> point to host device -> snapshot

**Converting to template:**

Do the **SAME** thing as before but with different names obvouisly. 

Wait for task to complete: 

![image](https://github.com/user-attachments/assets/40130e85-93fe-4635-89f4-3d7d45255a55)

Then finally boot up to get your IPv4 address. 


## Reflection

This lab wasn't neccassarily hard but it did take some time. I had some problems installing VM Tools on different Operating Systems. All it took to solve this was simply a quick google search (e.g: How to install vmtools on Ubuntu Version x.x).  I also ran into trouble getting an IP address from my DHCP server on my rocky clone, instead of setting my own custome IP. I did the same thing as my ubuntu template (which got its own IP), but for some reason it wasn't working. When I cloned my rocky VM it even prompted me for an IP address which means the template was set to custome which is what I wanted. I never did figure out why this happened, BUT, my clone still got a valid IP from my DHCP server so I wasn't too mad about it because it was still connected to my environment. 
