# Milestone 8 OpenStack Deploy

### Getting OpenStack Installed

- To install OpenStack, follow these commands:

```
sudo snap install microstack --devmode --beta
```
```
sudo microstack init --auto --control
```
```
sudo snap get microstack config.credentials.keystone-password
```
- This one above should give you the password to the openstack panel
```
microstack launch cirros --name test
```
```
sudo ssh -i /home/mark/snap/microstack/common/.ssh/id_microstack cirros@10.20.20.213
```
- Once logged into cirros, it should look like this:

![image](https://github.com/user-attachments/assets/1dad50ee-2824-4943-a873-1a6e7c095dc9)

- And the web panel for OpenStack should look like this:

![image](https://github.com/user-attachments/assets/d8a07f88-46f5-401c-af1d-b137c8f4936a)

