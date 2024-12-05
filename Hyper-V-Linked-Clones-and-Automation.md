## Lab Goal: 

Linked Clones are exceptionally handy when fast deploys are needed and when a good deal of the OS's disk footprint can remain static. They become less so when massive features and security updates occur frequently. We are going to use a relatively painful process to create a linked clone with the goal of automating this with a couple lines of powershell at the end of this milestone.

## Part 1 - Parent Disk

First we want to create an ubuntu24-base vm and prepare it for cloning. Here are the settings for my ubuntu machine: 

![image](https://github.com/user-attachments/assets/f4f0540c-da92-4665-9726-45b3f798925a)

Then we want to use the following script to baseline our machine

```
#!/bin/sh
#script to prepare ubuntu desktop vm for cloning
apt-get dist-upgrade

#open ssh
apt-get install -y linux-tools-virtual linux-cloud-tools-virtual
cat /dev/null > /var/log/wtmp 
cat /dev/null > /var/log/lastlog 
rm -rf /tmp/*
rm -rf /var/tmp/*
rm -f /etc/ssh/ssh_host*
rm -f /etc/udev/rules.d/70-persistent-net.rules
cat <<EOL | sudo tee /etc/rc.local
#!/bin/sh -e
test -f /etc/ssh/ssh_host_dsa_key || dpkg-reconfigure openssh-server
exit 0
EOL
echo ubuntu > /etc/hostname
apt-get clean
history -c
history -w
chmod +x /etc/rc.local
systemctl stop apt-daily-upgrade.timer
systemctl disable apt-daily-upgrade.timer
systemctl stop apt-daily.timer
systemctl disable apt-daily.timer
sudo apt autoremove -y
#truncate the machine id to avoid duplicate dhcp
echo > /etc/machine-id

echo "remove git repo and then issue a shutdown - h now"
```

This script was taken from [here](https://github.com/gmcyber/480share/blob/master/hyperv-ubuntu-sealer.sh)

So we want to download this script locally and run it: 

![image](https://github.com/user-attachments/assets/7108926b-09e7-402f-a3d4-6570fb576289)

I then powered off my vm and took a snapshot (Checkpoint)

![image](https://github.com/user-attachments/assets/790d0659-6418-4d4b-80b7-38b0a51633a7)

I then ran some test to just double check that my snapshot was working properly. I can confirm that my snapshot / checkpoint works. 

Finally we wanted to find our VHD file associated with our ubuntu image we just created and give the file read only permissions: 

![image](https://github.com/user-attachments/assets/a094d606-30fa-4f23-b49e-f6c441147252)

A parent disk should be set to read only for the following reasons: 

1. Data integrity
2. Prevent Accidental Changes
3. Efficient Disk Usage

## Part 2 - Child Disk

Now we want to figure out how to create a new virtual difference disk called ‘sonofubuntu.vhdx’ with the parent value being the base disk you just created.

To do this I went into my **Hyper-V Manager** right click my super and clicked **new**. Then the I did the following: 

![image](https://github.com/user-attachments/assets/236794ee-8001-46ab-91b1-6bacea0d13c1)

![image](https://github.com/user-attachments/assets/f58e9476-24f9-47a3-9267-d5ca13860231)

![image](https://github.com/user-attachments/assets/a59f168f-7ff6-4973-b638-d24d96e51060)

The summary should look like this: 

![image](https://github.com/user-attachments/assets/e3b554cf-f5dd-4e92-bcda-849a074b7333)

Now create a new vm called ‘sonofubuntu’ that uses the difference disk, sonofubuntu.vhdx as an existing disk

![image](https://github.com/user-attachments/assets/2b50c595-953d-41a8-8fd2-982df70dc51c)

![image](https://github.com/user-attachments/assets/133a0c42-a5bf-400a-b7d4-16d87155cdc7)

![image](https://github.com/user-attachments/assets/3c8b69c4-9612-499e-bb2e-69c7e363e039)

Here are my settings: 

![image](https://github.com/user-attachments/assets/bdc93db5-ceaf-478f-b8d3-ff1446f332b0)

Now if we look at the attributes of our sonofubuntu.vhdx you will notice a big difference: 

![image](https://github.com/user-attachments/assets/30f06890-a5ef-42d5-9f33-193e0b510bf3)

## Part 3 - Automation

Now first we want to do some simple automation: 

**1. Stop sonofubuntu:** 

![image](https://github.com/user-attachments/assets/e2d4c169-b807-4281-b07a-e6e1efed7739)

**2. Take a checkpoit tof sonofubuntu called "snapshot1"**

![image](https://github.com/user-attachments/assets/7209665f-4452-4b78-ad92-fb5779563de0)

**3. Start sonofubuntu:**

![image](https://github.com/user-attachments/assets/363bebce-e947-4fd5-a630-99e5a0b53e86)

**4. switch sonofubuntu to another network (Previously on WAN):**

![image](https://github.com/user-attachments/assets/33131a25-d93d-4c3b-abb7-745c025fe031)

**5. Create a new Base VM using an OS that is not Ubuntu.**
**Research & write a script to automate the creation of a Linked Clone of your new OS base image using Powershell. Provide a screenshot of your successful script/command(s) and a screenshot of your running OS and the virtual properties of your child disk**

First I created a new parent disk like I did before but with a new virtual machine. I chose Rocky as it is the only one I had not done here. 

Here is my summary and settings for my new parent rocky machine: 

![image](https://github.com/user-attachments/assets/ebdee34e-d9d9-4f16-ba39-0d40e95053a0)

After this was done and I installed rocky I created a snapshot and changed the attributes to read only then I was ready to begin my automated process. 

**First** we want to create a new virtual difference disk with the parent value being the base rocky disk we created: 

![image](https://github.com/user-attachments/assets/e74e50f0-008f-4206-9bb0-e2f101574184)

**Next** we want to create the vm that I called "rocky-clone" that uses that difference disk as an existing disk: 

![image](https://github.com/user-attachments/assets/a76afad4-078d-4b7f-8b11-15e1977598f6)

**Finally** I just needed to turn off secure boot or else it would not boot:

![image](https://github.com/user-attachments/assets/eda8813e-aa9f-463d-9779-3d922a3220c1)

Now I have a running clone rocky with screenshots of the difference of properties in the two disks we created: 

![image](https://github.com/user-attachments/assets/eaa497af-bef5-4d8f-9aac-299f1dd36931)

**Parent**

![image](https://github.com/user-attachments/assets/4aa3d601-a8b0-427d-bbfb-cdadabab884c)

**Child**

![image](https://github.com/user-attachments/assets/4c1651db-ce3d-4ee5-a899-894046bf1d14)

## Reflection: 

**Lab Reflection:** I actually really liked working in Hyper-V it was a really smooth process for me the only bumps in the road I had were always with some sort of firmware settings but all it took was a quick google search to resolve. 

**Automation Reflection**

vCenter + adhoc pyvomi automation was fun and very powerful. There was really no limit as to what you could automate to make your life easier. It was a little time consuming with some of the automation we were working on but with experience in python I was able to pick it up. 

We did not do much with Hyper-V Automation. With what we did do it was very very simple one liner commands that got the job done.

As to compare the two it is a little tricky because I we got a lot more practice with vCenter automation then we did with Hyper-V Automation so I could not really pick one a favor over the other. If I had to choose I would go with vCenter just solely because I have more practice with the automation process. 
