## Setting up the DC01

### Installation Process

- Import the ISO's needed onto the ESXi host (VSCA and the SERVER_EVAL ISO) 

![image](https://github.com/user-attachments/assets/61185dcb-b857-4e3c-839f-64af223ad593)

- Once the ISOs are on the ESXi host, create a Windows Server 2019 VM with the SERVER_EVAL ISO

![image](https://github.com/user-attachments/assets/1d100811-4ec7-4b41-9e69-d618310d5ca4)

- Run through the server installation process, making sure to press CTRL+SHIFT+F3 to enter sysprep mode.

![image](https://github.com/user-attachments/assets/dda7045c-7974-4ea0-90cf-c4f63789d6a3)

![image](https://github.com/user-attachments/assets/7284ac68-f2a2-40de-870e-f4bd986febe8)

- Open up a CMD prompt as administrator, and run the ```sconfig``` command to open up a menu for presetup changes
- Change the date and time settings, as well as checking for all recommended updates
- Check for recommended updates until no more show up, then exit the OOBE (Out-Of-Box-Experience)
- Change the network adapter in ESXi to "350Mark" (in my case) and set a manual ip address of ```10.0.17.4/24```, a gateway of ```10.0.17.2``` and DNS server of ```10.0.17.2```
- Make sure to rename the DC by running this powershell command: ```Rename-Computer -NewName "AD01"```, once done, restart the machine
- Open up "Server Manager" and go to the "Add roles and features" tab.
- Once thats opened, add these roles: Active Directory Services, DHCP, and DNS
- Finish installing those, and create a forest, be sure to name it something like "mark.local" in my case
- Once the forest is created, move over to the DNS options



