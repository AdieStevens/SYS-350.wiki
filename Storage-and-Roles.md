## Task 1

**Goal:**

Using vCenter, add a new NFS Datastore that is mounted on your superX host. It will be used as a file share (e.g. could be used for ISOs or ova’s…)

First go to our **host SYS-350** and create **new datastore:** 

![image](https://github.com/user-attachments/assets/6724e389-5018-425b-bc5c-b3d8f88d8db6)

Then I entered the following options: 

![image](https://github.com/user-attachments/assets/1cbac272-c1b3-4490-a8b9-cd98d422d86e)

![image](https://github.com/user-attachments/assets/60f7086b-9c44-4be3-9c13-e40d37f9ccac)

![image](https://github.com/user-attachments/assets/b4d4ee75-54b7-41bb-959b-4cbf880a5654)

![image](https://github.com/user-attachments/assets/a8aa1742-9cba-4149-a546-baf0a3a17366)

![image](https://github.com/user-attachments/assets/136a17e0-b0cd-4184-a873-3785cc98e00c)

Then we can go over to our datastores and see our freshly created **NFS datastore:**

![image](https://github.com/user-attachments/assets/7baa358b-57bf-4fee-ae33-85551609fd60)

**Now lets upload a .txt file to this shared NFS:**

**First** created simple .txt file

![image](https://github.com/user-attachments/assets/dffe46f8-0e0d-41bb-848d-3856830bf177)

Then if we go over to our NFS datastore and click on **Files** then hit **Upload Files** we can upload our .txt: 

![image](https://github.com/user-attachments/assets/d2eacae6-9323-4bf3-8274-80954cf9e4b6)

## Task 2 - Part 1

**Step 1: Creating VM Datastore**

I added a second datastore called with the following configurations: 

![image](https://github.com/user-attachments/assets/9cfd5bb9-1ddb-401a-8897-d5b98733fd75)

**Step 2: Adding VM to this new datastore**

First I created a new Rocky8 vm from our Template to launch a new vm called "super17-Rocky-NFS"

I followed all the defaults as before but I selected my newly created datastore for my storage: 

![image](https://github.com/user-attachments/assets/d3ff844a-eaba-4ea5-8a1e-6176aa88e43b)

![image](https://github.com/user-attachments/assets/5086d7f6-b397-4f2b-8361-a560d7928396)

Then if we browse over to that new vm and go to **Datastores** we can see it is located in our **Super17-NFS-Vms**

## Task 2 - Part 2

Created an **RBAC** folder within the folders view in vCenter for three users; Alice, Charlie and Bob. Along with that a **shared-vms** folder

![image](https://github.com/user-attachments/assets/4913219e-79e2-45a1-80d5-5745569e215a)

![image](https://github.com/user-attachments/assets/1d36a9d0-ae24-4579-b895-95b67a93addc)

![image](https://github.com/user-attachments/assets/2994205b-07a0-422e-9994-bb98861abece)

**Then created the users in my active directory: **

![image](https://github.com/user-attachments/assets/acaa8e82-29cc-44b1-b539-bccf87670f0d)

![image](https://github.com/user-attachments/assets/10125d22-a5d9-470d-8410-318ba0f459ec)

**Next I create two AD Groups: **
* sys350-power-user (members are: alice)
* sys350-restricted-user (members are: bob and charlie)

I did this in my AD **Active Directory Users and Computers** console: 

![image](https://github.com/user-attachments/assets/178c3470-4819-4d3c-8fb9-a78bdb14a711)

![image](https://github.com/user-attachments/assets/a16fdf39-2949-4a46-b1fc-132d96acb302)

![image](https://github.com/user-attachments/assets/00defb0e-44b0-43f3-beb8-4d1c26258fca)

For our first test I tried connecting to vcenter as bob and I was rejected: 

![image](https://github.com/user-attachments/assets/e49f9825-8239-41a3-80fb-7dd1576b5011)

Then I adjusted the permissions on alices folder so they looked like this: 

![image](https://github.com/user-attachments/assets/2dc70288-3ef0-4fbf-a95f-af608429604b)

Next I moved one of my rocky vms into the alice folder. Then I signed in to vcenter with Alice to confirm she only had access to that one vm:

![image](https://github.com/user-attachments/assets/f083a2d9-78ea-4634-b134-581acf27aea2)

Then I moved a VM into my shared-vms folder and give it the following permissions: 

![image](https://github.com/user-attachments/assets/789dba8e-f912-4964-a445-a247a087906b)

![image](https://github.com/user-attachments/assets/29a9810c-8218-4d6b-be70-1053c87b7e37)

Now Alice should enjoy power level privileges over VMs in the shared-vms folder.  Bob and Charlie should be limited to a handful of console operations.  For instance Bob should not be able to Grab a snapshot.

We can see if we login as Bob he cannot take a snapshot: 

![image](https://github.com/user-attachments/assets/b54fbb58-2c1f-4c89-8a9a-20e2304a03c8)

Our **next** goal was to figure oout how to clone the vm console user role, rename it then edit this cloned role so that whoever it is assigned to will not be able to perform power operations. Change the permissions for share-vms so that the restricted user groups gets this newly created rule. 
Ok, we've decided that the ‘Virtual Machine’ console user role has far too much power. Figure out how to clone

**First** we want to: 
1. Go to **administrator**
2. Roles 
3. Find **Vm Console user** role
4. Click **Clone**
5. Give this clone a new name; **VM Console No Power User**
6. Go **back** into the **Roles list** and find this new role then click **edit**
7. Go to **Virtual Machines** on the left pane. Then select **Show Selected** so you only see what has been turned on for this role. 
8. Then **unselect** the power options:

![image](https://github.com/user-attachments/assets/0b3282a1-0b88-4191-ab52-c021dd8658c6)

9. Now go back and change the **permissions** on our**shared-vms folder** deleting the old sys350-restricted--user role and adding a new one with the following role: 

![image](https://github.com/user-attachments/assets/8ae996de-88a6-4270-b3ad-a3d2df615284)

10. Now if we long in with **Charlie** we will be able to access this shared vm **BUT** will not be able to power on or off

![image](https://github.com/user-attachments/assets/fac83758-38be-46ec-a305-b3f508133478)

 
## Review: 

First I want to apologize for the semi-blurry pictures. Sometimes my greenshot would take a good one then others it would come out blurry... Anways; 

Overall this was a very quick and straight forward lab. I only ran into two troubles that were quickly solved when problem was found. 

**1. Wrong IP address to the NFS Server:**

This sent me down a rabbit hole because the error came back as "NFS Server Denied the Mount" making me believe it was not on my end... All it took was a classmate looking over and saying that I was using the wrong address.

**2. Selecting Propagate to Children in Permissions**

At first my permissions were not working. I was not finding the VMs I placed in my specified folder. The problem was when defining the permissions on each folder I did not select **"Propagate to Children"**. Once this was selected everything worked like it was suppose to.  



