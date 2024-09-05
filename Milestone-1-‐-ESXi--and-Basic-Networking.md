### Setting up the ESXi host

### Installing ESXi

- The first step we took while installing ESXi onto our supermicro servers was imaging a USB stick with ESXi 8.0.0
![image](https://github.com/user-attachments/assets/c9c0e72b-91fb-46bd-86ac-f5a1a2725864)

- Once imaged, we plugged the USB into the supermicro and booted from it.
- Some of that process looked like this:

![image](https://github.com/user-attachments/assets/80e9f5c0-85f6-401c-b2c7-9c3548c83df7)

![image](https://github.com/user-attachments/assets/45a55ab1-a87d-47a4-b07e-b5e9a7453072)

![image](https://github.com/user-attachments/assets/e1b11c61-9551-45a7-b605-452e7060043b)

- Then we typed in our own root passwords to be able to login to ESXi

![image](https://github.com/user-attachments/assets/50758600-301a-477c-9d00-00b94f0e8f9d)

- Then once into the main panel, we entered our network assignments and enabled the interface in the panel. 

![image](https://github.com/user-attachments/assets/08024b0d-2f0c-4074-b80d-79ade19d7367)

### Logging into ESXi

- We went to the IP we were assigned and set in the panel

![image](https://github.com/user-attachments/assets/ef67a810-9e48-42a2-8336-ee2c3671dfd7)

- Once logged in, you should see a panel like this (without the VMs, or portgroups)

![image](https://github.com/user-attachments/assets/f2a5754f-15aa-4852-b3cd-2a61249f62e4)

- Navigate to the storage tab, then to datastore browser, choose the larger datastore. 
- Once the larger datastore is selected, create a folder inside of it called ISOs, this is where we will put our ISOs for VM creation

![image](https://github.com/user-attachments/assets/13171771-0528-4ede-bfa2-cd31b58106d6)

- Then back out of all of that by clicking the "Close" button in the bottom right. 
- Enter the networking tab, by clicking on it, it should show this tab:

![image](https://github.com/user-attachments/assets/bf576783-46df-4fb9-ac8a-a2dbefe5c620)

- I've already made a port group for my lab "350-Mark" but you won't. Click "Add Port Group" and follow through the menu

![image](https://github.com/user-attachments/assets/3813af38-a964-4a9f-96c4-1080ee09ea29)

- Make sure the VSwitch its placed on is the one with internet access. (You should only need the one that comes with ESXi)

### Creating VMs

- First we need to create a firewall. I'm going to use PFSense
- Follow through these menus to create the VM:



