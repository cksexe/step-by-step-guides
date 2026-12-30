# How to Set Up Microsoft Windows Server 2025
Many organizations use servers for many purposes. One of these is creating an environment that helps manage, operate and support a company's network. One of the tools that can be used for this is Microsoft Windows Server, which provides many useful features. This guide focuses on this operating system and shows how to set up such a server.

In this scenario, we will use a virtual machine in Microsoft Azure to simulate a physical server.

- Step 1: Go to [Microsoft Azure](https://portal.azure.com) and log in to your Microsoft account. If you don't have one, you need to register.

> ***Note for someone who has never used Azure:***
> 
> *You should know some things about pricing. MS Azure mostly works with a Pay-As-You-Go model, which basically means that you pay for something that you use, but there are a couple of features (e.g. support) that you pay for instantly after you select and approve them.
So please, read what you click on.*
>
> *Virtual Machines are not that expensive. If you are setting up a VM with Windows Server, where you will learn, e.g. Active Directory, and you will use it for a couple of hours - you are going to pay around €2-5, which is not expensive for a home lab.*
>
> ***But there's a catch.***
>
> *You also pay for STORING everything. Once you close your VM, it is not deleted, and you have to do it manually. Otherwise, you will pay for storing it in the cloud and once you forget about it for a couple of months - [you might get a big bill](https://www.reddit.com/r/AZURE/comments/1arbror/ever_run_up_a_big_cloud_bill_by_accident_tell_me/).*
>
> *If you are a student and want to keep it cheap, delete all resources after you have done your home lab.*

- Step 2: Click on the "Show portal menu" button in the top left corner and click on "Create a resource" button.

![Show portal menu button](/../main/windows-server-2025/windows-server-setup/assets/images/1.png)

![Create a resource button](/../main/windows-server-2025/windows-server-setup/assets/images/2.png)

- Step 3: Aim your cursor on the Virtual Machine section and click on "Create" button.

![VM create button](/../main/windows-server-2025/windows-server-setup/assets/images/3-1.png)

- Step 4: Fill out the form or just copy my settings from the screenshot. I will explain below each point.

  **Subscription & Resource group:** In Azure it is possible to create many subscriptions, e.g. to organize specific resources into specific subscriptions for better cost tracking. By default, you should have only one "Azure subscription 1". You can keep it like that. The resource group acts like a folder for every item that your VM needs to work, like the VM itself, network settings and others. By default, Azure will create a "(New) Resource group". You can leave it like it is, but if you want to name it differently, feel free to do that.

  **Virtual machine name:** Basically, it is your Virtual Machine name.

  **Region:** Choose a region that you are the closest to.

  **Availability options:** Choose Availability zone. It is all about SLA (Service Level Agreement). Zone is better, but it might not be available in your region. If you want to learn more about the differences, move to this *[article](https://techcommunity.microsoft.com/blog/itopstalkblog/understanding-availability-sets-and-availability-zones/1992518)*.

  **Availability zone:** Logical container where you can put anything you want, like a box. Of course, there is more depth to that. Choose whichever you want.

  **Security type:** Form lets you select different security features.

  **Images:** Operating System list. The one you choose will be installed on your VM.

  **VM architecture:** Azure lets you choose CPU architecture between Arm64 and x64. The main difference between ARM64 and x64 is their CPU design. Both are 64-bit architectures, but ARM64 characterizes with power efficiency and integration, while x64 is built for broad legacy compatibility and heavy peak workloads.
  
  **Run with Azure Spot discount:** It's an option that reduces price up to 90% off, but there's no SLA.

  **Size:** Azure lets you choose resources for your VM. You can check how much each resource position costs. Don't be scared about the price, VM works with the pay-as-you-go model, which I described before.

  **Administrator account:** Type in your credentials for your VM machine. Don't forget them, otherwise you won't be able to use your machine.

  **Inbound port rules:** Click none. What it does is you can open some ports for remote access, like Remote Desktop Protocol (RDP).

  **Licensing:** If you ever bought a Windows Server license, you can get a discount. Otherwise, don't click on the checkbox.

  **In the end, it should look like this:**

  ![Basics Tab 1](/../main/windows-server-2025/windows-server-setup/assets/images/4.png)

  ![Basics Tab 2](/..//main/windows-server-2025/windows-server-setup/assets/images/5.png)

  - Step 5: Click Review + create button and let Azure check if it is possible to create a VM with the settings you choosed.

  - Step 6: If verifiction succeeded, click on "create" button. You can see on this Tab your costs per hour, which should be very small.
  
  ![Review + create Tab](/../main/windows-server-2025/windows-server-setup/assets/images/6.png)

  - Step 7: Wait till deployment is complete. Once deployment is over, don't run it yet. It is a good time to set your IP machine for static, e.g. if you want your server to be a domain controller.
 
  - Step 8: To configure your IP machine for static, you need to follow this path: click on the "go to resource" button or search for your VM by name -> on the left of your screen click "Networking" tab -> Click on "Network settings" -> click on your Network interface / IP configuration section.
 
  ![Go to resource button](/../main/windows-server-2025/windows-server-setup/assets/images/7.png)

  ![Networking Tab](/../main/windows-server-2025/windows-server-setup/assets/images/8.png)

  ![Network interface section](/../main/windows-server-2025/windows-server-setup/assets/images/9.png)

  - Step 9: Click on your config name (should be named "ipconfig1" by default) and on your freshly opened tab on the right, set allocation to static and save.

  ![IP config Tab](/../main/windows-server-2025/windows-server-setup/assets/images/10.png)

  - Step 10: Now we need to go back to the overview tab of VM. Now we can launch our VM. Click on "Connect" button and click on "Connect via Bastion". Choose Standard SKU and Deploy Bastion. It might take a while.
 
  ![Connect via Bastion](/../main/windows-server-2025/windows-server-setup/assets/images/11.png)

  ![Deploy Bastion](/../main/windows-server-2025/windows-server-setup/assets/images/12.png)

  - Step 11: Type in your credentials and connect.

  ![Logging in to VM](/../main/windows-server-2025/windows-server-setup/assets/images/13.png)

 - Step 12: Your VM should open in a new tab of your browser. After it loads, you should see some OS configuration questions.

  ![OS Configuration](/../main/windows-server-2025/windows-server-setup/assets/images/14.png)

 - Step 13: Now you should see your OS booted and your Server Manager Dashboard with a pop-up about Azure Arc. You can close this pop-up. It's time to configure your Windows Server. Click on the manage button in the top-right corner of your screen and click on "Add Roles and Features."

  ![Server Manager](/../main/windows-server-2025/windows-server-setup/assets/images/15.png)

  ![Adding roles and features](/../main/windows-server-2025/windows-server-setup/assets/images/16.png)

 - Step 14: Now you should have a configuration walkthrough tab of your Windows Server. Every step, you will get guidelines about configuring your server correctly (e.g. you can see on your first tab that it tells you to make your IP server static). Read and click "Next >".

  ![Welcome configuration tab](/../main/windows-server-2025/windows-server-setup/assets/images/17.png)

- Step 15: Choose "Role-based or feature-based installation".

 ![Installation Type](/../main/windows-server-2025/windows-server-setup/assets/images/18.png)

 - Step 16: Choose your server and go "Next >".

  ![Server Selection](/../main/windows-server-2025/windows-server-setup/assets/images/19.png)

 - Step 17: Choose roles which you want to be added on your Server. Ignore all the warnings and click continue/next.

  ![Roles and features selection](/../main/windows-server-2025/windows-server-setup/assets/images/20.png)

 - Step 18: For every role or feature checked, you will have a description what it does in the next tabs. You can read them, if you want to know what they do or just skip them and continue till "Confirmation" tab. Once you get there, click "Install" button.

  ![Installing roles and features](/../main/windows-server-2025/windows-server-setup/assets/images/21.png)

 - Step 19: Now you need to give it a couple of minutes to install. Once it's done, you can safely click "Close" button.

  ![Further installion](/../main/windows-server-2025/windows-server-setup/assets/images/22.png)

  ![Closing installation tab](/../main/windows-server-2025/windows-server-setup/assets/images/23.png)

 - Step 20: Now I highly recommend to restart your machine for a good measure.

  ![Restarting VM](/../main/windows-server-2025/windows-server-setup/assets/images/24.png)

 - Step 21: As you can see I had some errors on Local Server and All Servers Tabs. Lets try to troubleshoot it. I clicked on services on local server tab and clicked on "Go To Local Server".

  ![Some Troubleshooting](/../main/windows-server-2025/windows-server-setup/assets/images/25.png)
  ![Local Server Services Tab](/../main/windows-server-2025/windows-server-setup/assets/images/26.png)

 - Step 22: It shows that InventorySvc service has stopped. Lets try to restart it.

 ![Restaring service](/../main/windows-server-2025/windows-server-setup/assets/images/27.png)
 
- Step 23: As you can see, it worked. Windows Server is ready to go! Now you can promote this server to a domain controller and work with Active Directory and configure anything you want.

 ![Main page](/../main/windows-server-2025/windows-server-setup/assets/images/28.png)

## Summary

In this guide, we created a virtual machine with Windows Server 2025 in Microsoft Azure. We:

- created and configured the VM,
- set a static private IP address,
- connected to the server using Azure Bastion,
- installed several roles and features using Server Manager, including Active Directory Domain Services,
- fixed a stopped service.

Our server is now ready for further configuration. For example, we can promote it to a domain controller and set up an Active Directory domain.

**Don't forget to clean up if this is your one time lab.** When we finish our lab, we should delete the resource group to remove the VM and the other resources in it, including Azure Bastion. First, we need to make sure there's nothing in that group we still need. Stopping the VM doesn't stop Bastion charges.
