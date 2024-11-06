## Command List
### Tutorial 3

- The first command we need to run is this:
```
sudo microstack.openstack catalog list
```
- This command list's the services running underneath openstack, for example:

![image](https://github.com/user-attachments/assets/05127603-76ac-4e1e-8633-b39b6eb4a3fb)

- This command lists all users: ```microstack.openstack user list```

![image](https://github.com/user-attachments/assets/ff37b21e-5a0c-4ed9-8503-22fbc6048ab7)

- This command lists all images on openstack: ```microstack.openstack image list```

![image](https://github.com/user-attachments/assets/63655cb6-8668-491e-a81d-b1f841351a4b)

- This command lists all networks inside of openstack: ```micorstack.openstack network list```

![image](https://github.com/user-attachments/assets/c16a4051-d091-441f-93be-8fc92d8d395d)

- You can also just enter: ```microstack.openstack``` and it will put you into a console where we can remove the prefix (I will be using this for the rest of the lab, assume ```microstack.openstack``` as a prefix for all of the commands): 

![image](https://github.com/user-attachments/assets/cd8d6ff7-2f64-49f8-bcf0-3075a0344284)

- This command lists hypervisors:

![image](https://github.com/user-attachments/assets/5d896f3c-0960-4997-a223-29e29ae8df98)

### Tutorial 4

- We can change the themes here:

![image](https://github.com/user-attachments/assets/272d17c3-b68e-4981-88d1-7f5d71de64a6)

- We can change the password like this: 

![image](https://github.com/user-attachments/assets/fe3b218e-dcfe-4dbd-8d0d-ecfcd4f65a9b)

![image](https://github.com/user-attachments/assets/4e4cc5e4-ab67-47fb-a328-492a9a774891)

- Once we change the password, run this command to update the rc.sh after we have downloaded the file from openstack's page: ```source ~/Downloads/admin-openrc.sh```

![image](https://github.com/user-attachments/assets/b0c45282-db0a-4815-a8f0-2fb28d409447)

- The project menu is made up of these subsections:

![image](https://github.com/user-attachments/assets/8d8ebf49-f62d-4810-8f3f-0329fb98a4e3)

- To find an image click the compute dropdown and enter the "Images" subsection:

![image](https://github.com/user-attachments/assets/27a6d892-64ea-4920-80fc-cc1c3a35b2c9)

- The admin menu is made up of these menus:

![image](https://github.com/user-attachments/assets/64e620cc-7d39-42ea-9639-f45476182814)

- To list hypervisors, we go to Admin → Compute → Hypervisors:

![image](https://github.com/user-attachments/assets/3b08f85f-4918-4bac-a63b-9447cd210c62)

- Navigating through the identity menu, looks like this:

![image](https://github.com/user-attachments/assets/efe49385-e89b-4e6e-b12e-bf327d59f4ce)

- To list all user domains, navigate to: Identity → Domains:

- I seemingly do not have this option for some reason?

![image](https://github.com/user-attachments/assets/a829f69b-eb61-4964-8ba9-165866cf6718)

### Tutorial 5

- Now to manage images through the openstack client
- Run this command: ```openstack image create --disk-format qcow2 --min-disk 8 --min-ram 512 --file ~/Downloads/focal-server-cloudimg-amd64-disk-kvm.img --private ubuntu-focal``` after downloading the file from the openstack tutorial
- Once installed, run this command: ```microstack.openstack image list```

![image](https://github.com/user-attachments/assets/f9654ff5-b4bb-4bb7-a607-59cdc4aae4b2)

![image](https://github.com/user-attachments/assets/cf919f01-479b-4af7-a7c3-68994ebeee11)

- Create the image with these menu options: 

![image](https://github.com/user-attachments/assets/65c063c8-cfb6-4d8e-a40e-1370e75d40ea)

![image](https://github.com/user-attachments/assets/543931e9-03dd-4ac3-8848-94e904ae19e1)

- Manage flavors with these commands: ```microstack.openstack flavor create --ram 1024 --disk 10 --vcpus 1 myflavor```

- Then list it with the command in this screenshot:

![image](https://github.com/user-attachments/assets/84d08cc1-7731-4bfe-bafb-833fc2e1cf91)

- To manage flavors through the dashboard, follow these steps:

![image](https://github.com/user-attachments/assets/3f00fbd4-9e7c-4866-b33e-4579f081e7be)

![image](https://github.com/user-attachments/assets/d7d6ab7e-dd8e-46fd-9ee9-27d3df3649f6)

### Tutorial 6

- To create a domain, run this command: ```microstack.openstack domain create --description "My domain" mydomain```

- Then run ```microstack.openstack domain list```

![image](https://github.com/user-attachments/assets/4edfe623-1b0f-4286-b689-d976bdcbb00b)

- Now that we have a domain, lets use these commands to add users and roles to it.

```
openstack user create --domain mydomain --password admin admin

openstack role add --domain mydomain --user-domain mydomain --user admin admin
```

![image](https://github.com/user-attachments/assets/74cc0661-d1ed-4c20-84e4-d6c38d2d008a)

- Not sure why there still isnt a domain tab, nor a domain login option to choose. I'll have to look into that

![image](https://github.com/user-attachments/assets/368a5449-6ef6-4e45-b1f1-e8bed4b4de07)

![image](https://github.com/user-attachments/assets/acae3e69-ec6c-437f-80c4-3683a907bbba)

- Now to create a new role, run these commands:

![image](https://github.com/user-attachments/assets/5f2be16a-6e8a-4a54-b166-0239542abca2)

- To manage projects, run these commands:

![image](https://github.com/user-attachments/assets/6d0488c3-2926-4d53-94b2-720f8ad1180c)

- Oddly, checking on the project in the dashboard shows no domain:

![image](https://github.com/user-attachments/assets/0525bdcd-490c-42b2-945e-27f5a37b3c4d)

- To add and list a user in a domain, run these commands:

![image](https://github.com/user-attachments/assets/5d7ee5d5-b54e-4f83-9fd5-53f43f80589a)

- To add and list groups, run these commands:

![image](https://github.com/user-attachments/assets/5e03f89f-0ad7-4ae3-8f16-ed176829ce80)

- To manage membership and assignments, run these commands: 

![image](https://github.com/user-attachments/assets/477fd6f8-9742-41aa-a689-47b0c9240a3f)

- To finish setting up an admin user, run these commands:

![image](https://github.com/user-attachments/assets/b21a1696-fa6d-489d-9c6a-cf72a3c252db)

- My openstack still has no domain, so in theory, that is how you would do it. In addition, you would login to the domain admin account and download its RC file for authentication.

### Tutorial 7

- Unfortunately, even after restarting the microstack service, I am still unable to have a domain login?

![image](https://github.com/user-attachments/assets/4a8a3936-da67-48b2-91c2-0e8c828ee6fc)

- Managing Global Resources, run this command: ```microstack.openstack openstack image list```

![image](https://github.com/user-attachments/assets/3f1cdf89-e0b9-45ab-9d84-d23896803563)

- This command would show less if I could be logged in under "mydomain", but despite showing the domain in the CLI, I cannot login to it. 

- Creating a keypair through CLI uses this command: ```microstack.openstack keypair create --private-key ./mykeypair.pem --type ssh mykeypair```

- This did not work on my system, so I will do it through the dashboard

- Navigate to Project → Compute → Key Pairs and click the Create Key Pair button on the right

![image](https://github.com/user-attachments/assets/30731781-7f72-41a2-80a6-bdfa9e2c8310)

### Tutorial 8

- This tutorial also requires we login as our domain user... I'll finish this lab when I can figure out how to get it working.

## Update 11/6/24 @ 1:07AM

- I have been working on this since 9:30PM, Erik graciously gave me the fix for the Domain not appearing. By going to ```/var/snap/microstack/common/etc/horizon/local_settings.d/``` and modifying the ```_05_snap_tweaks.py``` to add this line: ```OPENSTACK_KEYSTONE_MULTIDOMAIN_SUPPORT = True```. Originally doing this bricked my entire OpenStack install even with a reversion showing this:

![image](https://github.com/user-attachments/assets/a96c9d1f-a784-40e9-ad31-be52ad134f83)

- So, I have had to completely restart my OpenStack for the 3rd time at the current moment. I will now continue from the Domains Tutorial on my own until I reach where I left off and edit the documentation above.

- Edit 2: Nevermind, even adding that in doesnt add the "Domains" in the dashboard. I really don't know what to do







