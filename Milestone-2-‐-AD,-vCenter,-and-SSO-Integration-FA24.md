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

![image](https://github.com/user-attachments/assets/0716dec8-0440-45cd-8b67-bbcb8a423753)

- Once thats opened, add these roles: Active Directory Services, DHCP, and DNS

![image](https://github.com/user-attachments/assets/3029f7c4-b7db-46c7-ba8b-f42a218feceb)

- Finish installing those, and create a forest, be sure to name it something like "mark.local" in my case
- Once the forest is created, move over to the DNS options
- Right click Forward Lookup Zones, and make a new zone

![image](https://github.com/user-attachments/assets/92d90d1c-5c54-4c90-8470-54eba988d21f)

- Then do the same for the reverse lookup zone making sure it's for the 10.0.17.0 network

![image](https://github.com/user-attachments/assets/b0a625b6-6520-4a7a-bcb3-cd7f19b1267d)

- Then you can (in the forward lookup zone you created) add all the A records, making sure to add an associated PTR record

![image](https://github.com/user-attachments/assets/f7423946-05b1-4e57-a5f5-6436871a0092)

## Setting up VCenter

### Installation

- Install the VCSA into the MGT VM through a CD Drive:

![image](https://github.com/user-attachments/assets/9bd2754d-699e-41d3-b7b7-da2a26744a39)

- Mount the disk with ```mount "VMare VCSA"```
- Extract the zip and cd through the directories until you make your way to the installer.sh file (found at ```/media/mgmt/VMWare VCSA/vcsa-ui-installer/lin64``` directory)
- Run the installer.sh file with ```installer.sh``` and it will pull up a menu

![image](https://github.com/user-attachments/assets/3e5d98df-382b-4778-b006-72cf9248c355)

- Go through those menu's using the appropriate logins, FQDNs, and IP Addresses
- Once the install is complete, navigate to the IP address you set it as (in this case its 10.0.17.3)

![image](https://github.com/user-attachments/assets/c0b1425c-bce7-4243-8df3-f160c600f32a)

- Login using the credentials set while in setup, and get to the main menu
- Once in the main menu, we can add our ESXi host like this:

![image](https://github.com/user-attachments/assets/3f61875b-f3cc-410c-9202-df5b0c43c85d)

![image](https://github.com/user-attachments/assets/48c59e5e-928c-4394-9643-802c0a698d05)

![image](https://github.com/user-attachments/assets/e65a9e50-f869-4fb9-b6ca-a8208a35e205)

![image](https://github.com/user-attachments/assets/4b3b0529-035c-4549-8f27-e678abb80052)

![image](https://github.com/user-attachments/assets/0e664dfb-3c41-4887-8134-a890fd0a8a61)

![image](https://github.com/user-attachments/assets/408010e1-91ed-4760-aff5-620ae2053ced)

- Click next past this point until you reach the next screenshot

![image](https://github.com/user-attachments/assets/c85c6c3b-5d91-4b96-93a4-af5f09783e4d)












