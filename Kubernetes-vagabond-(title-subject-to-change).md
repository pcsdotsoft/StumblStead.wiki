Welcome to the StumblStead wiki!

A Basic Kubernetes Setup Experiment

Setup VirtualBox VM with Vagrant

On VirtualBox 

*  Tools -> Network Manager

* * Host only Networks Create
* * * KubeHostNet Ip range 192.168.56.1 192.168.56.254

* * NAT Networks Create
* * * KubeNAT IP range in 10.x.x.x network

Virtual Box Network concept thing
* I just re-worded some terms
* * Host : LaptopHost
* * Guest : GuestVMs

* * Default network is NAT and assigns 10.0.2.15 IP for all GuestVMs. The purpose of NAT is outbound traffic.

* * NATNetwork means, The whole VM cluster has a internal NAT, so DHCP is enough to assign all IPs internally and these GuestVMs can connect each other. They can connect because of this internal NAT router, hence named NATNetwork. These IPs are assigned from KubeNAT pool that was created above.

* * Host-ony Network means, LaptopHost only, so the Laptop commands can access "all" those new GuestVMs. These IPs are derived from KubeHostNet pool

Vagrantfile with basic DHCP usage

```
Vagrant.configure("2") do |config|
        config.vm.define "kcube-cplane-0" do |cplane|
          cplane.vm.box = "ubuntu/focal64"
          cplane.vm.hostname = "kcube-cplane-0"
          cplane.vm.network "private_network", :type => 'dhcp'
          cplane.vm.network "private_network", :type => 'dhcp'
          cplane.vm.network "forwarded_port", guest: 6443, host: 6443

          cplane.customize ["modifyvm", :id, "--cpus", 2, "--nictype1", "virtio"]
          cplane.customize ["modifyvm", :id, "--nic2", "natnetwork"]
          cplane.customize ["modifyvm", :id, "--nat-network2", "KubeNAT"]
          cplane.memory = 2048
        end
end
```

Clone above Vagrantfile for worker nodes also