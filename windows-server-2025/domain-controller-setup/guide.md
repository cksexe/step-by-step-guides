# How to Set Up a Domain Controller in Microsoft Windows Server 2025

This guide aims at showing how to set up a Domain Controller after the successful setup of Windows Server 2025. If you don't know how to create and configure a Windows Server, you can check [how to do it here](https://github.com/cksexe/step-by-step-guides/blob/main/windows-server-2025/windows-server-setup/guide.md).

- Step 1: When you set up your Windows Server correctly, you should have in the top right corner a attention sign close to the flag icon. After you click that, you can see a "Post-deployment Configuration" and a hyperlink "Promote this server to a domain controller". Lets click that.

![DC Configuration](/../main/windows-server-2025/domain-controller-setup/assets/images/1.png)

- Step 2: The first thing to configure is a deployment operation. Basically, we have three options to choose depending on what we want, but in this scenario we choose "Add a new forest" because we haven't set up a domain before. Also, we need to name our new forest. After that, click the "Next >" button.

![Deployment options](/../main/windows-server-2025/domain-controller-setup/assets/images/2.png)

- Step 3: Now, we need to choose Domain Controller Options. I leave them as default. We also need to specify a password for restoration.

![Domain Controller options](/../main/windows-server-2025/domain-controller-setup/assets/images/3.png)

- Step 4: Moving next, we have DNS Options, but we can skip this part because we don't have an existing DNS infrastructure.

![DNS Options](/../main/windows-server-2025/domain-controller-setup/assets/images/4.png)

- Step 5: We can choose the NetBIOS domain name, but you should leave it by default. If the default name causes some conflicts with your already working infrastructure or some policies require you to change it, then it might be a scenario to think about it, but otherwise - it is not recommended.

![Additional options](/../main/windows-server-2025/domain-controller-setup/assets/images/5.png)

- Step 6: Same as in the previous step, leave these by default.

![Paths](/../main/windows-server-2025/domain-controller-setup/assets/images/6.png)

- Step 7: Now you can review everything that you have chosen. Click "Next >".

![Review](/../main/windows-server-2025/domain-controller-setup/assets/images/7.png)

- Step 8: This is the moment, where the installation of your Domain Controller (DC) will begin. Once it loads, click "Install". It might take a while and you will have to restart your server.

![Installation initiation](/../main/windows-server-2025/domain-controller-setup/assets/images/8.png)

- Step 9: After it boots back, installation is done. What might be surprising at first, we didn't get any information about that. Let's check if we set up a Domain Controller. Let's use our Windows search tab and search for "Active Directory". As you can see, we have modules installed, like "Active Directory Users and Computers".

![Active Directory features](/../main/windows-server-2025/domain-controller-setup/assets/images/9.png)

- Step 10: When you open it, you can see that our "forest" is installed, along with several folder-like objects. In Active Directory, some of them are called containers (e.g. Users and Computers), and others are called Organizational Units (OUs), like Domain Controllers. Now we can create users, join PCs to our domain, set up policies and organize our network, but we will do that in [the next guide](https://github.com/cksexe/step-by-step-guides/blob/main/windows-server-2025/active-directory-basics/guide.md).

![AD Users and Computers](/../main/windows-server-2025/domain-controller-setup/assets/images/10.png)

## Summary

In this guide, we promoted our Windows Server 2025 machine to a domain controller. We:

- started the promotion from Server Manager,
- added a new forest and named it,
- set a password for restoration,
- installed the domain controller,
- checked that everything works.

We now have a working Active Directory domain. In the next guide, we will create users, join PCs to our domain, set up policies and organize our network.
