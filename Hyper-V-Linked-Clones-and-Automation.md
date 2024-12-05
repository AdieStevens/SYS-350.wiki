## Lab Goal: 

Linked Clones are exceptionally handy when fast deploys are needed and when a good deal of the OS's disk footprint can remain static. They become less so when massive features and security updates occur frequently. We are going to use a relatively painful process to create a linked clone with the goal of automating this with a couple lines of powershell at the end of this milestone.

## Parent Disk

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


