# How to Set Up Microsoft Windows Server 2025
Many organizations use servers for many purposes. One of these is creating an environment that helps manage, operate and support a company's network. One of the tools that can be used for this is Microsoft Windows Server, which provides many useful features. This guide focuses on this operating system and shows how to set up such a server.

In this scenario, we will use a virtual machine in Microsoft Azure to simulate a physical server.

- Step 1: Go to [Microsoft Azure](https://portal.azure.com) and log in with your Microsoft account. If you don't have one, you need to register.

> ***Note for someone who has never used Azure:***
> 
> *You should know some things about pricing. MS Azure mostly works with a Pay-As-You-Go model, which basically means that you pay for something that you use, but there are a couple of features (e.g. support) that you pay for instantly after you select and approve them.\
> So please, read what you click on.*
>
> *Virtual Machines are not that expensive. If you are setting up a VM with Windows Server, where you will learn e.g. Active Directory and you will use it for a couple of hours - you are going to pay around €2-5, which is not expensive for a home lab.*
>
> ***But there's a catch.***
>
> *You also pay for **STORING** everything. Once you close your VM, it is not deleted and you have to do it manually. Otherwise you will pay for storing it in the cloud and once you forget about it for a couple of months - [you might get a big bill](https://www.reddit.com/r/AZURE/comments/1arbror/ever_run_up_a_big_cloud_bill_by_accident_tell_me/).*
>
> *If you are a student and want to keep it cheap, delete all resources after you have done your home lab.*

- Step 2: Click on the "Show portal menu" button in the top left corner and click on "Create a resource" button.

![Show portal menu button](/../main/windows-server-2025/windows-server-setup/assets/images/1.png)

![Create a resource button](/../main/windows-server-2025/windows-server-setup/assets/images/2.png)

- Step 3: Aim your cursor on Virtual machine section and click on "Create" button.

![VM create button](/../main/windows-server-2025/windows-server-setup/assets/images/3-1.png)

- Step 4: Fill out the form. I will explain below each point.

  Subscription & Resource group:

  Virtual machine name:

  Region:

  Availability options:

  Availability zone:

  Security type:

  Images:

  VM architecture:

  Run with Azure Spot discount:

  Size:

  Enable Hibernation:

  Administrator account: 

  Inbound port rules:

  Licensing:

  **At the end, it should look like this:**
