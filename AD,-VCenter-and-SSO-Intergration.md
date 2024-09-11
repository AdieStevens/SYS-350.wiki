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
