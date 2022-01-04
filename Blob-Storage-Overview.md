In this lesson, we're going to focus on Azure Blob Storage only. Azure blobs are used for unstructured data including files for distributed access, log files, backups, archives, data for analysis, streaming video could also be included here. Access to these objects is done using HTTP or HTTPS. 

There are three blog types that you need to be aware of. There is a 
block blob, this is used for binary in text data, 
page blob which is only used for VHDs and finally we have
append blob which is used for logs. 

so blob storage starts off with the account which is the account owner. Then we have containers. I like to think of containers like folders in a normal file structure. And this is followed by blobs or going back to our folders analogy files. And you'll notice that our URL is your storage account.blob.core.windows.net container and then the blob. 


To allow access to our container without sharing our access keys or shared access signatures, we can use a store access policy that allows for fine-grained access or we can select a public access level. 

And there are three of them,
private, 
blob and 
container. 

And we're going to start off with the first level of private. Only the account owner can see the data. This is the default setting. No anonymous users can access this data. To keep things confusing, 

the next type we have is called blob which is anonymous read access for blobs only. when we apply this setting, the containers are not readable but the blobs in the containers are. 

And finally, the last setting container, yes I know this is confusing. Anonymous users have read access to the blobs and list access to the container.

Store Access Policy
This will allow us to further control access to the container by applying fine-grain access control at the container and blob level. When we use the stored access policy, we can change the start and expiry dates for access limiting how long someone or something has access to that blob. We can also modify the permissions for access and the nice thing about using a stored access policy is we can easily revoke access to that object. 

If we need to protect our data from being deleted or modified, we can use immutable blob storage. Immutable storage can be written once and read many times, the acronym for this is called WORM. When the data is in immutable blob storage it cannot be deleted or modified. We would use immutable blob storage for legal holds, when we have to have secure document retention or compliance. We create immutable blob storage by applying a policy to the container. 

There are two policy types to choose from. 

The first is time-based retention. The data will be kept from when the container was created. For example, if we applied a three-year policy to a container that was created two years ago, the data would only be retained for one more year, not three years from now. 

The other policy type is a legal hold. When you apply this policy, the data is returned until the policy has been cleared. 

That is a high level overview of Azure blob storage. 

To quickly recap, blob storage is used for unstructured data. We can control access at the container level and to further restrict access, we can use shared access policies and finally immutable storage prevents data from being modified or deleted.