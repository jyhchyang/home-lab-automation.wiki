Welcome to the home-lab-automation wiki!

Using vagrant and ansible to create the automation of VM provisioning for home lab.

# Lab Setup

Use vagrant to create 3 VMs

The Controller VM: 
* To control other targets VMs and automates tasks using Ansible

Target 1 and Target 2 VMs: 
* These are the target VMs.

Step 1: Using Vagrant to create the VMs
Vagrantfile:
```
NUM_NODES = 2
NUM_CONTROLLER_NODE = 1
IP_NTW = "192.168.1."
CONTROLLER_IP_START = 124
NODE_IP_START = 128

Vagrant.configure("2") do |config|
    config.vm.box = "ubuntu/jammy64"

    (1..NUM_NODES).each do |i|
        config.vm.define "target0#{i}" do |node|
            node.vm.provider "hyper-v" do |vb|
                vb.name = "target0#{i}"
                vb.memory = 2048
                vb.cpus = 2
            end

            node.vm.hostname = "target0#{i}"
            node.vm.network "private_network", ip: IP_NTW + "#{NODE_IP_START + i}"
            node.vm.network "forwarded_port", guest: 22, host: "#{2720 + i}"
        end

end
```
where 
* **NUM_NODES**: Number of nodes(target VMs) to create.
* **NUM_CONTROLLER_NODE**: Number of Controller nodes.
* **IP_NTW**: Network range the VMs to belong to, e.g.  192.168.1.{any_number}
* **CONTROLLER_IP_START**: We specified the start number where the controller would be assigned to in the network, so our controller will start from 192.168.1.125, and the NODE_IP_START will be starting from 128, that's 192.168.1.128.
* _vagrant.configure("2")_ specifies the configuration version
* foreach loop to loop from _1..NUM_NODES_, and for each loop instance, we define the config for each target. Our counter variable is _i_.
* define the name of the box _config.vm.define "target0#{i}" do |node|_, in it, we set a provider of (Virtualbox|Hyper-V), Vagrant will use provider to set up the box then gave the box a name, set the memory to use, also the number of CPUs.
* node.vm.hostname = "target0#{i}" set the hostname, so the first target will be target01 and the second target02.
* private network(Host Only) _node.vm.network "private_network"_, ip: _IP_NTW + "#{NODE_IP_START + i}"_, also set the IP, it uses the IP_NTW and adds the NODE_IP_START variable and the current loop, _i_.
* _node.vm.network "forwarded_port", guest: 22, host: "#{2720 + i}"_ defines a port forwarding, which is used to handle SSH connection; SSH connection uses the port 22 on all systems, so whenever the host receives a request on port 2720, it's routed to the VM on port 22(SSH), that's basically what port forwarding does, it forwards ports on the host to the VM in this case, using this you can SSH from your PC into the VMs.

By default, all boxes in Vagrant use Adapter 1, which is the NAT; using NAT, the VMs can get their internet connections from the host, but your VMs can't communicate with each other.
In Vagrant, a private network is the same as a Host-Only network; a Host-Only network allows VMs on the same network to communicate with each other but can't communicate outside the network.
So combining NAT and a Host-Only network means our VMs can communicate with each other (since they're on the same network); also, they can get Internet Connectivity from the host using the NAT.


