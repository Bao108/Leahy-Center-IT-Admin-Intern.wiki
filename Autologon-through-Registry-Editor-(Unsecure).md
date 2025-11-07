# Registry Editor (Autologon & Unsecure)

Open **Registry Editor** from Windows taskbar 
* Navigate to **HKEY_LOCAL_MACHINE** -> **SOFTWARE** -> **Microsoft** -> **Windows NT** -> **CurrentVersion** -> **Winlogon**

Click new on the empty space and add a String Value labeled: **The DefaultPassword** 

* The value of this string will be your password (viewed in plaintext)

Click on **AutoAdminLogon** to change the value to 1

Click on **DefaultUserName** input the user you want to autologon

_**Note** the **DefaultDomain** key string should be in registry if not then add it and the value of the string will be your **Domain Name**_

**Restart** Computer to apply changes made in Registry editor 