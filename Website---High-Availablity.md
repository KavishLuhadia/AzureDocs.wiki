
**High availability** (HA) allows the capabilities of the Azure resources to be accessible during multiple different scenarios:

1. Scheduled/Unscheduled Maintenance

2. Natural Disaster

To implement High Availability, we can use different tools including:

**Availability Zones**: Instead of having the virtual machines on different physical machines within the same datacenter, the virtual machine will be logically organized across different physical devices, across multiple different data centers.

**VM Scale Sets**

**Availability Sets**: By default, you'll have two fault domains and five update domains.
Fault domain: allows Azure to automatically failover the virtual machines, different physical hosts
Update domain: instances in which there is either scheduled or unscheduled maintenance

**Load Balancer**: have resources in different regions to mitigate potential natural disasters in an entire region.

# Load Balancing
There are different load balancers, including:

**Application Gateway**: it is a little bit more advanced than the standard Azure Load Balancer. With the application gateway, it makes routing based on other or additional attributes outside of just the HTTP request. Through the application gateway, you can route based off on a specific URL as opposed to just the virtual machine

**Front Door**: it will handle the encryption as well as the decryption request

**Azure Load Balancer**: to evenly distribute the traffic amongst multiple different virtual machines

**Traffic Manager**: it is like a DNS based load balancer that allows you to distribute traffic for your application across the global Azure region

Load balancers have a lot of value and a lot of different uses. Make sure that you choose the one that's most applicable to your specific scenario. And of course, you can use a combination of the different load balancers.

# Scalability
**VM scale sets** is a service that combines a group of VMs to be run as a single unit

1. It provides high availability by creating and managing identical virtual machines.
2. Use load balancing and auto-scale to keep up with the application data within the VM.
3. Accessible after increasing amount of resource usage.

**Advantage of VM scale sets includes:**

1. Maintains high availability and application resiliency.

2. Applications can automatically scale as the resource usage changes.

# Summary
The **availability set** is a strategic grouping of your virtual machine resources to ensure that there's no single point of failure within the data center.

1. May not be protected if the entire data center goes down.
2. Contains the update domains and the fault domains (both of their amounts are configurable)
3. You need at least 2 virtual machines in the availability set
4. 99.95% SLA

**The availability zone**

1. Provides unique physical locations within an Azure region.

2. Spread out across multiple different zones with the purpose of enabling high availability.

3. When set up properly applications will continue to be accessible even after one zone fails.

# Exercise - Creating Load Balancer

**High level steps**

Set up a new Virtual Network

Set up a Load Balancer and its public IP.

Create a backend pool comprising of two VMs.

Ensure that the Newtork security group of the VMs allow the inbound traffic on port 80.

For the Load Balancer, set up the Load balancing rule and the Health probe.

Individually log into both the VMs, and configure the IIS web server.

**Step 1.** 
Create VMs
You should create 2 or more VMs having the web server running on the default port 80. The VMs will become part of the Load balancer backend pool later. It is your choice to choose the Operating System - Windows or Ubuntu.

In Windows VM, the web server is IIS. Whereas, in Ubuntu VM, the popular web server is Apache. Let's look at the steps for creating each VM type - Ubuntu and Windows.

1.1. Creating an Ubuntu VM with Apache pre installed
Create a Virtual Machine with the following settings.

<img width="947" alt="Screenshot 2022-08-24 at 18 31 48" src="https://user-images.githubusercontent.com/17949884/186597591-15068160-cddb-4613-a15c-29191c68b243.png">

<img width="1349" alt="lb5" src="https://user-images.githubusercontent.com/17949884/186606178-2300cfd4-b761-4f43-80e8-9dc8a8a6ce5c.png">

<img width="1349" alt="lb6" src="https://user-images.githubusercontent.com/17949884/186606210-f4b1d82d-38fa-4dcb-81b3-af64824edfba.png">


<img width="736" alt="Screenshot 2022-08-24 at 18 32 55" src="https://user-images.githubusercontent.com/17949884/186485669-d0ba6e46-653f-4c62-b9d8-da80ed59fc45.png">

In addition, add the following Custom data and cloud init custom data (commands) in the Advanced section, as shown in the snapshot below:

#!/bin/sh
sudo apt update
sudo apt install apache2 -y
sudo ufw allow 'Apache'
sudo systemctl start apache2
<img width="736" alt="Screenshot 2022-08-24 at 18 34 15" src="https://user-images.githubusercontent.com/17949884/186485788-37ab6612-d5b5-4d28-a4c1-f4de9405ef86.png">
<img width="736" alt="Screenshot 2022-08-24 at 18 35 26" src="https://user-images.githubusercontent.com/17949884/186486005-b25760a9-f729-4a69-a899-ae2b2d45aeb4.png">

<img width="864" alt="Screenshot 2022-08-24 at 18 36 21" src="https://user-images.githubusercontent.com/17949884/186486154-15d3c010-a171-40c0-ab5c-04e20a1cc5f9.png">

On successful deployment, the next step is to RDP into the Windows VM and configure the IIS web server. If you have created two Windows VMs, then add IIS on both VMs web01lb and web02lb and create an index.html. This was covered in the previous exercise Exercise: Create a VM with IIS.

For web01lb, edit the text to say,
This page is being served by web01lb

For web02lb, edit the text to say,
This page is being served by web02lb

Step 2. Create a Load Balancer
Once you have individual VMs ready with web servers, now it's time to set up a Load Balancer. Use the following configuration to set up the Load Balancer in the existing virtual network in which VMs are running.

Instance details
<img width="864" alt="Screenshot 2022-08-24 at 18 37 51" src="https://user-images.githubusercontent.com/17949884/186486387-8edea043-16e2-4f36-89aa-bcaaa0149006.png">

<img width="1349" alt="lb9" src="https://user-images.githubusercontent.com/17949884/186606376-324779a6-30a3-4770-9e77-5a312a4a7dcd.png">

<img width="965" alt="lb14" src="https://user-images.githubusercontent.com/17949884/186606741-cfc7a609-b095-4981-ba2a-ba4341595060.png">

<img width="1349" alt="lb10" src="https://user-images.githubusercontent.com/17949884/186606855-e102a2de-34be-4b1d-a2db-92c22ac0fd57.png">

<img width="965" alt="Screenshot 2022-08-25 at 08 50 02" src="https://user-images.githubusercontent.com/17949884/186607002-66dc0925-57fb-4149-9988-f7b44d772590.png">

<img width="1325" alt="lb11" src="https://user-images.githubusercontent.com/17949884/186607219-2d2b91cb-5c16-4fea-80c5-90f3414221e7.png">


<img width="965" alt="Screenshot 2022-08-25 at 08 56 16" src="https://user-images.githubusercontent.com/17949884/186608525-a6bb5112-84e9-4658-9882-867cf0233087.png">

<img width="1325" alt="lb12" src="https://user-images.githubusercontent.com/17949884/186607297-70f81fd4-cea9-4543-b72c-d6642e4b8050.png">

<img width="729" alt="lb13" src="https://user-images.githubusercontent.com/17949884/186607443-7180f555-0208-4545-be59-9022948ec443.png">





