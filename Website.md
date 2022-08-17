# Azure Storage Account
You can actually go ahead and use a service known as Azure storage, where you can go out and provision an Azure storage account, please note that this is just another resource that will be deployed in your Azure account itself.

Now, depending upon the type of Azure storage account you create, you can go out and get a list of services. 
As part of Azure storage accounts, you can actually go out and make use of the blob service, the table service, the queue service and the file service.

Now, normally in our labs, we would be creating a general-purpose V2 storage account.

As part of this account, you actually get access onto all of these services.

Blob service is the most commonly used service, this is used for storing objects, so if you want to go out and store and share objects such as images, videos, etc, you can actually go out and make use of the blob service. 

Let's say you want to go out and store a simple table like data, you can actually go out and make use of the table service.

If you want to go out and create queues that can be used for sending and receiving messages, then you can go out and make use of the queue service.
 And if you want to go out and create file shares, that can be shared by, let's say, different Azure virtual machines or even between virtual machines in your on premise environment, you can actually go out and make use of the file service.

# Lab- Creating Azure Storage Account
Lets go through the creation of an Azure storage account. So go to all resources, click on ADD and add a storage account.

Hit on new, to go out and create a new storage account.

Choose your subscription 
Choose your resource groups.
Give a unique storage account name.
Next you need to decide on what should be the region for your storage account.
In terms of the performance, you have two types, you have the standard, which is recommended for most scenarios, and you also have the premium.
Now, when it comes to standard, when you go out and create something known, as a general purpose V2 storage account, you get various services that you can actually go ahead and use with the storage account, you can go out and use the blob Service, this is used for storing objects. You can go out and use the table service for creating tables. You can go out and use a queue service which is used for messaging and you can go out and host file share.

If you want better performance for your storage accounts, then you can go ahead and choose premium. In premium, you can decide whether you want to go ahead and work with just blob's by using block blob's or page blob's or if you only want premium file shares. So when it comes to premium storage accounts. There is only a certain type of service that you can actually use with this storage account.

In terms of the redundancy, so this provides high availability for your data. now by default, Azure services already have high availability for the data, but then they provide options, additional options to go out and provide even more availability for your data. For some companies, this is very important. 
Go onto next
Go onto next for Advanced, leave everything as it is. 

There are a lot of features that are actually available with the storage account. And Microsoft keeps on adding more and more features for storage accounts.
Go onto next for networking, leave everything as it is. 

Go on to data protection, so in addition to high availability, they also go out and provide data protection as well. As an example, they enable a feature known as Soft Delete for Blob's. What happens over here is that if by chance you go ahead and accidentally delete an object in your storage account, it will still be available for a period of seven days, this is something that you can configure. This service allows you to go ahead and basically restore blob's or objects that have been deleted. You have many recovery options in place.

Go onto next for tags, leave everything as it is, and then go onto review and create. And then hit on create to go out and create the storage account.

# Working with Blob Service - Uploading an Object
In the last section we have created our storage account. Now, let's go ahead and see how to use the blob service. Go on to containers for uploading your objects onto the blob Service. The first thing that you need to do is to go ahead and create a container. Container as a name does imply is just contain all of the objects that are going to be part of this blob Service.

Hit on New container and give a name for the container. The container has different access levels, so this is one security aspect which is available for containers. This security aspect determines how users can actually go out and access the objects within the container.
Hit on create. Now, once you have your container in place, go inside it.
You can go out and start uploading our objects. Click on the upload button.
You will actually upload a blob. Now, in terms of a blob, you can actually upload your normal files on to this particular service, onto this particular container. But each file that you actually upload is termed as an object when it comes to the blob service and everything is stored as a blob, a binary object in this particular service.

Hit on the browse button and you can go ahead and choose a file (or files) and hit on upload.

Lets say you have uploaded a txt file, go ahead and click on it. So you have the overview page for this particular file, this object.

If you go on to edit over here, if it's a text based file over here, you will see the details of that particular file. Over here You also have the ability to make changes to the file as well. Once you make a change to the file, you can go ahead and hit on save. Note that you could also go out and download this particular version of the file.

There is actually a limitation on this edit option over here. So if your file is greater than Two megabytes , then it will not have the ability to view  file. This is one limitation that I'm aware about.

One of the biggest aspects that you have seen basically in Storage accounts, you don't have to worry about the storage. The underlying storage, which is used for storing your files, is completely managed by this storage service. You don't have to worry about how much storage to allocate over here.



