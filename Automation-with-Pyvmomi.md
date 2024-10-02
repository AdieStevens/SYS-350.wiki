# Lab Overview

Any systems administration activity that is characterized by a good deal of pointing and clicking, selection of options, typing of free text such as IP addresses, names of VMs and arbitrary commands is prone to error. Automation makes systems administration tasks more consistent and easily repeatable. vSphere has a vast array of automation options including ansible, powercli, the REST API, Terraform and many others. We are going to use python3 in conjunction with the pyvmomi library to learn about automation of enterprise virtualization tasks.

You will need to brush off your python skills!


## Part 1: Prerequsites for Lab

**pvymomi installation**

``` 
sudo apt update
sudo apt install python3-pip
pip3 install whell
pip3 install pyvmomi
pip3 install pyvim
``` 

**vscode installation**

```
sudo snap install code -classic
```

## Part 2: Cloning Git and Open Directory via VSC

**Clone git repository**

We have done this **100's** of times so I will just be adding a link to documentation below:

[Git Documentation](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)

**Opening Repo with VSC**

1. Find your cloned repository in your file browser
2. Right-Click and open with "Visual Studio Code" (Might take a little the first time) 

![image](https://github.com/user-attachments/assets/3d854a9e-2cbc-4627-82ad-1cb68b4804ab)

3. In here click one of your files in your repository (**NOTE:** If you are on welcome page then do your first commit with README.md) 
4. Then in the bottom tool bar you can see a tab called "Terminal" - Click that and drag screen up 
5. Now you are in your terminal and can run commands: 

![image](https://github.com/user-attachments/assets/c7067493-9766-4c9d-add6-70cd106e1a95)

## Part 3: Interactive Session with Pyvmomi

In this part we watched a short simple video provided by our professor. It was a short interactive session using pyvmomi to connect to our vcenter server. 

All commands can be find in this interactive session can be found [here](https://github.com/AdieStevens/SYS-350/blob/main/Milestone_4/vConnect_Start.txt). This gave us a little base foundation to work with when creating our own custome script. 

## Part 4: Custom Python Script with Pyvmomi

**For this part of our lab we had to create our own python script that met the following requirements:**

**Requirement 1: ** Read your vmware username and vcenter hostname from a file.

**Requirement 2:**  Provide data from your current pyvmomi session.  This must include DOMAIN/username, vcenter server and your source IP address.
Pull the domain/username and source ip from the connection information and vcenter_server can be the variable you read from your configuration file.

**Requirement 3:** Create a search function that filters all vms in vcenter by name. If no filter is added, return all VMs

**Requirement 4:** For each VM returned, provide the following meta-data

* VM Name
* Power State
* Number of CPUs
* Memory in GB
* IP Address (don't forget to add vmware tools to pf and any other "on" system that does not have an IP address returned.

You can find my final script [here](https://github.com/AdieStevens/SYS-350/blob/main/Milestone_4/adie_menu.py)

You can also view my [video](https://drive.google.com/file/d/1hOnl3H3Q24wJjF8JmZLISrk3RbUcnUtH/view?usp=sharing) that goes over all of me code. 