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

1. Domains provides acces to domains.

2. Projects provides access to project accounts.

3. Users provides access to user accounts.

4. Groups provides access to user groups.

5. Roles provides access to user roles.

6. Application Credentials provides access to application credentials.

**Example:** To list all roles, navigate to **Identity -> Domains:** 

**I HAVE NOT** set up a domain yet nor enabled domains yet so this is not a section. 

## Templates: