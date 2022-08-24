# Creating web servers

Creating web servers will be one of the first steps to high availability through redundancies.

A webserver falls into a type of Virtual Machine (VM). You may also encounter Database and Email Servers.

Virtual Machines (VM) - emulation of a computing system that uses software instead of a physical computer to run programs and applications.

Web Servers - handles HTTP requests and serves web pages.

Database Servers - provides database services to other web applications, web servers, or other devices through a database application.

Email Servers - handles the delivery of email through a network with email software.

# How to create a Virtual Machine

Under Azure services, we'll see the virtual machines.
Remember, there are multiple different ways to search virtual machines, just in case for whatever reason, something changes within the Azure portal.
Select Virtual Machines.
If there are no existing virtual machines, add a virtual machine, from the very top left, with the plus symbol next to it.
Within the project details
Create a resource group (eg. webservers) and click Okay.
Put in my virtual machine name. (eg. web01).
Fill in the region(eg. West Europe).
For the availability options, you can keep it for no redundancy at this moment.

<img width="849" alt="Webserver-2" src="https://user-images.githubusercontent.com/17949884/186454659-cf855563-6ceb-427c-ba9a-06e10b361e5f.png">

Select my image (eg. Windows Server 2019 Datacenter Generation 2).
For the virtual machine sizes, leave it at the default.
Put the username (eg. iisadmin).
Put password and confirm password.
Integrating the Virtual Machine with Your Network Security Group
Now it has the inbound ports. By default, allow selected ports keep it as RDP for now.
The licensing will probably be only applicable if you have this special Windows license.
Click "Review and Create".
<img width="849" alt="Webserver-1" src="https://user-images.githubusercontent.com/17949884/186454572-8693e259-7ab2-429c-bffe-f0a49560012f.png">

After passing the validation test, hit Create.
We will create multiple web servers that uses a load balancer that will properly distribute traffic to each web server. Additionally, should one of usage of the VM's exceed the predetermined threshold (i.e., CPU over 90%), additional VMs will automatically be added to accommodate the resource usage.


# Connecting to the Virtual Machine
Go to the resource.
To my virtual machine, you have two options
Do it directly from the IP address
Download the RDP file and open up the RDP file to automatically connect to the virtual machine (the following steps are based on this option).
Click Connect, and select the option for RDP. Download the RDP file.
Open up the RDP file and click connect.
Type in username (begin with a backward slash) and the password, click Okay.
Click Yes to accept that certificate. It might take a couple of minutes for the server manager to load.


# Setting up the Server Manager
To add your role. You can either do it from Add roles and features or Manage (top right corner).

Select the option Add Roles and Features.
Click Next and keep it at the default setting, role-based or feature-based installation.
Click Next and keep Server as web01.
Scroll down to web server IIS. Click Add the feature and click Next.
<img width="1013" alt="webserver-4" src="https://user-images.githubusercontent.com/17949884/186461194-2e4925d8-9e87-4841-a822-06345431b66e.png">

<img width="1193" alt="webserver-3" src="https://user-images.githubusercontent.com/17949884/186461122-db5b859c-cab2-4e46-9d02-b50544b3ea2b.png">


Keep clicking Next and click Install.
Once successfully installed, click Close.
Go back under Tools, click Internet services IIS manager to access the installed web service.
To add a custom page, right-click Sites, and then switch over to content view, under my website.


<img width="1383" alt="Screenshot 2022-08-24 at 17 41 36" src="https://user-images.githubusercontent.com/17949884/186479190-f558461c-45d9-4ff2-b225-623231fc1efe.png">
<img width="1383" alt="webserver-5" src="https://user-images.githubusercontent.com/17949884/186478987-9237d1b0-deec-4ccc-851e-a65bb5500e76.png">

# Publishing a Custom Web Page
Access the file explorer, and navigate to the directory that has your web content. From there, click PC, click Windows, click Inetpub, click wwwroot.
Right-click in the empty area, and create a new text file.
Type in "welcome to my first webpage" as an example.
Click File, Choose Save As "index.html", and click Save.

<img width="1383" alt="webserver-6" src="https://user-images.githubusercontent.com/17949884/186478814-826c64bc-6bbd-4b8f-9706-45149ec4e6cb.png">

# To see the webpage
Go back to my portal, and click Home, Click Virtual machines under Azure services.
Select the virtual machine web01.
Under networking, click Add an inbound port rule.
Leave Source as "any".
Leave Source port ranges as "*".
Leave Destination as "any".
Enter "80, 443" below Destination port ranges.
Leave the Protocol as "any" and the Action as "allow".
Your priority numbers are going to be the opposite, so the lower the number, the higher priority. Enter "HTTP access" below Name
Click Add.
<img width="1383" alt="webserver-7" src="https://user-images.githubusercontent.com/17949884/186478004-61da1af8-3bcc-4c1d-ae96-117ebc71072b.png">

Then you will receive a notification showing it was successfully created, which completes the setup of a web server on our virtual machine.
After a web server is created it will need to be connected back defining the Networking preferences and using the Server Manager. And if everything is properly set up, the test web page will render.
<img width="1383" alt="webserver-8" src="https://user-images.githubusercontent.com/17949884/186478278-9f0ba4a9-59b8-40e6-8d93-6c9c9c437dc3.png">

