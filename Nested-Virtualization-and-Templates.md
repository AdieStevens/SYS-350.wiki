# Lab Overview

This is a 2 Part Lab:
* Part 1 is nesting ESXi Hosts as VMs on our existing ESXi physical host (superX)
* Part 2 is creating and using Templates for Ubuntu 22.04 and Rocky 8
* The 2 Parts are not really related!

# Part 1: Nested Virtualization

## Step 1: DNS Entries on ad350

Create DNS and PTR records for the following systems
1. nested1: 10.0.17.20
2. nested2: 10.0.17.30
3. nested3: 10.0.17.40

I did this through **Server Manager -> Tools -> DNS** then just added the A records to my forest and select **Create Assoicated PTR**

To verify: 

