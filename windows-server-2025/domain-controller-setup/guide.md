# How to Set Up a Domain Controller in Microsoft Windows Server 2025

This guide aims at showing how to set up a Domain Controller after the successful setup of Windows Server 2025. If you don't know how to create and configure a Windows Server, you can check [how to do it here](https://github.com/cksexe/step-by-step-guides/blob/main/windows-server-2025/windows-server-setup/guide.md).

- Step 1: When you set up your Windows Server correctly, you should have in the top right corner a attention sign close to the flag icon. After you click that, you can see a "Post-deployment Configuration" and a hyperlink "Promote this server to a domain controller". Lets click that.

[DC Configuration](1.png)

- Step 2: The first thing to configure is a deployment operation. Basically, we have three options to choose depending on what we want, but in this scenario we choose "Add a new forest" because we haven't set up a domain before. Also, we need to name our new forest. After that, click the "Next >" button.
