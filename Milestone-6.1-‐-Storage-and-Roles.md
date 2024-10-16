### Creating NFS (Network File Shares)

- This was relatively easy, to link VCenter to a network file share, follow through these menus.

![image](https://github.com/user-attachments/assets/ea6d6475-4b36-4d1d-ad1e-df92580dd10f)

![image](https://github.com/user-attachments/assets/6330bfdd-9320-44e1-9b6a-65b927f377c9)

![image](https://github.com/user-attachments/assets/4f5827f2-bb03-4b05-9927-d3efe5d92822)

![image](https://github.com/user-attachments/assets/c5fe352e-e7b0-4adc-8810-1ff10ef1abaf)

![image](https://github.com/user-attachments/assets/c5da8318-4be7-4a88-a24c-97574a695aad)

![image](https://github.com/user-attachments/assets/28d96b11-d471-4438-9f0c-7a8a2a40702c)

![image](https://github.com/user-attachments/assets/bb3b88c5-0d47-4b41-b97a-fab095d28fac)

### Permissions in VCenter

- This is also relatively straightforward, once you create groups in your windows AD (or VCenter if you dont have it connected to a domain) you can then use those groups, and apply permissions to them for specific items in VCenter. I will show you how to apply permissions to a VM or Folder, then how to modify permissions on some groups. 

- Follow these screenshots to modify permissions on items.

![image](https://github.com/user-attachments/assets/14dc4a77-7529-416c-b940-944dc506927f)

![image](https://github.com/user-attachments/assets/979ed397-e9f3-42bf-bca3-f35098db7447)

- That is how you apply permissions to an item, now to modify permissions, this will include cloning a VCenter permission preset and modifying that clone

![image](https://github.com/user-attachments/assets/34f41c33-70b2-42df-bf10-60c4118136c4)

![image](https://github.com/user-attachments/assets/a9cbb255-64f9-46e9-8f91-875a0485a526)

![image](https://github.com/user-attachments/assets/47594696-ad94-49e4-8175-97eb89fddd53)

![image](https://github.com/user-attachments/assets/1d4a289b-7c91-44bb-9a8d-54020f54e2e8)

![image](https://github.com/user-attachments/assets/233f3588-82be-4b3f-a48f-66ec87c21f4a)

- The image above shows me taking away the permission to turn off and on VMs in vcenter.

