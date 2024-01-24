Welcome to the home-lab-automation wiki!

Using vagrant and ansible to create the automation of VM provisioning for home lab.

# Lab Setup

Use vagrant to create 3 VMs

The Controller VM: 
* To control other targets VMs and automates tasks using Ansible
* Ansible will be installed on the Controller VM.


Target 1 and Target 2 VMs: 
* These are the target VMs; we'd use the Controller VM to automate tasks in these target VMS.