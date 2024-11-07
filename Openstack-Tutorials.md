## OpenStack Overview 

![image](https://github.com/user-attachments/assets/2d73b3d4-986c-4777-b9bd-4c615ed408b0)

**NOTE:** With our install - and reference to the “openstack” command, should be replaced with “microstack.openstack”.  E.g. “sudo microstack.openstack catalog list”

## Services

To list all registered OpenStack services, execute the following command: 

```
microstack.openstack catalog list
```

To list all users created by Keystone, execute the following command:

```
microstack.openstack user list
```

To list all images uploaded to Glance, execute the following command:

```
microstack.openstack image list
```

![image](https://github.com/user-attachments/assets/b9941c7e-c038-48db-8b98-d0c913710a32)

To list all virtual networks created by Neutron, execute the following command:

```
microstack.openstack network list
```

![image](https://github.com/user-attachments/assets/602ff452-e5cb-4e09-93c4-faf504157cd5)


To list all hypervisors managed by Nova, execute the following command:

```
microstack.openstack hypervisor list
```

![image](https://github.com/user-attachments/assets/2726c9f8-80e3-4f3a-ab7f-47219b041f14)

## Dashboard

**To change current logged in user password: **

Top right click on user -> Settings -> Left hand side click change password

**To Add a new Admin User:**

Go over to **Identity** and Click **Users**

![image](https://github.com/user-attachments/assets/929bf1f4-80d4-42a2-9422-3f5fcc9ee84f)

Now in the top right select **Create User**

![image](https://github.com/user-attachments/assets/b56f9438-d543-4000-9804-f20daa7d96dd)

For new accounts you will have to fill in the following: 

1. Username
2. Password
3. Select Primary Project
4. Give it the "Admin" role

Then in the users column you will see your new adm account: 

![image](https://github.com/user-attachments/assets/ecf16fa9-91d1-43dc-ac45-8a574874e454)

**Project Menu:**

In the top left corner there is a “Project” menu that shares the name of the current project. By clicking it you can switch to other projects. 

The project menu on the left is grouped into three sections

1. **API Access** provides information about API endpoints of OpenStack services.

2. **Compute** provides access to project compute resources, such as instances.

3. **Network** provides access to project network resources, such as virtual networks.

**Example:** To list all images available for the admin project, navigate to **Project -> Compute -> Image:** 

![image](https://github.com/user-attachments/assets/c06608b5-2d58-41b3-b91c-7e94250df9cd)

**Navigate Through the Admin Menu:**

The Admin menu on the left is grouped into five sections:

1. **Overview** displays usage metrics across all projects.

2. **Compute** provides access to global compute resources, such as hypervisors.

3. **Network** provides access to global network resources, such as RBAC policies.

4. **System** provides access to various system information.

5. **Optimization** currently not used

**Example:** to list all hypervisors, navigate to **Admin -> Compute -> Hypervisors:** 

![image](https://github.com/user-attachments/assets/7daabbbb-6c2a-4dc4-8a6a-dffc00b233b4)

**Naviagte Through the Identity Menu:**

The Identity menu on the left is grouped into six sections:

1. **Domains** provides access to domains.

2. **Projects** provides access to project accounts.

3. **Users** provides access to user accounts.

4. **Groups** provides access to user groups.

5. **Roles** provides access to user roles.

6. **Application** Credentials provides access to application credentials.

**Example:** To list all roles, navigate to **Identity -> Domains:** 

**I HAVE NOT** set up a domain yet nor enabled domains yet so this is not a section. 

## Templates:

**Manage Images:**

To upload an image we executed the following command: 

```
microstack.openstack image create --disk-format qcow2 --min-disk 8 --min-ram 512 --file ~/Downloads/focal-server-cloudimg-amd64-disk-kvm.img --private ubuntu-focal
```

![image](https://github.com/user-attachments/assets/6788704c-cf41-4692-bc34-74d8ba3ef968)

To the list all images we ran the following command: 

```
Microstack.openstack image list
```
As you can see our new image is there:

![image](https://github.com/user-attachments/assets/ff6190d2-f2d7-4665-8438-5846c58adf49)

**Manage Images Through OpenStack Dashboard:**

Navigate to Admin → Compute → Images and click the Create Image button on the right:

To upload the image to Glance, fill in the form as follows:

1. Image Name - Type ubuntu-focal

2. File - Click Browse and find the focal-server-cloudimg-amd64-disk-kvm.img file in your Downloads directory

3. Format - Select QCOW2 - QEMU Emulator

4. Minimum Disk (GB) - Type 8

5. Minimum RAM (MB) - Type 512

6. Visibility - Choose Privat

**NOTE:** Obvisouly these images will change in size, visibility, etc... depending on what you are creating it for. This is just a basic example. 

Then click **Create Image** button:

![image](https://github.com/user-attachments/assets/a4db764e-0197-4237-a70e-61c07a54980c)

**Manage Flavors:**

To create a flavor, execute the following command: 

```
microstack.openstack flavor create --ram 1024 --disk 10 --vcpus 1 myflavor
```

![image](https://github.com/user-attachments/assets/abb3d67d-e647-4eb6-b37d-a186f829e147)

To list all flavors: 

```
Openstack flavor list
```

![image](https://github.com/user-attachments/assets/1361c3cb-e484-4746-8966-c7467d02f2d9)

**Manage Flavors in OpenStack Dashboard:**

Navigate to **Admin → Compute → Flavors** and click the **Create Flavor** button on the right:

To create the flavor, fill in the form as follows:

1. Name - Type myflavor1

2. VCPUS - Type 1

3. RAM (MB) - Type 1024

4. Root Disk (GB) - Type 10

Then click the Create Flavor button:

![image](https://github.com/user-attachments/assets/84ffe88f-c986-4839-9ff0-d6dec3812101)

## Identities: 

**Manage Domains:**

To Create domain: 

```
microstack.openstack domain create adiedomain
```

![image](https://github.com/user-attachments/assets/bd96715a-b917-41e0-91f0-871fb880477b)

To list domains: 

```
microstack.openstack domain list
```

![image](https://github.com/user-attachments/assets/24cf29b2-d7f7-4bdf-9855-3f25b3a08057)

**How to** create a new admin user that will be able to manage its identities through the OpenStack dashboard: 

```
microstack.openstack user create --domain adiedomain --password password admin

microstack.openstack role add --domain mydomain --user-domain adiedomain --user admin admin
```

![image](https://github.com/user-attachments/assets/820f75d4-e215-4f65-a00e-8cd78a719c58)

Before continuing we first we needed to enable domains in our openstack to do that we went here: 

```
Sudo nano /var/snap/microstack/common/etc/horizon/local_settings.d/_05_snap_tweaks.py
```

Then added the following line: 

```
# Enable Multi Domain
OPENSTACK_KEYSTONE_MULTIDOMAIN_SUPPORT = True
```

![image](https://github.com/user-attachments/assets/6705639a-e8a6-4ae3-ba04-e4bb4b52eba5)

Then: 

```
sudo snap restart microstack.horizon-uwsgi 
```

After restart, if you log out of your current session in OpenStack and log back in there will be a domain option to specify during login: 

**Domain:** adiedomain

**Username:** Admin

**Password:** <password>

**Manage Roles:**

To create a role 

```
Microstack.openstack role create _member_
```

![image](https://github.com/user-attachments/assets/ae160eb8-37cb-445a-bde9-cf248802197b)


To list roles

```
microstack.openstack role list
```

**Manage Projects:**

To create project in my adiedomain domain

```
microstack.openstack project create --domain adiedomain myproject
```

![image](https://github.com/user-attachments/assets/8dc66f32-0f25-401d-a5df-2d4002f2b8b2)

To list projects:

```
microstack.openstack project list –domain adiedomain
```

**Manage Projects in OpenStack Dashboard:**

Navigate to **Identity → Projects** and click the Create Project button on the right:

To create the project, fill in the form as follows:

* Name - myproject1

Then click Create Project button

![image](https://github.com/user-attachments/assets/51498b1d-ffda-47e5-87ca-321a56bcd139)

**Manage Users and Groups:**

To create user in domain: 

```
microstack.openstack user create --domain adiedomain --password mypassword myuser
```

List all users in a domain: 

```
microstack.openstack user list --domain adiedomain
```

Create a group

```
microstack.openstack group create --domain adiedomain mygroup
```

List group

```
microstack.openstack group list
```

![image](https://github.com/user-attachments/assets/c4a4365a-7eaf-4630-bf9f-6da9f2483500)

**Manage Users and Groups In OpenStack Dashboard:**

Navigate to **Identity → Users** and click the Create User button on the right 

Then fill out 

1. Username 
2. Password
3. Confirm Password

Then click **Create User **Button

Navigate to **Identity → Groups** and click the Create Group button on the right:

Then fill our Group Name and click Create Group

**Manage Membership and Assignments:**

To add the myuser to the mygroup group, execute the following command: 

```
microstack.openstack group add user --group-domain adiedomain --user-domain adiedomain mygroup myuser
```

To assign the member role to the mygroup group on the myproject project, execute the following command:

```
microstack.openstack role add --project myproject --project-domain adiedomain --group mygroup --group-domain adiedomain member
```

![image](https://github.com/user-attachments/assets/ca186462-17b7-4a38-8c6a-e6a320bedc65)

**Manage Membership and Assignments in OpenStack Dashboard**

1. Navigate to **Identity → Groups**. Then, under the **Actions** column beside mygroup, click the **Manage Members** button
2. Click the **Add Users** button on the right
3. Select **myuser** from the list by checking the checkbox on the left and click the **Add Users** button. 

Navigate to **Identity → Projects**. Then, under the Actions column beside **myproject**, click the **Manage Members** button:

Select the Project Groups tab, click the + button beside mygroup and press the *Save button:

**Finish Setting up Admin User:**

To assign roles

```
microstack.openstack role add --project myproject --project-domain adiedomain --user admin --user-domain adiedomain member

microstack.openstack role add --project myproject --project-domain adiedomain --user admin --user-domain adiedomain admin
```

![image](https://github.com/user-attachments/assets/d7181ddf-62f7-466f-afa5-b45b85af176a)

Log out and log in again to the OpenStack dashboard. You are now able to see the Project tab in the menu on the left:

![image](https://github.com/user-attachments/assets/5669fe05-cd1b-41d1-be74-392ec09dc4c9)

Now we want to download the RC file so we can log into certain accounts on our client end. To download the RC file, navigate to the admin drop-down menu on the top right, click it, and select OpenStack RC File to download the RC file:

Then change the name of the file ( **NOTE:** Make it specific because you we be downloading more RC files in the future) 

```
mv ~/Downloads/myproject-openrc.sh ~/Downloads/admin-openrc.sh
```

To set up the OpenStack client, open a new terminal window, execute the following command and type your admin password when prompted.

```
source ~/Path/To/admin-openrc.sh
```

You can now use the OpenStack client to interact with the OpenStack cloud as the admin user from the mydomain domain... **hopefully**

## Multi-Tenancy

**Manage Global Resources:**


Examples of global resources include:

1. Public instance templates, including images and flavors

2. External networks

3. Roles

For example, to list all images, execute the following command:

```
microstack.openstack image list
```

Alternatively, navigate to Project → Compute → Images from the OpenStack dashboard:

Note that the myuser user cannot see the ubuntu-focal image, which we marked as private in the tutorial

**Manage Tenant Resources:**

The myuser user can now start creating tenant resources inside of the myproject project.

Create an SSH key pair called mykeypair: 

```
microstack.openstack keypair create --private-key ./mykeypair.pem --type ssh mykeypair
```

List all key pairs:

```
microstack.openstack keypair list
```

**NOTE:** This did not work for me. I had to do it through the OpenStack Dashboard for it to work right.

Navigate to **Project → Compute → Key Pairs** and click the **Create Key Pair** button on the right:

To create the keypair, fill in the form as follows:

1. Key Pair Name - Type mykeypair

2. Key Type - Select SSH Key

Then click the **Create Key Pair** button:

![image](https://github.com/user-attachments/assets/51c969fd-35ca-484c-8b85-2ccad11ad5f4)

## Network

**Network Overview:**

OpenStack Neutron service enables the management of various resource types. The following ones are usually required to be able to launch instances:

**Networks** are overlay networks created on top of the physical network based on the underlying SDN platform.

**Subnets** provide IP addressing services inside of virtual networks, including the gateway, static routes, DHCP and DNS.

**Routers** connect subnets, enabling inter-tenant communication and access to networks external to OpenStack, including Internet.

**Floating IPs** enable access to instances from networks external to OpenStack through the NAT mechanism.

**Security Groups** are an implementation of network access control lists (ACLs), which can be used to limit access from/to instances.

To display network topology, navigate to Project → Network → Network Topology:

![image](https://github.com/user-attachments/assets/2340b08b-02f5-459f-ab9b-8af94ade03fb)

**To create a network:** 

```
microstack.openstack network create mynetwork
```

List network: 

```
microstack.openstack network list
```

Create a subnet for your new network:

```
microstack.openstack subnet create --network mynetwork --subnet-range 10.0.17.0/24 --allocation-pool start=10.0.17.101,end=10.0.17.200 --dns-nameserver 8.8.8.8 mysubnet
```

List subnet 

```
microstack.openstack subnet list
```

**To Create a Network in Dashboard:**

Navigate to **Project → Network → Networks** and click the **Create Network** button on the right. 

Then I filled in the following information: 

![image](https://github.com/user-attachments/assets/76fa97c1-38b7-4207-8e21-46c32a246537)

![image](https://github.com/user-attachments/assets/103bbf77-7110-44bc-96c8-fc4c16ba8bf4)

![image](https://github.com/user-attachments/assets/9b5d7736-f890-4768-b8d6-9528001efc52)

![image](https://github.com/user-attachments/assets/cb927cfd-6cdc-4ec3-9c53-4895e7329f2b)

**Manage Routers:**

Create Router: 

```
Microstack.openstack router create myrouter
```

To list routers: 

```
microstack.openstack router list
```

To set external-network network as a gateway for the route: 

```
microstack.openstack router set --external-gateway external-network myrouter
```

Attach the route to mysubnet subnet: 

```
microstack.openstack router add subnet myrouter mysubnet
```

**Manage Routers in Dashboard:**

Navigate to Project → Network → Routers and click the Create Router button on the right:

![image](https://github.com/user-attachments/assets/afefe3ab-8520-449a-8d75-2c4e8c960481)

![image](https://github.com/user-attachments/assets/b8e0fd31-a2c1-4f18-8998-1bbf1c29c736)

Click on its name, navigate to the **Interfaces** tab and click the **Add Interface** button on the right:

![image](https://github.com/user-attachments/assets/79aec7cd-e423-4152-b6df-61df52c8dd43)

Select the newly created network then click submit. You will now be able to see the interface in the Neutrons database: 

![image](https://github.com/user-attachments/assets/3cc2c3e5-908c-4c88-aa8b-86dfe70fff51)


## Review 

So this went perfect up until I started sourcing my personal domain accounts. For some reason I kept getting the 401 authentication required error. I tried multiple things in class to get around this: 

1. Resourcing my account
2. Checking permissions in my dashboard
3. Checking the RC files to make sure they were pulling the right information (project, password, account, etc..) 
4. Restarting the tutorial entirely with a different domain but creating it under a source defualt admin account. 

Nothing seemed to work. So this is still a work in progress with this specific situation. However, I was still able to do everything through the openstack dashboard so it was not a HUGE problem but I would eventually need to do it through the client end.