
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

```
# -*- mode: ruby -*-
# vi: set ft=ruby :


Vagrant.configure(2) do |config|
  config.vm.define "lab01" 
  config.vm.box = "jacqinthebox/windowsserver2016"
  config.vm.hostname = "lab01"
  config.vm.network :forwarded_port, guest: 3389, host: 33990, id: "rdp", auto_correct: true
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
