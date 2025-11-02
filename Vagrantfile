# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/focal64" 
  config.vm.define "master-node" do |master|
    master.vm.hostname = "master-node"
    master.vm.network "private_network", ip: "192.168.200.10"
    master.vm.provider "virtualbox" do |vb|
      vb.name = "VM-Master-Node"
      vb.memory = "2048"
    end
  end 


  # NO 1
  config.vm.define "no1" do |no1|
    no1.vm.hostname = "no1"
    no1.vm.network "private_network", ip: "192.168.200.11"
    no1.vm.provider "virtualbox" do |vb|
      vb.name = "VM-Node-01"
      vb.memory = "2048"
    end
  end 

  # NO 2
  config.vm.define "no2" do |no2|
    no2.vm.hostname = "no2"
    no2.vm.network "private_network", ip: "192.168.200.12"
    no2.vm.provider "virtualbox" do |vb|
      vb.name = "VM-Node-02"
      vb.memory = "2048"
    end
  end 

end 