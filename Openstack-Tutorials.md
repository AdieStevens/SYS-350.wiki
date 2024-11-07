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

