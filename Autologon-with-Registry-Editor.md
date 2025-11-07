# Registry Editor (Autologon)

Open **Registry Editor** from Windows taskbar 
* Navigate to **HKEY_LOCAL_MACHINE** -> **SOFTWARE** -> **Microsoft** -> **Windows NT** -> **CurrentVersion** -> **Winlogon**

Click new on the empty space and add a String Value labeled: **DefaultPassword** 

* The value of this string will be your password (viewed in plaintext)

Click **AutoAdminLogon** to change the value to 1 (In Registry Editor it's like Binary 0 means off and 1 means on)

Create **DefaultUserName** input the user you want to autologon

_**Note**: the **DefaultDomain** key string should be in registry if not then add it and the value of the string will be your **Domain Name**_

**Restart** Computer to apply changes made in Registry Editor 

_**Note**: this is method for Autologon is **unsecure** because the password is in plaintext a better option for autologon: https://learn.microsoft.com/en-us/sysinternals/downloads/autologon_ or just do not have Autologon enabled.