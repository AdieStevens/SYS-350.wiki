# Lab Description - 4 Parts 

**Part 1: Installation of ESXI on your SuperMicro Server**

The rough steps you will take, document, and test include:
* Access the server console iKVM
* Boot to an ESXi8 Installer USB Stick
* Install ESXi 8
* Configure the Management Network

**Part 2: Configuration of Data Stores**

Once ESXi is installed you will configure your extra disk as a repository for your Virtual Machines and ISOs

**Part 3: Creating an Internal Virtual Network**

Just as you've seen in classes before, where you've had your own LAN, we will create a virtual switch and portgroup for our own Enterprise Network

**Part 4: Configuring your Firewall and Management System**

Ok, your virtual resources also need to communicate externally, we will do this by creating a firewall with one leg on Freeman/CYBER and the other on your virtual LAN.


# Part 1 

**Create a bootable ESXi USB**

1. First we wanted to download Rufus and run the installer
2. Next we want to select our blank USB in Rufus
3. Then we selected the ESXi ISO 
4. Left all the defaults 
5. Let Rufus format it 
6. Select `yes` if Rufus ask you anything 

**Installing ESXi on our SuperMicro**

1. Plug in USB to the Super
2. Browse to your Server console 
3. Restart your server (fyi I was super17) 
     *  "Set Power Reset" in KVMI/HTML5 
4. Select the smallest disk
5. Set root password 
6. After installation was (hopefully) successful your server will reboot automatically 

**Configure Network**

1. Go to "Configure Management Network" 
2. Hit `Enter` on `IPv4 Configuration` and type in your assigned IP and Gateway
3. Go back and hit `Enter` on `DNS configuration` and type in your assigned DNS Addresses 
![image](https://github.com/user-attachments/assets/b69a23a3-16be-43ba-9e26-ad601fc3f375)
![image](https://github.com/user-attachments/assets/8d7fe78b-0c43-46d0-8ebb-6be70a121bd5)

4. Now in the server room we had to plug an ethernet cable from our SuperMicro eth port 1 to switch
5. You will see in your Management Console which port is connected 
6. Make sure you select which one is connected by hitting your `Space Bar`
![image](https://github.com/user-attachments/assets/814c1dd4-2979-44d4-b22c-7bc9242e419b)

# Part 2

**Configuring Datastores**

After **Part 1** you should now be able to access your server via the web with the IP address you have given it. 

1. In this web interface, on the left pane go to **Storage**
2. Then click **New Database**
3. Select all the defaults and give it a name (e.g: datastore2-super17)
    * Also rename your first datastore to match your naming scheme 
4. Then select this database and click **Datastore browser**
5. In here create a new directory called **isos**
6. Then upload pfsense and ubuntu isos to this directory
7. If successfull should look like this: 

![image](https://github.com/user-attachments/assets/f783ac9f-9c31-45fb-881e-f90cdf46b986)

# Part 3

**Creating an Internal Virtual Network**

Now we need to create a virtual switch: 

1. In the your servers console like before, go to **Networking**
2. Then in at the top click **Virtual Switches**
3. Then click **Add standard virtual switch**
4. The name we gave it was **350-internal**
5. Keep the defualts and select **ADD**

![image](https://github.com/user-attachments/assets/af4bfc1e-0217-4333-a915-d251832469bb)

**(Showing up as red because I already made it but came back to get a screenshot of what it would look like)**

Now we need to create a virtual port:

1. In the same **Networking** console go to the top and click **Port groups**
2. Click **Add port group**
3. Then we gave it the same name as our switch: **350-internal**
4. Hit the drop down in the **Virtual switch** section and click your **350 Internal** switch
5. Select add

![image](https://github.com/user-attachments/assets/27beeb77-83c1-43bd-8894-665abb2b3e91)

6. Now in your **Port group** console you can see your new virtual port is assigned to your new virtual switch. 

# Part 4

**Configuring your Firewall and Management System**

**Firewall (fw01)**

1. On the left pane side go to **Virtual Machines**
2. Then click **Create / Register VM**
3. For out installation these were our VM Configurations we followed: 

![image](https://github.com/user-attachments/assets/53de9732-e27d-4e8f-aad0-b82c622b4ca2)

4. After that, power on your VM and I personally chose the default settings with everything 
5. When you get launched in and see the main menu select **Option 8**
6. Now in Shell type **passwd**
7. Set your root password
8. `Ctrl C` to exit back to menu
9. Select **Option 2**  to configure IP addresses
    * Select either WAN or LAN 
10. When asked if you want to configure via DHCP select **NO**
11. Then type in your given IP address with subnet (Only give a gateway to your WAN - No gateway for your LAN) 
12. For gateway select yes for default
13. Then select no for all other options

![image](https://github.com/user-attachments/assets/66a52952-5a65-42f9-a2f5-67cc9440cbb7)

**Management System (mgmt01)**

1. Followed the following instructions below: 

![image](https://github.com/user-attachments/assets/c9b660be-655b-44f9-9042-f2b4aacf65fd)

![image](https://github.com/user-attachments/assets/7f5b89ab-57b8-4bb7-9302-73823a224b49)


2. Now we need to finish up configuring our Firewall. We can do this through mgmt01 
3. Browse to your gateway (LAN IP) 
4. Now go through the wizard and change the follow values (If values are not listed below keep them as default) 
   * Hostname: pf17
   * Domain: adie.local
   * Primary DNS Server: 1.1.1.1
   * Unchecked **Unblock RFC1918 Private Networks**
   * Secure your admin password 
5. After your set these values and the rest leave defualt you should now have access to the internet: 

![image](https://github.com/user-attachments/assets/9619d392-8ce6-4078-a845-3aa405660c22)


**Snapshots**

Take snapshots of your VMs when you are finished! This way if you mess up in the future you can revert back to when it worked! 


## Reflection

This lab was super straight forward as long as I took my time. There were a few times where I would try to run through the directions and that is where I would find trouble, as long as I took my time, followed directions slowly and took a note of whatever I did I was fine. The only situation I ran into this lab was deploying my FW VM (it kept failing to launch when I powered on my VM). To solve this I simply just went back and selected all the defaults. 
