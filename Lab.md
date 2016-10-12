
## Installeer Virtualbox

[Virtualbox](https://www.virtualbox.org/wiki/Downloads)
Voeg c:\program files\oracle\virtualbox to aan je pad


## Installeer Vagrant

[Vagrant](https://www.vagrantup.com/downloads.html)
Voeg c:\hashicorp\vagrant\bin toe aan je pad


## Maak een folderstructuur voor Vagrant 

MacOS of Linux:
```bash
mkdir -p ~/vagrant && mkdir ~/vagrant/{lab01,lab02,lab03}
```

Powershell:
```
mkdir ~\vagrant
mkdir ~\vagrant\lab01
mkdir ~\vagrant\lab02
mkdir ~\vagrant\lab03
```

## Initialize lab01

```
cd ~\vagrant\lab01
vagrant init jacqinthebox/windowsserver2016
```

## Edit de Vagrantfile

### Vagrantfile voor Windows Server 2016 TP5 met GUI
```
# -*- mode: ruby -*-
# vi: set ft=ruby :


Vagrant.configure(2) do |config|
  config.vm.define "lab01" 
  config.vm.box = "jacqinthebox/windowsserver2016"
  config.vm.hostname = "lab01"
  config.vm.network :forwarded_port, guest: 3389, host: 33991, id: "rdp", auto_correct: true
  config.vm.network "private_network", ip: "192.168.56.10"
end
```

### Vagrantfile voor Windows Server 2016 TP5 core

```
# -*- mode: ruby -*-
# vi: set ft=ruby :


Vagrant.configure(2) do |config|
  config.vm.define "lab02" 
  config.vm.box = "jacqinthebox/windowsserver2016core5"
  config.vm.hostname = "lab02"
  config.vm.network :forwarded_port, guest: 3389, host: 33992, id: "rdp", auto_correct: true
  config.vm.network "private_network", ip: "192.168.56.20"
end
```

Bewaar de veranderingen.

## Start de Vagrant box

```
vagrant up
```

## Login
```
vagrant rdp
Username vagrant, password vagrant
```

## Stop

```
vagrant halt
```

## Verwijder

```
vagrant destroy
```

## Pingcheck

Kijk of de 2 servers elkaar kunnen pingen.
```
netsh advfirewall set allprofiles state off
ping 192.168.56.10
```

## Remoting vanaf je laptop

```
#uitvoeren op je laptop en op de server 
Enable-PSRemoting -SkipNetworkProfileCheck -Force

#op je laptop alle vm's als trusted hosts configureren:
Set-Item "wsman:\localhost\client\trustedhosts" -Value "*" 
```

# Vagrant multimachine example

```Ruby
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure(2) do |config|

  config.vm.define "lab01" do |lab01_config|
    lab01_config.vm.box = "jacqinthebox/windowsserver2016core"
    lab01_config.vm.hostname = "lab01"
    lab01_config.vm.network :forwarded_port, guest: 3389, host: 33991, id: "rdp", auto_correct: true
    lab01_config.vm.network "private_network", ip: "192.168.56.10"

    lab01_config.vm.provider "virtualbox" do |v|
      v.linked_clone = true
    end
  end

  config.vm.define "lab02" do |lab02_config|
    lab02_config.vm.box = "jacqinthebox/windowsserver2016"
    lab02_config.vm.hostname = "lab02"
    lab02_config.vm.network :forwarded_port, guest: 3389, host: 33992, id: "rdp", auto_correct: true
    lab02_config.vm.network "private_network", ip: "192.168.56.20"
    
    lab02_config.vm.provider "virtualbox" do |v| 
         v.linked_clone = true   
    end
   end

  config.vm.define "chefserver" do |chefserver_config|
    chefserver_config.vm.box = "bento/ubuntu-14.04"
    chefserver_config.vm.hostname = "chefserver"
    chefserver_config.vm.network "private_network", ip: "192.168.56.2"
    chefserver_config.vm.provider "virtualbox" do |v| 
         v.linked_clone = true
         v.memory = 4096
         v.cpus = 2
    end
     chefserver_config.vm.provision "shell", inline: <<-SHELL
     sudo apt-get update && sudo apt-get upgrade -y
     apt-get install -y screenfetch wget git curlsudo 
     SHELL
   end
end

```

