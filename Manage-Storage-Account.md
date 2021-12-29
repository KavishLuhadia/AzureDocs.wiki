# Welcome to the AzureDocs wiki!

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
2. Premium performance tiers. These are used for Page Blob, Block Blobs and File shares. Microsoft recommends using manage virtual machine disk whenever possible. 

There are three access tiers. 
1. Hot tier which is used for frequent object access and this is the default tier, it's also the most expensive tier.
2. Cool tier which is used for infrequently object access and these objects must be stored for at least 30 days. This is the most cost-effective tier for storage but it's more expensive to access the data. 
3. Archive tier. This tier is only available at the block blob level. It's the most cost-effective storage option for the long-term storage of objects that are stored for at least 180 days. If we use this tier, it can take hours to retrieve data as a first must be rehydrated. 

Starting off with that general-purpose v2 account. This is our basic storage account in Azure. This storage account supports blobs, files, queues, tables, disk, and Data Lake Gen2. Data Lake Gen2 is used for big data analytics. General-purpose v2 storage accounts, support both the standard and premium tiers. And it's only one of two storage accounts that support the hot, cool, and archive tiers. Microsoft recommends using the general-purpose v2 storage account for your data. 

If you've been around Azure for some time, you'll be familiar with the general-purpose v1 storage account. This is legacy storage, we use it for blobs, files, queues, and tables. It also supports the standard and premium tiers. And it's the only storage account that can be accessed via the classic portal as well as our everyday Azure resource manager. 

Now we get into the tongue twister section of storage accounts. Our first tongue twister is BlockBlobStorage, BlockBlobStorage supports block blobs, append blobs, and page blobs. The BlockBlobStorage supports the premium performance tier only. Typical use cases for BlockBlobStorage include high transaction scenarios. 
Our tongue-twisting storage accounts continue with BlobStorage. Just like BlockBlobStorage, BlobStorage supports block, append, and page blobs. There are two differences between BlobStorage and BlockBlobStorage. Those are BlobStorage support standard tier performance only and BlobStorage supports all three access tiers, hot, cool, and archive. 

And finally, we have FileStorage. We use file storage for file shares and it's only available at the premium tier level. Microsoft recommends using FileStorage for enterprise or high-performance applications. 

Now that we've talked about the different storage account options, let's focus on the different types of access. And there are three ways in which your storage can be accessed 
1. Azure active directory. When we use the Azure active directory, we can allow access to the data in that storage account by providing our credentials to authenticate. 

2. Shared key authorization. When we use share key authorization, we share the storage account keys that will allow us to build a connection string to connect to that storage account. 

3. Shared access signature. We'll use a shared access signature if we're not using the Azure active directory for access. The signature specifies the access that is allowed including restrictions.

 # Create and configure storage accounts
Let's start the hands-on portion of this course by creating a storage account, using the portal. 

Click on storage account icon, if this icon is not visible to you here please write storage account on search box.
We'll be presented with a blurb about storage accounts. Go ahead and click Create. Under project details, my subscription is already populated. Create a resource group.
 
We'll provide the name of the storage account. Keep in mind that the storage account name must be lowercase and unique. 
Select a location. 
And then the performance tier. If you select Premium, you'll notice that when we select the account kind, we have three options (Page/blob and file shares).Premium is used for low latency/high performance applications  I will go with Standard here.

The replication will be locally redundant storage or LRS. We will talk about other replication types in upcoming lessons. 

Under the advanced section we can configure few options. First enable/disable secure REST API access to storage account. The secure transfer option enhances the security of your storage account by only allowing REST API operations on the storage account using HTTPs. Any requests using HTTP will be rejected when this setting is enabled.

Enable infrastructure encryption
By default, Azure encrypts storage account data at rest. Infrastructure encryption adds a second layer of encryption to your storage account’s data.

Enable blob public access
When disabled, no anonymous access to blobs within the storage account is permitted.

Enable storage account key access
When storage account key access is disabled, any requests to the account that are authorized with Shared Key, including shared access signatures (SAS), will be denied.


And then our access tier, which will be the default of Hot. 

Enable large file shares
Provides file share support up to a maximum of 100 TiB. Large file share storage accounts do not have the ability to convert to geo-redundant storage offerings and upgrade is permanent.


Next, we can configure networking. We can allow access from all networks, that is the default setting. From selected networks or from the private endpoint, which creates a private connection to this resource from another resource. We'll be discussing these options in a little bit more detail in the networking section. For now, I'm going to leave it as a public endpoint. 

Moving on to advanced, and we can configure the Secure transfer required. And by default, that will be enabled. When we have this enabled the data will be transferred using HTTPS. By default, Azure storage is always encrypted. 

We can allow large file shares if we'd like to do so. 

Under Data protection, we can enable soft blob delete. When we enable this, we can retain the deleted blob for up to 365 days. 

We can also enable versioning if we're using a supported storage account, as well as Data Lake Storage Gen2. 

If we want to apply a tag to the storage account, we can do that now. 

And then finally review and create. From here we can download a template for automation, and we can create the storage account. Once the storage account has been created, we can adjust some of those configuration options under Configuration, under Settings. It's also from here that we can create containers, file shares, tables, and queues. 

# Create a storage account using PowerShell. 
I like to use variables in my PowerShell scripts. It just saves me from typing things over and over again. The variables that I have for this script include our location, our resource group name, our Azure storage account name. You'll notice again that this is lowercase and I'm hoping it's unique, and our skuName. We can now go ahead and create our resource group using New-AzResourceGroup, providing the name and location for that resource group. Perfect. Once a resource group has been created, we can go ahead and create the storage account, using new New-AzStorageAccount, providing our resource group name, the name of the storage account, the location, the skuName, and the type or kind of storage. In this case, it'll be v2. As before, it will take a moment for the storage account to be created. And there we have it. Our storage account has been created. You'll notice that our access tier is hot. And that is because by default, the hot tier will be assigned. You now know how to create a storage account using the portal and PowerShell.


# Configure network access to storage accounts

Now that we have our storage account created let's take a look at how we can restrict access to that storage account using networking and firewalls. We can create virtual networks from Azure Portal. 

One of the requirements for restricting access using networking is to enable service endpoints on the subnets. I'm going to show you how to do that in the virtual network, or you don't have to do it there, you can do it when you configure access via the storage account. I'll pop in to one of my virtual networks and then service endpoints. You'll notice I do not have any service endpoints associated with this virtual network. I'm going to go ahead and add one. Select the service, in this case, it will be storage. I don't have any policies. And now I can select one of my subnets. I'll select default. And then click add. This could take several minutes before it's available to you, keep that in mind. And that's all there is to it. That virtual network now has a service endpoint for storage. 

Let's pop into the storage account. And select firewalls and virtual networks. And then selected networks. We can add an existing virtual network that will have access to the storage account, or we can create a new one. I'm going to use an existing virtual network. And the first thing you'll need to do is select your subscription. You can select networks from another subscription also as long as those networks belong to the same Azure active directory tenant. If you want to add a virtual network from a different tenant you'll need to do so using PowerShell, the command line interface, or Rest APIs.
 
Then select your virtual network. And then our subnets. And as you recall when I popped into the virtual network to enable the service endpoint I selected the default subnet. I could easily select this subnet now. If I did not pop into that virtual network to enable the service endpoint I can do that from here. At this point, I will select enable. That service endpoint is now enabled but we're not done. Be sure to click add. And you can see that AZ104vnet is now associated with this storage account. If you were finished at this point you would go ahead and click save. 

We can also restrict access to our storage account using the firewall settings. You can add your client IP address. Or you can select an address range. Please note that only public IPs are supported here. If I pop in a private IP address we'll receive a warning. If you are using a range it must be input using CIDR notation. 

Microsoft does recommend that if you're allowing requests from the same Azure region as the storage account, that you use virtual networks, not firewalls. 

And finally, you can include exceptions. These exceptions include allowing trusted Microsoft services to access the storage account. A Microsoft trusted service is a backup Azure monitor, site recovery, etc.
Just be careful you don't unintentionally block access to your users, or services that need access to that storage account.

# Generate shared access signature

A Shared Access Signature is URI that allows us to control client access to our storage account. When we use a Shared Access Signature, or SAS, it means that we do not have to share the account keys and this is a Microsoft best practice. Whenever possible, use a SAS over the account keys. A SAS will allow us to 
1. Set time limits, 
2. Specify the allowed permissions that the client has access to in the storage account
3. Restrict the protocol in which you can connect to the storage account 
4. Restrict access from IP address ranges or a specific IP address. 

There are three types of Shared Access Signatures. 
1. Service SAS which allows access to only one storage service. For example, a Service SAS would allow access to the file service or the Blob service or the queue, or the table. If you need access to all the services or a combination of them, then you'll use an 
2. Account SAS which allows us to access all the services or a combination of services, For example, file and/or a Blob and/or a queue and/or a table. 
3. User SAS allows access to the Blob service only and access is granted via Azure Active Directory credentials. 

Let's pop into the portal and create a Shared Access Signature. The first place you need to start is in the storage account and you'll find Shared Access Signatures under settings. Now we can start building our Shared Access Signature. 
The first thing you'll want to do is select which services are allowed. I'm only going to allow Blob and file services to be accessed. Then select the allowed resource types. I'll select service, container, and object. Ensure that the allowed permissions are checked. In this case, I am going to unselect delete, therefore, the client does not have delete permission. You can enable Blob versioning permissions. This is followed by setting the start and expiry date and time. I'm just going to change the day here. Select your time zone, if required and the allowed IP addresses. Again, this can be a single IP or a range. Finally, select your allowed protocols. Can the client access that storage account over HTTPS only, or both HTTPS and HTTP? Once you're happy with all of your settings, go ahead, generate the SAS and connection string. The connection string has all the endpoints for all the services even though we unchecked two of them. We can see the Blob endpoint followed by our queue endpoint, the file endpoint, and then the table endpoint. Below that is the SAS token. The SAS token contains all of the access in permission details. You can append the SAS token to the storage service, or I like to just copy it from the URLs below, and you'll notice that the Blob service SAS URL and the file service SAS URL were created for us. 

Let's take a look at these in a little bit more detail. The first thing in this URL is the endpoint to that specific service. In this case, it would be the Blob service. That takes us right up to that first question mark. Following the question mark, We had the various settings that we selected to create the Shared Access Signature. Starting with SV, which is the storage services version. The next setting starts after the ampersand and this is SS. These are the allowed services. Here are B and F, Blob, and file. SRT is the allowed resource type. Service, container, and object. This is followed by the allowed permissions, which is SP, and we have read, write, list, etc. SE is the start and end dates. That takes us way down to the last line. The next setting after the ampersand is the SPR. These are the allowed protocols, as you recall, we only allowed HTTPS, and finally, SIG was the key that we assigned the SAS to. 


# Manage access keys
An Azure storage account has two access keys, a primary and a secondary key. These keys are used to authenticate application requests to the storage account, and whoever or whatever has access to those keys will have unrestricted access to the entire storage account. Because of this, there are several Microsoft best practices that you need to be aware of
1. Microsoft recommends that you use the Azure Key Vault to manage your access keys. 
2. Do not share the keys
3. Use a shared access signature whenever possible
4. Regenerate your keys regularly, or if you suspect that the keys have been compromised. 

When you do need to regenerate a key, because it's been some time since you've last regenerated, or you suspect that your keys have been compromised, it's a really simple procedure. The first thing you'll do is update your apps to use the second key. You'll regenerate the first key, update the apps to use the first key, and regenerate the second key. And Microsoft recommends using the same key for all apps, as it's much easier to update and track the keys, especially after key generation. 

Let's take a look at this procedure in action in the portal. You will find access keys under settings in your storage account, and going back to our previous procedure, the first thing you'll need to do before you start regenerating the keys is you'll update your apps to use key two, using the connection string. This ensures that the applications are not disrupted during generation. Once the apps are now using key two, you will regenerate key one. Any apps that are currently using this key will not be able to access the storage account. You would then provide the new connection string from key one to the apps that are using the key two connection string. Then you would regenerate key two. Any apps that are using key two will no longer be able to access the storage account. And that's all there is to it. Remember to regenerate the keys on a regular schedule, don't share the keys, and if you suspect that your keys have been compromised, regenerate immediately to protect your storage account.


# Implement Azure Storage replication
Azure storage accounts are replicated, ensuring durability and availability. To make this a little easier to digest, I've broken down the replication options into 
1. Replication within a primary region
2. Replication within the secondary region. 

In the primary region, we have two choices
Locally Redundant Storage, LRS 
Zone Redundant Storage, ZRS. 

Locally Redundant Storage provides 11 nines of durability. There are three copies of the data within the same data center. LRS is supported on general-purpose v1, v2, blob, BlockBlob, and FileStorage. LRS only protects against node failure. If you need to protect against data center failure, then you need to implement ZRS or Zone Redundant Storage. 

Zone Redundant Storage supports 12 nines of durability. And the data is replicated synchronously across three storage clusters within the same region. Each cluster is isolated in an availability zone. ZRS supports Gpv2, blockblobstorage and filestorage. This is the default replication setting when creating availability sets. ZRS protects against node and data center failure. That's it for the primary region replication options. 

Now onto the secondary region options. All of the replication options that include a secondary region will have 16 nines of durability. There are four options, basically is two options and then we add read to them. 
We have 
 Geo-Redundant Storage, GRS
 Geo-Zone Redundant Storage, GZRS
 Read Access Geo-Redundant Storage, RA-GRS
 Read Access Geo-Zone Redundant Storage, RA-GZRS. 

In all of these scenarios, data is synchronously copied within the primary region or availability zones. The data is asynchronously copied to a physical location in the secondary region. Let's explore each of these options in a little bit more detail. Starting with Geo-Redundant Storage or GRS. Data is replicated to a data center in a secondary region. Typically this data center is over 300 miles from the primary data center. This means that there are six copies of your data, GRS support GPv1, GPv2, and BlobStorage accounts. GRS protects against node failure, data center failure in region-wide outages. If you require read access from the secondary region if the primary region becomes unavailable, then use Read Access GRS. When you implement this replication solution, data can be read from the replica without Microsoft first initiating a fail-over. The secondary endpoint for read access, GRS is youraccount-secondary.blob.core.windows.net. And the same access keys are used for both endpoints. 
Moving on to Geo-Zone Redundant Storage or GZRS. Data is replicated to an availability zone in a secondary region. This means there are three copies in an availability zone in the primary region and three copies in the availability zone in the secondary region. This is only supported on general-purpose V2 storage accounts. It protects against node failure, data center failure, and region-wide outages. And as before, if you need to implement read access from this, then you would use RA-GZRS.
 
Let's pop into the portal and configure our storage account. As you may recall, when we created the storage account, I selected Locally Redundant Storage. I did this because this storage account is not critical and it saves costs. If I decide I want to protect the storage account from a local failure, I need to enable geo-replication and this setting can be found within your storage account blade under settings. But notice, before I can enable geo-replication, I must first update my replication type and this can be found under configuration. Under replication, I can then select from geo-redundant storage or read-access geo-redundant storage. You'll notice that there is no zone redundant storage options here. If you're going to move to zone redundant storage, then you will have to do a manual migration of data. I'm going to select GRS, save. I can now pop back into geo-replication and easily see the replication location and status. As I'm in Canada, the data will replicate to the other Canadian data center only. Your replication locations will be dependent on your regions. 

# Replication using Powershell
We can also do this in PowerShell and is totally simple. I'm going to use the storage account that we created the last time we looked at PowerShell. I'm using the same variables. The commandment to switch from LRS to GRS is to set AZ Storage account, resource group name, providing the resource group, the account name, which again, I'm pulling the storage account name from our variables and our SKU name, in this case, I've mainly popped in as standard GRS. I have not saved those variables as of yet. So let's do that first. Now let's go ahead and set the replication to GRS.
One of the key things to keep in mind is when you want to move from LRS or GRS to a zone redundant storage, remember that is a manual migration.

# Configure Azure AD authentication

Using Azure Active Directory Authentication on your storage accounts provides better security than using the shared key method. Microsoft does recommend using Azure Active Directory Authentication whenever possible. When you create a storage account, you'll need to add an RBAC role to use Azure Active Directory Authentication, even if you have the RBAC owner role assigned already. 
The RBAC roles for storage blobs include the 
1. Storage Blob Data Contributor role, this will allow read, write, delete access to the blob. 
2. Storage Blob Data Reader role, this will allow read access only. 
3. Storage Blob Data Owner role. And you would think this would give you full access to the blob. It does not. It allows POSIX access control for Azure Data Lake Storage Gen2. 

Also, keep in mind that the RBAC role permissions are inherited. Therefore, if you have the Storage Blob Data Contributor role at the subscription level, it will apply to all the containers in all the storage counts in all the resource groups in that subscription. Azure Active Directory Authentication is supported on blobs and files, which is currently in preview, as well as with Azure queues.
Azure Active Directory Authentication is not supported on Azure tables. 

Let's pop into the portal and take a look at how we configure Azure Active Directory Authentication in our storage accounts. We're in the portal and we're looking at a storage account called az104azuread. I have already created a container called az104ad1. If I select this container, you will notice that our authentication method right now is the access key. And at the moment, if I try to upload a file, I only have the option to use the access key. If I take a look at Advanced, the account key is selected. If I try selecting Azure Active Directory user account and then Upload, I will have an error. This is blocked. As Microsoft does recommend using Azure Active Directory Authentication for our storage accounts, let's change this. And you would think the first thing to do is switch to Azure Active Directory user account. But again, you'll notice that I have an error the moment I try doing that. I don't have permission to list the data within this blob. To fix this, I'm going to select Access Control. I'm going to select Role assignments to see what we currently have. I know it's blurred out but you'll notice that I am the owner of this container. But that's not good enough. We need to add in the storage contributor role. To do so, Add, Add a role. To make life a little bit easier, I'm going to search on storage. And remember, I need this Storage Blob Data Contributor role, not the owner role. I know it is somewhat counterintuitive. Now, I need to select the user. In my case, it'll be me. And then Save. We can now see that I have the Storage Blob Data Contributor roles assigned to me. Pop back into Overview. I've had to wait several minutes but now, I can switch to the Azure Active Directory user account. And I don't have an error message. Now, when I upload a file, the Azure Active Directory user account authentication type is already selected for me. And I have the option to upload using either the account key or the Azure Active Directory user account. Again, keep in mind that Microsoft does recommend that you use Azure Active Directory Authentication for your storage accounts. Keep this in mind as it will be important as we cover AZ Copy.