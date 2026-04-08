# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-24.04"

  config.vm.define "manager" do |manager|
    manager.vm.hostname = "manager"
    manager.vm.network "private_network", ip: "192.168.58.20"
    manager.vm.synced_folder "./", "/home/vagrant"
  end
  
  config.vm.define "consul_server" do |node|
    node.vm.hostname = "consul-server"
    node.vm.network "private_network", ip: "192.168.58.21"
    
    node.vm.network "forwarded_port", guest: 8500, host: 8500, auto_correct: true
  end

  config.vm.define "api" do |node|
    node.vm.hostname = "api"
    node.vm.network "private_network", ip: "192.168.58.22"

    node.vm.network "forwarded_port", guest: 8082, host: 8082, auto_correct: true
  end

  config.vm.define "db" do |node|
    node.vm.hostname = "db"
    node.vm.network "private_network", ip: "192.168.58.23"
  end
end