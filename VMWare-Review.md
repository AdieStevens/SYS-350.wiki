## Lab Overview

**Goal:** the goal is to build the following network: 

![image](https://github.com/user-attachments/assets/81acc162-0ca7-4ff0-b962-9cca466bb99c)

**NOTE:** This lab was an overview of what we have learned. Most of this documentation will be refering to previous labs we have done. 


**Network Chart:**

| **Name**         | **Address**   |
|------------------|---------------|
| LAN              | 10.0.17.2      |
| DMZ              | 10.0.18.2      |
| MGMT             | 10.0.19.2      |
| web01-adie       | 10.0.18.11     |
| web02-adie       | 10.0.18.12     |
| backup01-adie    | 10.0.19.11     |
| monitor01-adie   | 10.0.19.12     |


## Adding DMZ and MGMT Networks on Host

I did this part following part 3 of our [Hypervisor Setup](https://github.com/AdieStevens/SYS-350/wiki/Hypervisor-Setup) Lab

Then went over to vcenter hit edit on my fw01-adie settings and added them as network adapters: 

![image](https://github.com/user-attachments/assets/8605a185-2cc2-4e1b-8ad7-12b42fa73495)

Then went back into my pfsense console and typed option 1 to confirm I have **em2** and **em3**

![image](https://github.com/user-attachments/assets/bcc27248-6025-4f2e-ae70-59fbee803526)

When configuring these firewalls I followed this 
[part 4](https://github.com/AdieStevens/SYS-350/wiki/Hypervisor-Setup) of the hypervisor setup

Then here are my newly created interfaces: 

![image](https://github.com/user-attachments/assets/b39dedd1-4cec-4a11-ad60-6fcda99cbcc1)

## Cloning Rocky Template to 2 New servers: 

**We want to do the following with these two new servers: 

1. **

