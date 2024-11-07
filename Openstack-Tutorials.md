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

```microstack.openstack role list```


