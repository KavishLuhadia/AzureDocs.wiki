Welcome to the AzureDocs wiki!

Azure Storage 
There are several different account types within Azure. 
Those are 
1. General-purpose v2 accounts 
2. General-purpose v1 accounts 
3. BlockBlobStorage 
4. FileStorage 
5. BlobStorage accounts. 

Depending on the storage account, you can pick the performance tier and there are two to choose from. We have a 
1. Standard tier and these are used for blobs, files, tables, queues, and virtual machine disks. 
2. Premium performance tiers. These are used for unmanaged virtual machine disks only. Microsoft recommends using manage virtual machine disk whenever possible. 

There are three access tiers. 
1. Hot tier which is used for frequent object access and this is the default tier, it's also the most expensive tier.
2. Cool tier which is used for infrequently object access and these objects must be stored for at least 30 days. This is the most cost-effective tier for storage but it's more expensive to access the data. 
3. Archive tier. This tier is only available at the block blob level. It's the most cost-effective storage option for the long-term storage of objects that are stored for at least 180 days. If we use this tier, it can take hours to retrieve data as a first must be rehydrated. 

Starting off with that general-purpose v2 account. This is our basic storage account in Azure. This storage account supports blobs, files, queues, tables, disk, and Data Lake Gen2. Data Lake Gen2 is used for big data analytics. General-purpose v2 storage accounts, support both the standard and premium tiers. And it's only one of two storage accounts that support the hot, cool, and archive tiers. Microsoft recommends using the general-purpose v2 storage account for your data. 

If you've been around Azure for some time, you'll be familiar with the general-purpose v1 storage account. This is legacy storage, we use it for blobs, files, queues, and tables. It also supports the standard and premium tiers. And it's the only storage account that can be accessed via the classic portal as well as our everyday Azure resource manager. 

Now we get into the tongue twister section of storage accounts. Our first tongue twister is BlockBlobStorage, BlockBlobStorage supports block blobs, append blobs, and page blobs. The BlockBlobStorage supports the premium performance tier only. Typical use cases for BlockBlobStorage include high transaction scenarios. 
Our tongue-twisting storage accounts continue with BlobStorage. Just like BlockBlobStorage, BlobStorage supports block, append, and page blobs. T
here are two differences between BlobStorage and BlockBlobStorage. Those are BlobStorage support standard tier performance only and BlobStorage supports all three access tiers, hot, cool, and archive. 

And finally, we have FileStorage. We use file storage for file shares and it's only available at the premium tier level. Microsoft recommends using FileStorage for enterprise or high-performance applications. 

Now that we've talked about the different storage account options, let's focus on the different types of access. And there are three ways in which your storage can be accessed 
1. Azure active directory. When we use the Azure active directory, we can allow access to the data in that storage account by providing our credentials to authenticate. 

2. Shared key authorization. When we use share key authorization, we share the storage account keys that will allow us to build a connection string to connect to that storage account. 

3. Shared access signature. We'll use a shared access signature if we're not using the Azure active directory for access. The signature specifies the access that is allowed including restrictions.


Create and configure storage accounts
Let's start the hands-on portion of this course by creating a storage account, using the portal. 
I've created a resource group, but you can do this when you create your storage account. It's totally up to you. From within the resource group, select Add. And then I'm going to search for the storage account. We'll be presented with a blurb about storage accounts. Go ahead and click Create. Under project details, my subscription and resource group are already populated.
 
We'll provide the name of the storage account. Keep in mind that the storage account name must be lowercase and unique. 
Select a location. 
And then the performance tier. If you select Premium, you'll notice that when we select the account kind, we have four options. If I go back to Standard, the file option is now removed. Remember, you'll only select premium for virtual hard disk and for Azure files. I'm going to select Standard. 
And then the account kind will be a v2 general-purpose storage account. This is what Microsoft recommends. 
The replication will be locally redundant storage or LRS.
And then our access tier, which will be the default of Hot. 

Next, we can configure networking. We can allow access from all networks, that is the default setting. From selected networks or from the private endpoint, which creates a private connection to this resource from another resource. We'll be discussing these options in a little bit more detail in the networking section. For now, I'm going to leave it as a public endpoint. 
Moving on to advanced, and we can configure the Secure transfer required. And by default, that will be enabled. When we have this enabled the data will be transferred using HTTPS. By default, Azure storage is always encrypted. 
We can allow large file shares if we'd like to do so. 
Under Data protection, we can enable soft blob delete. When we enable this, we can retain the deleted blob for up to 365 days. 
We can also enable versioning if we're using a supported storage account, as well as Data Lake Storage Gen2. 
If we want to apply a tag to the storage account, we can do that now. 
And then finally review and create. From here we can download a template for automation, and we can create the storage account. Once the storage account has been created, we can adjust some of those configuration options under Configuration, under Settings. It's also from here that we can create containers, file shares, tables, and queues. 

Create a storage account using PowerShell. 
I like to use variables in my PowerShell scripts. It just saves me from typing things over and over again. The variables that I have for this script include our location, our resource group name, our Azure storage account name. You'll notice again that this is lowercase and I'm hoping it's unique, and our skuName. We can now go ahead and create our resource group using New-AzResourceGroup, providing the name and location for that resource group. Perfect. Once a resource group has been created, we can go ahead and create the storage account, using new New-AzStorageAccount, providing our resource group name, the name of the storage account, the location, the skuName, and the type or kind of storage. In this case, it'll be v2. As before, it will take a moment for the storage account to be created. And there we have it. Our storage account has been created. You'll notice that our access tier is hot. And that is because by default, the hot tier will be assigned. You now know how to create a storage account using the portal and PowerShell.


Configure network access to storage accounts
Now that we have our storage account created let's take a look at how we can restrict access to that storage account using networking and firewalls. You will notice that in our resource group I have created two virtual networks in preparation for this demo. One of the requirements for restricting access using networking is to enable service endpoints on the subnets. I'm going to show you how to do that in the virtual network, or you don't have to do it there, you can do it when you configure access via the storage account. I'll pop into one of my virtual networks and then service endpoints. You'll notice I do not have any service endpoints associated with this virtual network. I'm going to go ahead and add one. Select the service, in this case it will be storage. I don't have any policies. And now I can select one of my subnets. I'll select default. And then click add. This could take several minutes before it's available to you, keep that in mind. And that's all there is to it. That virtual network now has a service endpoint for storage. Let's pop in to the storage account. And select firewalls and virtual networks. And then selected networks. We can add an existing virtual network that will have access to the storage account, or we can create a new one. I'm going to use an existing virtual network. And the first thing you'll need to do is select your subscription. And you'll notice here that I have two subscriptions that I can choose from. Which means that I can select networks from another subscription as long as those networks belong to the same Azure active directory tenant. If you want to add a virtual network from a different tenant you'll need to do so using PowerShell, the command line interface, or Rest APIs. Then select your virtual network. And then our subnets. And as you recall when I popped into the virtual network to enable the service endpoint I selected the default subnet. I could easily select this subnet now. If I did not pop into that virtual network to enable the service endpoint I can do that from here. At this point I will select enable. That service endpoint is now enabled but we're not done. Be sure to click add. And you can see the AZ104vnet is now associated to this storage account. If you were finished at this point you would go ahead and click save. We can also restrict access to our storage account using the firewall settings. You can add your client IP address. Or you can select an address range. Please not that only public IPs are supported here. If I pop in a private IP address we'll receive a warning. And you'll see that warning right now. I'm going to delete that. If you are using a range it must be input using CIDR notation. Microsoft does recommend that if you're allowing requests from the same Azure region as the storage account, that you use virtual networks, not firewalls. And finally, you can include exceptions. These exceptions include allowing trusted Microsoft services to access the storage account. A Microsoft trusted service is a backup Azure monitor, site recovery, etc. You can also allow read access to storage locking or storage metrics. Once you have all of your settings configured, be sure to click save. That was pretty easy wasn't it? Just be careful you don't unintentionally block access to your users, or services that need access to that storage account.