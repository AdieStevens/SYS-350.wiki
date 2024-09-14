# Lab Overview: 

In Milestone 2, we are going to attempt to complete all of the typically slow housekeeping procedures such as AD installation, vCenter installation & update, and licensing that are a necessary part of our enterprise. Be prepared to kick off a task, get a cup or two of coffee, walk the dog, do some journaling. Come back to the console every 15 minutes to interact as necessary to complete the long running process you are working on. It is imperative you have this lab complete before the next milestone begins.


# Part 1 

**Add Server 19 and VCSA ISOs to DataStore 2**

On Datastore2-superx: 
  * Go to your datastore browser, click into the ISOs folder
  * Select upload, then navigate to X:\ISOs\F24\SYS-350
  * Select & upload WinServer 2019 (‘server eval’) and VCSA ISOs

# Part 2 

**DC1-350**

Create/Register new VM

Select your WinServer 2019 ISO 

Specs: 
* Name: dc1-name
* OS Version: Microsoft Windows Server 2016 or later (64-bit) 
* Storage: Datastore2-superx
* CPU: 2 
* RAM: 8 GB
* HD: 90 GB
* Network adapter: VM Network (For now) 
* CD/CVD: Your Window Server ISO

Choose **Standard Eval Desktop Expierence** for your operating system 

Choose **Custom Install**. Select drive avaliable

Windows Server is now installing... wait

When you reach this page: 

![image](https://github.com/user-attachments/assets/5a4c244a-f5df-4dce-8548-4e076dee21f8)

Hit `ctr+shift+f3` to enter audit mode

Open powershell and type `sconfig`

Press option 6 and install **ONLY** recommended updates. Then set updates to **manual** and time zone to **EST**

Now we want to run our [sysprep](https://raw.githubusercontent.com/gmcyber/480share/master/ssh-prep.ps1) script. To do this in powershell run the following commands: 

1. `wget https://raw.githubusercontent.com/gmcyber/480share/master/ssh-prep.ps1 -Outfile name.ps1`
2. `ls` to confirm you got it 
3. `Set-ExecutionPolicy RemoteSigned`
4. `.\name.ps1`
5. If it doesn't run try `Unblock-file .\name.ps1`

There is a chance it might fail. Go into that script and just do one line at a time. 

Next, install VMWare Tools
* In esxi -> actions -> Guest OS -> Install VMWare Tools
   * This mounts CD/DVD in Server 2019 and from there you can run setup64
   * Do the typical installation

Then **Poweroff**

* Change network to 350 internal
* Change CDROM to Host device
* Take Snapshot called Base

**Network Configuration**

![image](https://github.com/user-attachments/assets/dee8e015-ef9a-448d-a48b-8e2c12047de7)

After this we want to add ADDS/DNS with Management Tools 

1. `Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools`
2. `Install-ADDSForest -DomainName “adie.local”`
3. Set **Forest** password

After this your server will reboot

**NOTE:** I was stuck on this for awhile because my fw01 was powered off... So don't make the same mistake as me

After reboot you can do `Get-ADDomain` to see if your domain is working: 

![image](https://github.com/user-attachments/assets/52a1230e-3cd4-4d34-8998-96e569408bd6)

Next we want to **Add an Admin Domain user** to do so in powershell: 

* `$pw = Read-Host -Prompt 'Enter a Password for this user' -AsSecureString`
* `New-ADUser -Name adie-adm -AccountPassword $pw -Passwordneverexpires $true -Enabled $true`
* `Add-ADGroupMember -Identity "Domain Admins" -Members adie-adm`
* `Add-ADGroupMember -Identity "Enterprise Admins" -Members adie-adm`

Then we need to create A and PTR Records for: 
1. fw01: 10.0.17.2
2. mgmt01: 10.0.17.100
3. DC01: 10.0.17.4
4. SuperX: 192.168.3.x
5. vcenter: 10.0.17.3

First we want to install DNS if not done so already

* `Get-WindowsFeature | where {($_.name -like "DNS")}`
* `Install-WindowsFeature DNS -IncludeManagementTools`

Then create our reverse DNS zone creation: 

* `Add-DnsServerPrimaryZone -Networkid "10.0.17.0/24" -ReplicationScope "Domain"`

Then create A and PTR records through powershell: 

* `Add-DnsServerResourceRecordA -Name "fw01-adie" -ZoneName "adie.local" -AllowUpdateAny -Ipv4Address "10.0.17.2" -TimeToLive 01:00:00 -CreatePtr`

Do the same for the rest of your records you want to create

# Step 3: Vcenter Installation: 

**Preperation**

First in **mgmt01** we want to change our wired connection to the following to point to our dns: 

![image](https://github.com/user-attachments/assets/8cc76e71-38ee-47f9-8d80-052227eadaf2)

Then I powered off mgmt01 and mounted my VCDROM drive to our vmware iso: 

![image](https://github.com/user-attachments/assets/736b1689-a394-4cd9-9a10-aa2ae5e3a84a)

Then once powering back on I verified that my network connectivity worked: 

![image](https://github.com/user-attachments/assets/140f0e56-8460-4585-a285-cd3c4c1f1f74)

Next I went into my vcenter and made sure my esxi was synced with pool.ntp.org: 

* Manage -> system -> Time $ Data -> Edit NTP Settings -> changed to the following: 

![image](https://github.com/user-attachments/assets/39fc1266-b947-47f1-bc2b-ed0370f7a63b)

**Now Preperation is done and we can install vcenter**

**Stage One**

First make sure mount is connected: 

Then run the installer: 

![image](https://github.com/user-attachments/assets/f99cb107-fc3c-46fe-9fa7-edca91be420a)

Target: 

![image](https://github.com/user-attachments/assets/ebb245af-5b41-4be2-8bab-c8e4203612b3)

Click **yes** on certificate warning

Setup name and password (**DO NOT** forget password) 

![image](https://github.com/user-attachments/assets/3510bab9-856c-4740-9df3-d4808cf27e29)

Size:
  
* Deployment Size: small
* Storage Size: Default

Database: 

* Datastore2-superx
* Enable Thin Disk Mode

Network Settings: 

![image](https://github.com/user-attachments/assets/ae96416c-3c56-4eda-b48d-445f1f9a2e3d)

Select Finish and wait for stage 1 to **Complete**

**Stage Two**

First you want to enter in your ntp server we configured earlier. At first this may not work, I simply just waited retyped in `pool.ntp.org` and it worked. 

![image](https://github.com/user-attachments/assets/0f567a0c-d579-494a-99fc-b6c4e28c42ff)

Next is **SSO Configuration**

Type in domain your sso username and passowrd **DO NOT FORGET**

Lastly **DO NOT** join CEIP. 

**NOTE:** This did not work for me at first for one simple reason. While configuring my records in DNS I accidently set my vcenter record as "vcenter-adie" instead of "vcenter". Once I went back and changed that everything worked smoothly. I could of restarted the Stage 1 and enter "vcenter-adie.adie.local" but I wanted to save myself any more trouble that this might cause. 

**Wait** about 15 minutes or so and it should finish up. 

**Updating Vcenter**

Once stage 2 is finished navigate to your vmware appliance manager at `https://vcenter.domain.local:5480`

Go to updates. Find the latest update and then select ‘stage and install it’. This will take awhile. Almost if not longer than actually installing vcenter. Once this is done you can navigate over to your main ui “https://vcenter.domain.local”

In here you can see it updated and the version it is on: 

![image](https://github.com/user-attachments/assets/6994e35f-8bdc-4643-8d40-83c38d7dd5e6)

**Creating Data Center**

Right click vcenter.domain.local and click create data center

Name it whatever you like, in this instance I named it **SYS350**

**Adding host**

Right click on the newly created data center and select add host

Give it a hostname or IP address in this case I did **super17.adie.local** 

Enter root password

Then keep the defaults for the rest **BUT** make sure keep lockdown mode is **disabled**

Verify summary and finish

**Assign Licenses**

This is pretty straight forward 

Click on **manage license** (there should be a warning tab at the top of your screen) 

Then add a license for your vcenter host and your esxi host (these were given to us). 

# Step 4: SSO Intergration

**We want to join vcenter to our domain**

**First** in vcenter go to: 

Administration -> single sign on -> configuration -> Active Directory Domain -> Join AD

Enter your user-adm credentials with the domain you want to join

Reset your vcenter node. Vcenter will then go offline for awhile, just wait and refresh until you can connect again. 

**Next** once you have rebooted. Go back into your vcenter.domain.local 

Then set your domain as default (you may have to add it) 

![image](https://github.com/user-attachments/assets/e4085690-1499-4882-8752-2d6cca82d0cd)

Now back in the **Single Sign On** tab go to **Users and Groups**. Make sure your domain is select, then select **administrators groups** and click **edit** and add **Domain Admin** to the Current Members tab. This will allow your user-adm.domain.local to be able to sign into vcenter. 

![image](https://github.com/user-attachments/assets/ab66b425-d510-485c-9434-b56914886f8e)



