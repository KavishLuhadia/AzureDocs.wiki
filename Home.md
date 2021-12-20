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

