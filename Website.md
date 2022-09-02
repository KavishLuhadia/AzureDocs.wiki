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


# Different Authorization Technique

I quickly want to go through what are the different ways we can go ahead and actually authorize onto Azure storage accounts. So earlier on, we had seen how we could give public access on to the blob's, which was available in the blob service.

From Azure storage explorer, we had seen how to basically add an Azure account and basically get access on to all of the services available in an Azure storage account, but there are different ways we can actually go ahead and authorize maybe a user or an application on to the use of Azure storage accounts. so we can go ahead and make use of access keys. We can go out and make use of shared access signatures. And we can also go ahead and make use of Azure active directory.

# Using Access Keys

Now, in this chapter, I want to show you how you can access your storage account with the help of Access Keys.

So when it comes to your storage accounts, so if I go on to an existing storage account that I have in Azure, so there's a general purpose V2 storage account. In settings, we have access keys. So access keys are used for authorization to go out and authorize the usage of the services that are
within the storage account. Now, over here, I can go ahead and click on show keys. I could take either key1 or key2.
So over here, let me go ahead and take key one.

Let me go on to Azure storage explorer. I'll go onto my accounts, so over here I already have one account in place, which it's based on the id and password of my Azure admin account. over here Let me go ahead and click on add an account. Now, since I want to go ahead and use my storage account access keys, I'm going to go ahead and choose the storage account option. over here, I'll go and choose account name and key and go on to next. So over here I have to go out and give the account name

Now, since I've already gone ahead and copied the account key, let me go and place it over here. I'll go ahead and copy the storage account name onto the clipboard. I'll paste it over here. I'll put the same as , the display name I'll go onto next and I'll go out and hit on connect

So now over here, when it comes to local, and attached Over here now I can see that I have attached on to that storage account using the access key.

Now over here again, you have access onto all of the services within the storage account, so the access key gives you full authorization over all of the services that are part of your storage account . At any point in time If you want to go ahead and disconnect this particular connection, you can go in and right click and you can go in and hit on detach So over here you can go in and click on Yes to go ahead and click on detach that connection.

Right. So in this chapter, I just want to show you how you can actually connect onto a storage account using the access keys. This is from Azure storage explorer.
So in the next set of chapters, we are going to go out and look at these aspects.

# Using Shared Access Signature at Blob Level

So in the last chapter, we had looked at how we can use access keys when it comes to authorization. Let's look at another way that is known as shared access signatures. Now you can go ahead and generate shared access signatures at the blob level for your blob's or you could go to go ahead and generate shared access signatures at the storage account level.

So the first thing we are going to do is let me go on to our containers actually so I'll go onto containers in the blob service. I'll go on to my data container. over here Let me go ahead and first change the access level for my data container and make sure it is private, no anonymous access and hit on OK, so remember over here, if you go out and now take the URL for, let's say, the image, if you go on to a new tab, so you will not be able to view the image because you don't have the required access. Now, if you go on to the object itself over here, you have a tab for generate SAS
So this is known as the shared access signature. So now this is going to go ahead and generate a unique signature that will allow you to go ahead and
access this particular blob.

Now to go out and generate this signature, it is going to go ahead and use one of the underlying account access keys to sign that signature. Over here, you can go out and decide what are the permissions that are allowable via this signature

One of the best aspects when it comes to the signature is you can actually go in and decide the validity of the signature itself. So the signature will be valid after the start date and time, and it will not be valid after the expiry date and time.

You can also go ahead and say what are the allowable IP addresses it is applicable from. So over here now, the shared access signature will be valid after 12 :39 on this date and on the same date

If you go out and try to use that same access signature to go out and access this blob, it will not be valid after this particular time. So if I go ahead and click on Generate SAS Token and URL , if I go ahead and scroll down over here, you can see something known as a blob, SAS URL

I can go out and copy it onto the clipboard, go on to a new Tab, place in over here. So there is a lot now that actually goes into this URL. So if you want to go out and actually inspect this URL. So again, you have your storage account name, you have the Blob service, you have the container, you
have the image or the blob, but then you have a signature. This is the Shared access signature.

So now if you go out and hit on enter, so now you have access onto the blob itself. So over here, without giving public access level onto the container, you are able to now give access individually to this blob via this shared access signature. At the same time, you also have other security aspects in place as to what are the permissions and what are these start an expiry date time.


# Shared Access Signature at Account Level

Now, in the last chapter, we are looking at how to generate the shared access signature at the blob level. Now I will show you how to generate the shared access signature at the account level.

So if I go back onto my storage account, if I go on to shard access signature again, let me go out and just hide the menu.

Now, over here, you can actually go ahead and decide on the level of access for the various services since the shared access signature is at the account level. You can go ahead and decide which service you are allowing via the shared access signature?

Remember how different this is from the account keys? The Access Keys, which are part of an account, actually give you complete access onto all the services in the storage account.

But over here you can go ahead and decide, OK, I only want to give access on to the blob service as part of this shared access signature. now because you're giving access onto the blob

You have to make sure that you give access onto the service. You gave access onto the container and you give access onto the objects within the container.

And over here you can go ahead and decide on what are the allowed permissions. So, for example, I don't want someone to go out and create a blob or add a blob onto my container. I don't want someone to go out and have the ability to go out and delete a blob and even write a blob onto my container, or onto the containers in the blob service.

I only want them to have the ability to go out and list the blobs within a container and read permissions. You also have versions when it comes to blob. so over here You can also go out and disable, enable, deletion of versions. Again, you have the start and the expiry date time, the allowable IP addresses and again, it'll go ahead and use one of the access keys when it comes to generating these shared access signature.

Let me go ahead and click on Generate SAS and Connection Strings. And over here, the same thing. You have the connection string, you have the SAS token. And you have the blob SAS URL. Now a common mistake

Which students do is that they'll go out and take the blob service SAS URL they'll go on to another tab They'll try to enter it over here. They'll basically get an error. Now, when it came to a blob, we were able to go in and add that shared across signature in a URL because this was only for the blob. over here, this shared access signature URL is for your entire blob service.

This is something that you can't view via the browser. For that, you have to go out and make use of the storage explorer.

So over here let me go onto manage accounts. Let me go ahead and add an account. let me go ahead and go ahead choose used shared access signature URI. I'll hit on next. Over here I'll go ahead and Paste the URI. Over here based on the shared access signature. Automatically, Azure storage explorer can say that you only have access onto the blob end point. I'll go onto next and I'll go and hit on Connect.

Now you can see that you're connected on to these storage account, via the SAS, that is the shared access signature. And over here you can see that you only have access on to the blob container. Only, you can't see the table service, you can't see the queue service, you can't see the file share service. If you go on to an object over here, if you try to go ahead and let's say delete the object. So let me go out and hit on delete. so you can see you're getting an error. It's failed to start the delete process and because based on the shared access signature, you don't have the right permissions in place.

So we have seen with the help of the shared access signature, we have the ability to now restrict access at a much more granular level. so we can go out and decide on the service to give access to. We can also decide on basically what is a time frame for the access as well. 

Right, So this marks the end of this chapter.

# Stored Access 

Now, in the last chapter, we had gone through shared access signatures when it comes to the account level. Now in this chapter, I want to go ahead and show you something known as a stored access policy. So if I go on to my containers, if I go on to my data container. Over here, we have something known as the access policy. And over here, we can actually go ahead and add something known as a stored access policy.

So the stored access policy can be used along with your shared access signatures to give you more control over the access which is given via the shared access signature.

And let me explain, what is the purpose behind this , once I just go out and create these stored access policy, so if I go ahead and add a policy first over here. So over here let me go ahead and just give a simple policy name. Now, over here also for this policy, you can go out and decide on the permissions that are allowed. So will go ahead and give the read and the list permissions and over here

I can go ahead and decide on the time frame. Again Remember, this is for your container. So this access policy is based specifically for your containers, for the blob service.

So if I go ahead and choose the start time, so I'll go out and choose today and over here again I'll go ahead and choose expiry time but let me go ahead and just change the time.

Right. So over here, I've gone ahead and selected my permissions and also selected these start and the expiry time, let me go ahead and just hit on ok right. So we've got the stored access policy in place.

Now, one of the reasons for having this stored access policy in place. so early on, we had seen in Azure storage explorer how to connect on to this particular storage account using these shared access signature.

Now, let's say that these shared access signature gets in the wrong hands and you want to go ahead and invalidate the shared access signature.

Remember that the shared access signature will only be not valid after the expiry date time that you choose. So the only way for this shared access signature to become invalid is for you to wait until it hits that expiry date and time. But there are a couple of ways you can actually go ahead and make sure that these shared access signature becomes invalid.

One of those ways is to go ahead and associate a stored access policy along with your shared access signature. So over here, we have gone ahead and generated our stored access policy and make sure to go out and also click on Save.

Now, let me go back onto my Storage account. Let me go on to Storage Explorer.

Now, over here for my data container let me go ahead and right click, let me go and get or generate a new shared access signature. So we can go ahead and do it from here itself as well, so remember we will and generated a shared access signature from the Azure portal. You can also go out onto the storage Explorer, could be done from here. you can also go out and do it from here as well. If you go ahead and right Click on your container, you can go ahead and again generate a shared access signature over here as well.

So now over here for these shared access signature, instead of actually going ahead and specifying these start and expiry time over here and giving the permissions, I can go ahead and now link it onto a policy so now the permissions along with these start and expired time will actually be inherited by the policy itself.

So let me go ahead and hit on create to go ahead and basically create this shared access signature. Let me go onto Azure storage Explorer. Let me go out and just detach , the Connection that I have over here. I just go ahead and detach another one or two that I have. Let me go back over here. now I'll go ahead and again, copy the URI. let me go on to Azure storage explorer go onto accounts.

Let me go ahead and add an account. again go ahead and use shared access signature, hit on next. Give the URI Over here, let me go on to next, hit on Connect. And now over here, you can see that you have your data container via a shared access signature.

So now over here we can go out and basically list down the files. If you go onto the files, if you go onto the sample dot txt file, if you go ahead and double click on the file, it'll go out and start the transfer of the file onto the local system. So it works as desired

Now, let's say that the shared access signature gets in the wrong hands. So what you can do is that let's go back onto our policy. So I'll go back on to our containers. I'll go onto our data container. I'll go on to our access policy.

I'll go ahead and now edit the policy. And in the policy if you want, you can go out and basically change the expiry time or I can go onto permissions
and remove all the permissions now and hit on ok and then click on Save. Now in Azure storage explorer. If I go ahead and let me first of all close this and close whatever tabs I have open, and let me go ahead and click on refresh all.

So now over here, in terms of local and attached, if I go on to my storage accounts, so over here I can see that I don't have, you can see that I just don't have, again, that connection in place let me go out and try to establish the connection again.

So let me go ahead and copy the URI again, go on to storage explorer. So I'll go ahead and add an account, use a Shared access signature, go onto next, add the URI, go onto next hit on Connect.

So if I go on to data, that shared access signature over here, it's saying, the server failed to authenticate the request.

So over here now because we have gone ahead and made changes onto these stored access policy, it has gone ahead and had an effect on that shared access signature. Now, over here, you can see that I also have data one in place. now when it comes to using storage explorer, sometimes there can be these minor issues or glitches in place. So ideally I should only be seeing my data container

But again, the entire purpose of this particular lab is to go ahead and show you the use of stored access policies.

# Storage Account Access using Active Directory

Now, in this chapter, I want to go ahead and show you how you can authorize yourself onto a stage account using Azure active directory. So remember that Azure active directory , so If I go out and just expand this, so if I go on Azure active directory, this is your identity store in Azure. over here, you can go ahead and define aspects such as Azure users, your groups, your devices, etc..

There's a lot that you can actually do when it comes to the use of Azure active directory. Now, over here, I already have some users in place. Let me just go ahead and create a new user as part of Azure active directly as part of my tenant. So let me go ahead and hit on new user.

So I go ahead and choose the create user option. over here, let me go ahead and just give a name for the user. I'll go ahead and specify it as a name over here. Will go ahead and generate my own password , I will need to change this later on. I'll leave everything as it is and let me go out and hit, on create. So over here, I should be seeing my user in place, its storage user, so the complete id of this user is given over here.

It's basically also the name of the user along with my tenant name. So let me go ahead and copy this. So it's copied in notepad.

Now, in order for this user to go out and access my storage account, I need to go out and give specific permissions to this user for my storage account. So in another tab, let me go on to my storage account. Now for resources in Azure, there is something known as access control.

So over here, you basically give role assignments for your users that give access to resources in Azure. So in order for my user, this new user, to go out and have access onto this storage account, I need to go ahead and click on ADD over here and add a role assignment.

In the role assignment, I'm first going to go ahead and add the reader role and over here, I can go out and search for my user. So I choose storage user and I can go out and hit on save, so by giving reader access on to this particular storage account, I am basically giving access, onto that user to go out and read various aspects of this storage account.

So let me go ahead and hit on save.

That is the first role assignment. now for storage accounts since it has underlying data such as your blobs. There is one more role that is also available. So if I go ahead and click on ADD again, Add role assignment's over here

If I go ahead and actually scroll down, there is something known as storage blob data contributor data owner etc..

So at these storage account service level, you also have different roles. So let's say you only want this user to go out and have the ability to go out and read the blob data in the storage account.

You can go out and choose storage blob data reader. again You can go ahead and choose your user. And then go ahead and hit on save.

So now you've gone ahead and given access on to this user. Now we need to go ahead and log in via Azure storage explorer. so again I'll go on to managed accounts. Let me go ahead and add an account. So this time I'll again add an Azure account and hit on next, now over here, I need to go ahead and sign in as this new user. I'll go onto next. Enter my password.

Now, for a new user, you have to go ahead and create a new password and hit on sign in

So now it's authenticating onto Azure in Storage explorer. so over here you can see now you have access on to the default directory the test subscription and this is only because we have given access onto that Storage account.

I'll go ahead and hit on apply So, now over here we have the one as our Azure account user, and over here you can see you have access as your storage user over here You can see you only have access on to that storage account, as an Azure account admin I can see other storage accounts in place and other aspects or other artifacts as well.

But because I've only given access to that specific storage account, I can only see that storage account in place. if I go onto my blob containers
So I can see my container in place. again, I should only have read access because I only give the storage blob data read access for this particular container or this particular storage account.

Now, I should only having read access because remember, I'd only given the blob data reader access. If I go ahead and try to delete this file.

If I hit on delete, So over here, we are getting an error as expected. Now in case if you are not seeing your storage account, or you can't see your data container. It just takes a couple of minutes for the role based access control to take effect.

So just wait for a couple of minutes and then you can try again. If you go onto your tables, you can see that you can't access any tables.

If you go onto your file shares, you can't access the file shares because remember over here, if you go onto the role assignment tab, if you go out and filter on your storage user. So remember, we've only given access to read the blob Data, not the file data, not the queue data, not the table data.

So now over here, I've actually shown you how you can give access on to a user that's defined in Azure active directory.

# Different Authorization Technique

So in the previous set of chapters, we had seen how we could give access onto storage accounts via the use of access keys, via the use of shared accessing signatures and via Azure Active Directory. So the ideal way to go out and give access, the most secure way to give access is to ensure that you have user defined you can also have application defined in Azure active directory, and they can be given access on to your storage accounts.

That's probably the most secure way to access your storage accounts. But you might have used cases where you can't go out and define users as part of Azure active directory. So one of those use case scenarios might be so let's say there is an audit that is going to be conducted for, let's say, your company, and you want to give access on to the audit personnel to go ahead and access the storage account.

Now, in Azure active directory, you can also go ahead and add guest users. But if this is not possible for you, based on your security policies, what you can do is that you can go out and probably generate a shared access signature. Normally, the audit people will only require temporary access on to your data. It could be just access for a day or a week at the max. So during that time, you can go out and give limited access via shared access signatures. Your applications or your programs, you could also go ahead and embed shared access signatures.

Normally, giving access keys is not the right approach. So this should be your last resort in giving access onto your storage accounts. So I said in my perspective, the more secure way is to go ahead and define your users in Azure active directory, then using shared access signatures and then finally, the use of access keys.

# Storage Account Replication

Now, in this chapter, I want to go through data redundancy, which is available for your Azure storage accounts. So if you go onto your storage accounts, if you go ahead and add a new storage account.

So over here, let me go out and basically choose the type of storage account general purpose V2. So there was something available known as replication.
So you have replication options just locally redundant storage zone, redundant storage, etc.. So now I want to go ahead and explain what are these different options?

So what happens that the main point of data redundancy is that, Azure makes multiple copies of your data, when they are stored.

So, for example, when you go ahead and upload a file or an object onto the Azure storage account, remember, that object is stored on an underlying storage device which will be part of an Azure data center. over here
The storage account is an abstraction service, which basically gives you access onto your file or your object.

Now, what happens if the underlying storage device is not available? That means you don't have your file in place.

And normally organizations or companies that are heavily dependent on these objects, if they need those objects to be available most of the time, this can be an issue. That's why, Azure provides different ways in which your data can be replicated, this helps to protect against planned and unplanned events. So if there is a hardware failure or a network failure or a power outage, you can go ahead and make use of these different data redundancy options.

So the first and most basic option is the Locally redundant storage option, so when it comes to the cost, this is the least cost option. Basically, you pay less. now in Locally redundant storage when you have your storage account that is available in a particular location.

So in a data center, when you go ahead and basically upload your file or your object, here three copies of your data are made. This helps to protect against server rack or drive failures. So if I go out and basically scroll down, so over here you will have three copies of your data over here that might be made on different storage devices. So over here even if one storage device, were to go down, you can still access your object via the storage account

Because the storage account might go on to another storage device to go ahead and access your object. So this is locally redundant storage, but what happens if the entire data center were to go down, then you still don't have your object in place.

Then we have the next level of protection, which is known as zone redundant storage. So this helps to protect against data center level failures. Now within a particular Azure region, so, for example, let's say central U.S.. The region is made up of different availability zones, so over here, each zone is a collection of multiple data centers.
Every region has a lot of Azure, data centers and these data centers are split via availability zones. So there is an isolation between these zones at the same time, there is also connectivity between these zones as well.

So when an object is actually stored in a storage account, yes, it will be stored in this availability zone, but that object will also be copied onto another data center in another availability zone. So over here, even if one data center were to go down, you will still have your object available because it might be available in other data centers, which are part of other availability zones.

Now, let's look at our next redundancy option, so over here now we have geo redundant storage, so the entire purpose of zone redundant storage is that, if you go back on to Zone redundant storage, So over here, this helps to protect against data center level failures.

But what happens if the entire region were to go down?

So for business critical applications, this can't be an issue. So then what you can do is that you can go ahead and make use of Zone redundant storage.
So over here, your data is actually replicated on to a different region altogether. So Over here as an example I'm going ahead and showing you two regions, so let's say you create your storage account in the central U.S. region and over here you basically go ahead and choose geo redundant storage.

So firstly, on the central U.S. region, which is your primary region. When you copy an object onto your storage account, it will be copied three times in the primary doing using LRS, So over here it'll be copied onto different storage devices. At the same time, the data will be copied onto another region. Now, the decision on the secondary region is up to Azure So, Azure has this concept of region pairs wherein they have already gone ahead and decided what are the regions that need to be paired together in this particular use case. So the data in the secondary region will also be copied using LRS. So over here, even if the entire central U.S. region goes down, it will be available in the secondary region.

Now we also have a variant of Geo redundant storage, and that is read access geo redundant storage. So in the earlier case, what happens is that your data is being replicated from one region onto another. Now you can only access the data in this region if this region goes down, but in read access geo redundant storage. You can actually access your data in both regions at the same time. So if an application needs access on to objects in both of its regions, you can go ahead and choose read access geo redundant storage.

Now, if I go out and scroll down, there is another variant when it comes to geo redundant storage and that is geo zone redundant storage.
We also have that variant of Read Access Geo Zone redundant storage. So how this is different from the normal geo redundant storage, is that so Remember, over here in the primary region, everything is replicating, using LRS. So over here, if a data center goes down in the primary region, then you won't be able to access your data until a failover happens onto the secondary region. But if you go onto geo zone, redundant storage over here your data is made available in the primary region using availability zones. In the secondary region It will be the same using LRS

Right. So this is an explanation behind the different redundancy options that you have for storage accounts.

# Lab - Trying out Redundancy

Now, here we are in Azure. Now let's go ahead and create a storage account which has a different redundancy option. So let me go ahead and choose a storage account. Over here let me go ahead and choose an existing resource group.

Now, over here, let me go ahead and give a unique account name, I'll go and leave the location as it is. I'll leave the performance as it is and I'll leave the account kind as It is. And over here. Let me go ahead and choose read access geo redundant storage.

Let me go on to next for Networking, leave everything as it is. Go on to data protection. Go on to advance. Go on tags. Go on to review and create and let's go out and create this storage account. Let's come back once you have the storage account in place.

Now, once we have the storage account in place, so I'll go ahead on to the resource, now over here, I'll go on to Container's let me go out and create a new container. So I'll go out and again give a name for the container. I'll hit on create.

I'll go onto the container. Let me go ahead and again upload an object that I have on my local system. So, again, I'll go ahead and let's say upload the sample dot txt file. let me go out and hit on upload.

Right So we have this in place.

Now, if I go on to my storage account, if I go on to the over view. so remember, we had gone ahead and enabled Read access Geo redundant storage.
So over here you can see the replication type. And now over here in the status, you can see that you have something known as primary available
and secondary available. And you can see that you have two locations for your storage account.

So you have the main north Europe region and you have the West Europe region. So now the data in your storage account is going to be replicated on to the West Europe region. Now, if I go on to the geo replication option, so you can see both of your end points in place.

Here You can you can also go out and prepare for a fail over if you want to. So that means that, remember, your primary region is north Europe, in a fail over your primary region will become the west Europe location.

Now over here, let me go on to my containers again. I'll go onto my data container. I'll go onto my sample dot txt file. , I'll go and copy the URL and let me go on to a new tab. So Over here because I don't have the right access in place, so let me go ahead on to the container, change the access level onto blob anonymous access hit on OK, so now let me go ahead and refresh the page and now you can see the contents of the file.

So now over here, we are accessing this particular blob in our primary location. If you want to go ahead and access this file in the secondary location in the West Europe location, you have to go ahead and append secondary onto this URL and hit on enter.

And now you are accessing this file from the West Europe location, from your secondary location, remember, because it chose the replication options. If I go back on to the overview. So over here in the replication because we have gone ahead and chosen read access geo redundant storage. That means your data is also readable from the secondary location.

Right. So in this chapter I want to go out and give you an example when it comes to the replication options.

# Access Tiers

Now in this chapter. I want to give an introduction on to the Access Tiers feature, which is available for the blob service in your storage account.

Now, when it comes to your storage account, when it comes to the pricing. One of the aspects for the pricing that you pay for is based on the amount of storage. So over here from the Microsoft pricing page for the Blob service, for the Azure storage accounts, I'm giving you an example on the pricing for the blob service. So over here, when you look at the first 50 terabytes per month.

You can see that there is something known as different access levels over here different access tiers, so, you have something known as the hot, the cool and the archive access still. Now by default, when we have been uploading our blobs in the blob service. Everything was being uploaded in the hot access tier

Over here, when you go out and do a comparison of the cost, you can see that the cost is less when it comes to the cool access tier and the cost is even much more less when it comes to the archive access tier .

So when it comes to the storage of your objects, there is a difference when it comes to choosing an access tier. Now, even though over here you are looking at quite a less cost when it comes to the GB aspect. But when a company starts storing millions and millions of objects in a storage account, this price point actually becomes important.

And that's why we have this concept of these different access tiers.

So there are these three access tiers which are available, so you have the hot, the cool and the archive access tier

Now, the hot access tier is used for data that is accessed frequently, the cool access tier is used for data that is accessed infrequently and stored for at least 30 days. You then have the archive access tier. This is used for data that is rarely accessed and stored for at least 180 days. When it comes to the hot and the cool access tier.

This is actually enabled at the storage account level. The archive access tier can only be enabled at the blob level.

#Lab Access Tiers

Right, so in this chapter, I first want to go out and give an introduction on to this feature of access tiers So here we are in Azure. now I currently have a set of storage accounts in place. now if I go on to one of my existing storage accounts now over here.

The access tier that has been set for this storage account is the hot access tier. Now, when you go ahead and actually create a storage account, if I go on to another tab, if I go onto storage accounts, if I go ahead and create a new storage account.

Over here, if I go out and scroll down and if I go out and choose storage V2, and over here let me go and quickly choose a resource group, give a unique storage account name. I'll go onto next for networking. I'll go onto data protection and let me go on to advanced

Now in advanced, you have something known over here, as the blob access tier. so over here, you can go ahead and decide what should be the default access tier for objects that are uploaded onto this storage account. So by default, it goes ahead and adds the hot access tier. over here

You are not going to see the option of the archive access tier. At these storage account level You can only go ahead and choose having the hot or the cool access tier. And remember, all of these tiers make a difference when it comes to the pricing for storage for the underlying objects.

If you have an existing storage account like we have over here, if you go on to the configuration for your storage account over here, you can actually go ahead and choose to change what is a default access tier for your blob. So this is something that you can do. So if I go ahead and choose the cool access tier. So let me go ahead and click on Save. Right.

So that is done, so it's saying the settings might take 30 seconds to take effect. If I go on to the containers, if I go on to an existing container, so there are some files I have in place. now, earlier on these files were basically of the hot access tier, but now I can see that it has all been changed on to the cool access tier.

So if I go onto the files over here, I can see all of it is now the cool access tier. So this is now a property at the account level, whenever we upload an object onto the storage account, it will be a part of the cool access tier

And that means we are now paying less for the storage of this object in the storage account. Now, for us personally, if you're just having two or three objects, it doesn't make a difference at all. It makes a difference when you start storing a large set of objects in the storage account.

Now you can go on to each individual blob and object, basically. Over here also, you have the option of changing the tier. so if I go ahead and click on change tier, over here in the access tier at an individual blob level, you can also go out and change the tier. And over here, you can see that you have the additional aspect of choosing the archive access tier. So in your storage account You have the ability to mix and match. so your blob's can be either in the hot, the cool or the archive access tier. At the storage account level, you can go in and decide what should be the default access tier for the objects that you have in your storage account.

# Lab Storage Account Achieve Access Tier

Now, in this chapter, I want to go through the archives access tier. so remember this access, tier can only be enabled at the individual blob level.
Now, the archive access tier is the least cost option when it comes to your storage of your blog objects, then why can't we just go ahead and store everything using the archive access tier. And that's because there is a small caveat when it comes to storing your objects in the archive, access tier.

As soon as you go ahead and choose the archive access tier for your object, you can't directly go ahead and access the object itself. If you want to go ahead and access the objects, let's say you want to go ahead and open the object, you want to go ahead and edit the object, you want to go out and do anything with an object. The first thing that you need to do is to go ahead and re hydrate that particular object in order to access it.

So you had a file in place you had to go out and rehydrate that file. So in this rehydration process, you are going to go out and change the access tier for the underlying object onto either the hot or the cool access tier that is the only way you can actually go ahead and access the object and it takes time to go out and rehydrate that object.

So when you go with the rehydration process, there are two options in place. You can go ahead and choose the standard priority. Here the request is basically processed in order and it can take up to 15 hours to actually go ahead and change the access tier for that object. And only after this time you can actually go out and access the object and then you have high priority.

But again, over here you could have the request basically finishing under one hour for objects under 10 gigs of size. So again, over here, if you're looking at minimizing storage cost, that is still a process when it comes to accessing the object itself.

That is why you should only go out and use the archive access tier for those objects that are not accessed that frequently at all.

Basically, those objects which are archived in nature. So if I go onto Azure So over here, I basically in my container, I have basically an object , our sample dot txt file . if I go out and change the tier. And over here, If I go ahead and choose the archive access tier Over here also its giving you that information, warning that in order to go ahead and basically access the object, it needs to be rehydrated back onto either the hot or the cool access tier, which could take around several hours.

So let me go ahead and hit on Save. So once you have this in place, you can see that it's currently being archived and it can't be downloaded, so even over here you can't see the download option. If you go on to edit, you will not be authorized to edit the object because it is now in that archive state. Over here also you can see it is in the archive Access tier. The only way to go out and actually access this object is to go on to the object . Again, change the tier either onto the hot or the cool access tier and over here, You have that Re hydrate priority.
And remember, this will take time. 
Right. So in this chapter, I want to go through it archives access tier

# Costing Aspect of Access Tier

Now, in this chapter, I just want to go through some other important costing aspects when it comes to the blob's in your storage account.
So I talked about access tiers. I talked about the pricing when it comes to the storage of your objects. So the storage cost of objects in the cool access tier is less than that of objects in the hot access tier and the storage of objects in the archive access tier is basically less than that of the cool access tier. This is when it comes to the storage costs.

But when it comes to Azure storage accounts, there are other costs that you also have to take into perspective. So you also have different costs when it comes to the right operations. So in the right operations or even in the read operations. So these are read operations per 10000.

So again, if you just have a few objects, this doesn't make a difference. But for companies that store millions of objects, this does make a difference. So reading an object in the hot access tier is less than that of the cool access tier. So here you can see it is more. And in the archive it's even more. When looking at read operations over here These are read operations based on the fact that they're going to go out and convert them onto either the hot or the cool access tier That is why it is very important to understand.

Remember those definitions of the cool and the archive access tier. It is used for data that is accessed infrequently when it comes to the cool access tier and the archive access tier for data that is rarely accessed. So over here Yes, you are saving on storage costs, but if you have objects that are being read frequently, that are being updated frequently, then don't go ahead and choose the cool, or the archive access tier.

In the end, you might be spending more. If you have objects that are accessed frequently, go ahead and choose the hot access tier. Another important
concept is something known as an early deletion fee. When you go out and have an object in the cool access tier there, that is an assumption that that object will be in that access tier for at least 30 days, even when it comes to the archive access tier that is an assumption that that object will be in the archive access tier for at least 180 days.

If you have a blob in the cool access tier and you go out and decide to change the access tier on to, let's say, the hot access tier after just 10 days, then you are still charged for the cost for the additional or the spare 20 days of the cool access tier. This is known as the early deletion fee.

So if you are really sure on the requirements on the storage of your objects, then go ahead and decide on what should be the right access tier for the objects in your storage account.