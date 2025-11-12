## Changing your password in Rocky Linux without logging in

In this Scenario Ideally you'll be stuck in your login screen on your linux machine because you've forgotten your passwd

Step 1: **reboot** your system

Step 2: Once prompted with the main menu screen press **ESC** or **Shift**

Step 3: You'll be prompt to the menu to get into your Linux distro but **DO NOT press ENTER** instead press the "**e**" key this will bring you to **_edit mode_**

Step 4: Using the **Arrow keys** to navigate through edit mode and find "**/swap**" 
<img width="1190" height="90" alt="image" src="https://github.com/user-attachments/assets/a519240c-ec62-4f2b-9e5d-f9ffe520b3c8" />



Step 5: Next to the "**/swap**" add **rd.break enforcing=0**
<img width="1075" height="58" alt="image" src="https://github.com/user-attachments/assets/1876ca5d-f71b-4351-9ff5-3b7a3fd6f26b" />

_**Note: The rd.break enforcing=0 command's purpose is to interrupt the booting process to bring you into emergency mode.**_

Step 6: Press Ctrl+x to exit back into the boot menu and wait until entering emergency mode

Step 7: Give **root** password for maintenance

Step 8: Type this in the emergency mode terminal **mount -o remount,rw /sysroot**

_**Note: The purpose of mounting and remounting is to override the ro (read only) with rw (read and write) this permission changes give you the ability to write changes in this case to the /sysroot file system (rw).**_

Step 9: incomplete....
