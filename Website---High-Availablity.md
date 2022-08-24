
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

3. When set up properly applications will continue to be accessible even after one zone fails