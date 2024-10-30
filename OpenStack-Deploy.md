## Installing OpenStack

```
# Install MicroStack from the beta channel
sudo snap install microstack --devmode --beta

# Initializing Microstack
sudo microstack init --auto --control #Takes 15 - 20 minutes

```

## Accessing Openstack 

While Initializign Microstack you should recieve an IP address that containts the OpenStack web UI. By Default it is 'http://10.20.20.1/."

Once browsed here you need the default admin password which you can obtain by running the following code: 

```
sudo snap get microstack config.credentials.keystone-password
```

Once logged in you will see your landing page:

![{FCD6F9D3-C147-46A5-8CBE-0379787E441E}](https://github.com/user-attachments/assets/c405d50a-a784-449d-bf68-0b7dd08c577d)

We can browse to **Compute -> images** and see that an image of the **CirrOS** was added by defualt during the build. We can use this OS to run our first test OpenStack Instance with the following code: 

```
microstack launch cirros --name test
```

Then the result output will give you information on how to SSH into this new test instance

## Review

This lab was super easy. There was only one part that gave me trouble: 

**Setting up CDR:**

Setting up CDR on my Ubuntu box kept failing to fix this I restarted my box, deleted all records of CDR.deb files then did the following: 
```
sudo apt update
sudo apt upgrade

# Browse to CDR and download .deb file
cd /Downlaods 
sudo dpkg -i chrome-remote-desktop_current_amd.64.deb
# Then ran the given script from chrome to set up the connection
```

