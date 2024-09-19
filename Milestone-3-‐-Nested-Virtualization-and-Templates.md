### Making Nested ESXi Hosts

- I downloaded the .ova file onto my xubuntu-mgmt VM, and then logged into VCenter to follow these install steps:

![image](https://github.com/user-attachments/assets/e1fc4ecc-4596-4d83-ba84-b37ce136f367)

![image](https://github.com/user-attachments/assets/aaeb33cf-f45a-4a58-8e28-fe6c5b4f97be)

![image](https://github.com/user-attachments/assets/ae21c051-3e71-45ec-b95b-ea02ded33cdd)

![image](https://github.com/user-attachments/assets/cb440c71-5655-4b45-97ce-99479e397cb1)

![image](https://github.com/user-attachments/assets/8b6e7ff3-75fe-4190-9634-a750c568122f)

![image](https://github.com/user-attachments/assets/2a5bc2fc-b2cd-40d2-b58b-b82636f494cd)

![image](https://github.com/user-attachments/assets/85a59a4c-b192-4090-a90b-dd63554c10cf)

![image](https://github.com/user-attachments/assets/ecc410fa-ce2e-4c45-9693-ed278064afac)

![image](https://github.com/user-attachments/assets/2af36884-fb28-4022-bc4b-e059886f6def)

![image](https://github.com/user-attachments/assets/da09f970-36dd-44c5-a5ef-49af386c5357)

![image](https://github.com/user-attachments/assets/6881438b-bd1c-4a9d-a59d-bec959bf0f6c)

- Once through that process, click finish.
- This process is to be repeated 3 times.

### Configuring DNS

- Create 3 A records with associated PTR records for each nested ESXi hosts

![image](https://github.com/user-attachments/assets/687de046-943e-4822-9403-5ae2d86b1dc2)

![image](https://github.com/user-attachments/assets/d67fed83-c0f8-4ed8-b41b-77a4df20b520)

### Creating Templates

- Go through the steps to create a VM normally like we did in milestone 1, once you have completed making the VM, turn it off and follow these steps:
- Click "Convert to Template"

![image](https://github.com/user-attachments/assets/20603819-9d6c-4dce-b925-5c2e371abb40)

- Confirm and click Yes

![image](https://github.com/user-attachments/assets/a25d69fc-767b-4814-b2bb-fcbe439ed182)

- Then use the template to clone a new VM

![image](https://github.com/user-attachments/assets/06dd7bef-7934-4454-8d73-47ff74787c5f)

![image](https://github.com/user-attachments/assets/c266ac86-24c6-4124-9e4c-e680a03f8aea)

![image](https://github.com/user-attachments/assets/11fbd15f-85bf-4625-889a-bd5d19e34e4c)

![image](https://github.com/user-attachments/assets/1b8d49f1-5899-4745-80d6-916202d23f01)

![image](https://github.com/user-attachments/assets/ec99cde7-e5a9-407e-a549-70af817c18ec)

![image](https://github.com/user-attachments/assets/08bbe488-1015-4a43-aa4a-8a781810ab6e)

- Then click finish
- Then find the VM that we called "ub-clone", and turn it on

![image](https://github.com/user-attachments/assets/460c4a53-6ccd-4402-992c-d4a7c4418374)





