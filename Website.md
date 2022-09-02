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

# Other Aspects of Object
Now, in the last section, we had seen how to upload a set of blobs onto the storage account and how can we access blobs . now,  Just a couple of more aspects when it comes to the objects itself
Now, when you don't need an object, you can go ahead and choose the object and you can go ahead and hit on delete.

Next, if you want to go ahead and upload a blob or create basically a blob, with in a folder. so in general-purpose V2 storage account, you can see everything is within the root of the container itself. But maybe you want to go ahead and just create a folder and within the folder you want to go out and upload the blob.

Now, if you want to have proper folders and if you want to go out and have access control at the folder level, there is another type of storage account that you can create, and that is known as a **Data Lake Gen 2** storage account. If you go out and create an Azure data lake Gen 2 storage account over there, you will actually see an option to go out and create a folder because the way that is structured is a little bit different.

But if you want to go out and create a folder for blob in general-purpose V2 storage account. What you can do is that you can go out and hit on the upload button, just select the file, the file from your local system. If you scroll down, you have something known as upload to folder. So over here You can go out and just create a folder name or give a folder name and hit on upload.

# Blob Service Use Case
Now, we have seen the blob service which is available for Azure storage accounts, now as an architect because you are going ahead and tackling different situations. I'll give you one of the most simplest use case when it comes to using the blob service. So we have seen that in the blob service, you can actually go out and start uploading your files. These files are basically known, as objects. Now, let's say that a company has a Web application. Users are using this Web application to, let's say, go ahead and upload videos. now instead of storing those videos on, let's say the machine, which is actually hosting the application, in order to go ahead and isolate the storage layer of these videos and your application, you can actually go ahead and create a container in a storage account and the application can actually go out and store the videos in the particular container. There are software development kits which are available. So, for example, if you have a dot net based application, that software development kit can actually interact with Azure storage account.
So we have seen working with Azure storage accounts from the Azure portal but there are various other ways, you can actually go out and interact with Azure services, so you could have a dot net program in place which could go in and interact with containers. It can go and actually upload files on to the blob service. So instead of actually storing the videos, as I said locally on the machine, hosting the application, you can go out and make use of storage accounts and store everything in the container.
Remember, each video gets a unique URL and basically now you have a clear isolation between the application and the storage account layer that's hosting the videos.
So this is a very simplistic use case scenario on where you can actually go and use the blob service.

# Azure File Service
Now, in this section, we are going to go ahead and look at the file service, which is available in Azure storage accounts. Now using the file service again, you can go ahead and store files in Azure storage accounts. But over here instead of actually storing them in containers, as blob's, as objects, they are stored, as Normal files within a file share. This file share then can be accessed by multiple users.

It's just like a share in which you want to share files across multiple users or multiple virtual machines. So virtual machines or your workstation can go ahead and map a drive on to the files share and access it.

You will access file share via these server message block (SMB) protocol.

Right, so early on, we had looked at the blob service in our storage accounts.

Now let me go back onto our storage account. over here

go on to overview for your storage account, if you go out and scroll down, you can go on to file shares. let's go ahead and click on file shares and over here

Let's create a new file share.

Now, give a name for the file share and you can also go ahead and set a maximum quota for a file share. So normally in organizations, when they go in and actually create file shares even there, they also have some sort of quota to ensure that the file share doesn't go beyond a maximum threshold that has been set.

We can go on to the file share. You can go ahead and add directory, so this behaving as a regular file system wherein you can go ahead and add directory and upload files.

Let's upload a file. Select a file which I have on my local system and hit on upload. I can also go ahead and add a new directory.

If I click on the file so you can see that we don't have all of the aspects which were given to us when we were uploading objects onto the blob service. Yes, we do have a URL for the file. Now, let me go ahead and copy the URL and let's see what happens. So, over here, it's giving us an error, so it's saying invalid header value, etc

Now, the main reason for this is because I said this is a different way in which you access the files so you don't access the files via the browser

Over here, you basically use that SMB protocol. Basically, you map a drive on to that file share and then you can actually go ahead and basically access the files.

So let's see how we can do this.

So if I go back onto our file share, over here you can see, you have a connect button. Let me go ahead and click on the Connect button. Now, over here it's telling you how you can actually go ahead and connect on to the file share. You can connect to this file share. If you are on a Windows platform, a linux platform or a Mac OS platform, you can go on to your relevant platform over here and then see how you can map a drive.

So if I go on to windows, over here, you can actually go ahead and copy this entire script over here. Now, open power shell on my local system and just right click on my mouse so that it goes ahead and copy that entire code and press on enter.

So now this code has the required credential to go ahead and use power shell to now map a drive that is Z drive on my local system.

On to that particular file share, so actually you can see it's using an access key, which we'll discuss a bit later on, on authorizing itself to go ahead and use the file service in our storage account. So what has this power shell script actually done? so if I go ahead and open up Windows Explorer on my local system over here now you can see that I have a new network location in place.

So if I go onto it, so I am now connected on to my file share from my local system as a Z drive. And over here I can see the files that I have in my file share. I can also go ahead and create a new file over here itself.

So now you can have multiple machines actually connect using that same Power shell script on to this particular file share.
That's the entire purpose of the file share.

You have multiple users who can basically upload files onto the file share or you can have multiple machines that could go out and use the files in this file share. Now, if you're not able to connect on to the file share.
One of the main reasons could be that you might be having a firewall an anti virus system, maybe on your local system that might be prohibiting the connection from the local system on to the Azure storage account.
So the file service actually listens on port 445. So maybe your firewall will not allow traffic on to this particular number.

So this is one issue that you can face. now if you want to go ahead and use a more simplistic way, you don't want to go in and use power shell to actually connect onto this file share. So there is another way if you're on a Windows system. So if I go onto the PC, let me go out and
Right Click and let me go and disconnect this particular network location. So over here if I go on to a computer, I can go out and map a network drive.

I can choose the same drive letter.

What is the name of the folder that I need to give?

So if you go back onto your file share, if you go out and hit on connect, so let me go and just copy this on to the clipboard, let me copy it onto the notepad file. So this is what we need to connect to.

So over here let me go out and put it as the folder. I'll go ahead and remove this reconnect at Sign in. Now we need to ensure that we authorize ourselves to use this particular file share.

We can use - connect using different credentials hit on finish.



So where do we get user and password from?

So going back onto our notepad file over here, it is going to go ahead and use the user of Azure slash new store. And over here we have basically the password. So I need to go out and copy this.

And now we are connected on to the File share, so over here just showing you how you can connect onto the file share from Windows Explorer.

So I've shown you how we can use the file service, which is available in Azure.

# Azure Table Service

Now, in this chapter, I want to go through the table service which is available as part of Azure storage accounts.

Now, over here I'm showing you an example, wherein you could be having an application that is actually storing data, as tables in a sql database.

Now, you could also go out and store data in tables using the table service. But in the table service, this is basically a no sql data store.

So if you look at a sql based database, you basically store data in tables that can be queried via a sql language. So over here just giving an example, if you had data stored in a sql database, you might have data stored in Table, let's say, about courses, so you could have a course table and people are placing orders for a particular course
You might have a different table in place to store the order information. So over here you have the different columns, the course ID, the Course name and price and over here You have the different data rows. Same thing goes for the orders table.

Now in a no sql data store, When it comes to the table service over here, everything is stored, as an entity. So even though in the end you are looking at it as a table. Still over here, as part of the no sql design architecture, it is not stored based on any predefined schema.

So what do we mean by predefined schema? So for this particular table over here, you can see that you have a schema when it comes to what are the column names and each column might have a data type. No sql Data Store, follows a schema less design. It makes the storage of data much more flexible.

If you want structured data to be stored, then, yes, you will go ahead and use a sql DataStore. A no SQL data store, is also structured in its own nature, but again, over here, because you have a schema less design, you can actually go out and play around with how the data will actually be stored.

So I'm giving an example of two entities that can be stored in the table service over here. The first entity also has course information, but along with the course information, it also has the order information as well. So everything is stored, as one item or one entity over here.

The advantage of this is that if you want to go ahead and pull up all the information about the course the orders and the customer, you just have to go ahead and query on one entity.

Whereas if it came in a sql based database, you might need to go out and perform joins on multiple tables in order to get this information.

There are pros and cons of both a seql and a no sql datastore, based on your requirements, you have to go out and decide what is the best option for you when it comes to the underlying datastore.

Over here in the second entity you can see that I only have information about the course and where you have the schema less design, that you don't need to have all of the information that needs to be the same as item or entity No. 1

In the entity, in the table service Everything is a name value pair. So, for example, in the course ID this is the name and this is the value. over here you have the course name and the value. Everything is basically stored as a name value pair

Now, when you go out and actually, again, use a table service, a couple of more aspects. So when you store an entity, each entity basically has something known, as a partition key and a row key. The partition key is used to go out and define the partition to store the entities.

And the row helps to uniquely identify an entity within the partition. Now, the entire idea of having partitions in a data store is to efficiently store the data. Sometimes companies have applications that might store millions and millions of items or records within a particular data store, and when it comes to finding an item within those millions of items, it can be a challenge for the underlying database engine to find that particular item. That's where you have this partition concept in place. By storing data in multiple partitions, you can actually go out and refine the search for an item based on a particular partition.

For example, let's say you're going ahead and partitioning items based on, let's say, the course name, so all the items for course AZ 900 might be stored in one partition. All the items, for let's say AZ- 104 might be stored in a different partition, so now, when you want to go out and find for information for, let's say, the AZ-900 course within your data store, instead of actually searching the entire database for this information, the database engine can just go ahead on to the partition, which has all the information for AZ 900.

This is the primary benefit of basically having partitions So over here, when it comes to the table service, when you go out and add entities, so for each entity you have to go out and decide what would be the partition key and what will be the row key.

So, again, the row key is used to uniquely identify the item within a particular partition

So if you, again, had items all AZ-900 within a particular partition, if you want to go out and help to uniquely identify a particular item within the partition itself, you can go out and decide on something to be the Row key.

So, for example, you might go ahead and choose the order id or even the course id over here as the row key.

So the row key, along with the partition key in this case, can help to uniquely identify this item across the entire database or the entire table service in this particular aspect.

Right, so I thought before we actually go into our lab on how to use a table service, I thought let me go out and explain the table service to you.

# Lab - Azure Table Service

Let's go to storage account and now onto the table Service.

Lets hit on create table. Note over here, you also have something known as a premium table experience when it comes to Azure Cosmos DB. So, Azure Cosmos DB is another no SQL datastore that you have in Azure and even over there. You can actually go out and also host Tables. But you can also go out and use the tables, which is available in storage accounts, so let's go ahead and create a new table. over here

Let's go out and give a name and hit on OK. Now, in order to go ahead and basically enter information into this table. So over here, there's nothing that you can do. You can only go out and select the table and you can go out and hit on delete.

So over here you have something known as these storage explorer. so you can actually go out and use the storage explorer to also work with the various services that you have in your storage account. So if I go on to storage explorer. So over here you can work with your blob containers over here, you can see you have your container.

Also, you can go ahead and upload your files. so you can go out and also download a file as well. You have your file shares also.

And over here, you have your tables. Now you can go on to the customer table and over here. You can go out and start adding your entity. Now, when you go out and add the entry, I said by default, the entity needs to have the partition key in place. And the row key, the name of the property itself is partition key and row key.

It's up to you to decide what are the properties of your item that you want to map onto the partition key and the row key. So, for example, if you go back on to a previous diagram , we had over here, if you want to go ahead and basically add these two items.

So if you want to go out, you can have course name as the partition key. so over here we need to go out and give a value. So let me go ahead and just give AZ 900.

Please note that the partition and Row key are basically of the type string and in the Row key. Let's say I want to go out and add the course ID let me go and add C1 and then you can go out and add additional properties for your entities. So you can go out and click on the add property button.

And over here you can go out and add a property for the additional properties you can see over here, You have different types that are available.

So let me go ahead and add all the information for our first entity over here, so I'll add the price. So over here the price can be added Int32, I'll add the order ID and the customer ID. So I've added the information, let me go ahead and hit on insert

So now you've gone ahead and added an entity. And you can go ahead and add another entity, now again need to go out and add the partition key and the Row key. so over here let me go out and add the partition key as AZ-104 and the row key as the course ID. Now over here in the secondary

I only have the price. So let me go ahead and enter 100 over here. I don't need the order ID and I don't need the customer ID. so I can go out and hit on the cross symbol over here and we can go out and hit on Insert, So over here you can see it has gone ahead and appended null values over here.
So even though it looks like or has that normal table like design over here, in the end, everything is basically a key value pair that is stored in the table service.

If you go out and hit on query over here, you can go out and basically Query based on the partition key or even the row key, if you don't want the partition key and if you go out and just run the query you'll go out and find the rows which basically or the entity was basically mapped onto the partition key of AZ-104. Right. So in this chapter giving a very simple example when it comes to the table service.



I quickly want to go through what are the different ways we can go ahead and actually authorize onto Azure storage accounts. So earlier on, we had seen how we could give public access on to the blob's, which was available in the blob service.

From Azure storage explorer, we had seen how to basically add an Azure account and basically get access on to all of the services available in an Azure storage account, but there are different ways we can actually go ahead and authorize maybe a user or an application on to the use of Azure storage accounts. so we can go ahead and make use of access keys, shared access signatures and Azure active directory.

# Lab Azure Storage Explorer 
Now, in this chapter, I want to go through a tool that is known as the Azure Storage Explorer.

So this is a free tool that you can actually go ahead and use and explore certain resources in Azure such as Azure storage accounts, and even Azure Cosmos DB. 
You can actually go ahead and choose the OS that you are working from and you can go out and hit on the download and you can go out and do the installation. It's a very simple and straightforward installation. Now, I've already gone ahead and installed Azure storage explorer on my local machine. So over here, if I actually go onto the Explorer, this is what I get.

Now, if you've gone ahead and installed Azure storage explorer the first time that you actually go out and launch Azure storage explorer, you might actually get this screen. So the screen allows you to go ahead and connect on to a compatible resource in Azure such as your storage accounts.

So this is the first screen that you might get when you go out and launch Azure storage explorer for the first time.

Now, in Azure I have a storage account in place in this storage account, if I go onto my containers so I have a data container in place over here. I have two blobs in place, an image and a sample dot txt file. So in Azure storage explorer, I could go ahead and let's say sign in on to Azure to access my storage resources, so let me go ahead and choose subscription. over here I'll go ahead and choose Azure. go onto next So over here now It will go ahead and ask us to log in with our Azure account. So I'll go ahead and log in Azure admin account and let me go ahead and hit on next.
So I'll go ahead and enter my password. So now it's going out and performing authentication of my ID against Azure
So now we are signed in.
So now over here, it is going to go ahead and show you all of the subscriptions that are part of your account.

So I'll just go ahead and choose my test environment subscription since I have most of my resources over there and let me go ahead and hit on apply
So now under my subscription, I should be able to see all of the storage accounts that I have. So over here since I'm logging in with my Azure admin account, I can see all of my storage accounts.

I can also see what is inside the storage accounts. So I should be able to see all of my services. So the blob service, the file service, queue service and the table service, if I go on to blob containers, if I go on to my data container. So over here I can see both of the blobs in place and then you can go out and perform the normal operations that you would do from Azure itself. So over here you can actually go out and download the file.You can actually go out and upload files as well, basically your objects. So there's a lot that you can actually do from Azure storage explorer itself.

Right. So in this chapter, I want to give an introduction on to the Azure storage explorer and how you can actually login using your Azure account with the help of Azure storage explorer and see your storage accounts in Azure.

