# Uppgift 2 - Vagrant

## Virtual Machine and server setup - Infrastructure as code

### Skapa virtuell maskin med Vagrant

- För information och nedladdning av Vagrant följ denna länk:
https://developer.hashicorp.com/vagrant/docs/installation

![validate vagrant](images/Vagrant_validate.png)<br>

- Jag skapar en mapp i mitt repository som jag kallar **01_vagrant** och inuti denna skapar jag filen **Vagrantfile**.

- Jag lägger till följande instruktioner/inställningar i /corpITshare/01_vagrant/**Vagrantfile**:
<br> *(# markerar mina kommentarer)*
```
# Lista över maskinerna i corpITshare-klustret (egna IP-adresser så de inte krockar med Uppgift 1)
VMS = [
  { name: "corpIT-nfs-server",  ip: "192.168.56.20" },
  { name: "corpIT-nfs-client1", ip: "192.168.56.21" },
  { name: "corpIT-nfs-client2", ip: "192.168.56.22" }
]

Vagrant.configure("2") do |config|
  # Officiell Oracle Linux 10 (x86_64 för Windows/Intel/AMD) direkt från Oracle
  config.vm.box = "oraclelinux/10"
  config.vm.box_url = "https://github.io

  # Stäng av synkad mapp för snabbare uppstart utan Guest Additions-strul
  config.vm.synced_folder ".", "/vagrant", disabled: true

  # Generella hårdvaruinställningar i VirtualBox
  config.vm.provider "virtualbox" do |vb|
    vb.memory = 1024
    vb.cpus = 1
  end

  # Skapa upp server och klienter dynamiskt via loop
  VMS.each do |machine|
    config.vm.define machine[:name] do |node|
      node.vm.hostname = machine[:name]
      node.vm.network "private_network", ip: machine[:ip]

      node.vm.provider "virtualbox" do |vb|
        vb.name = machine[:name]
        vb.customize ["modifyvm", :id, "--nictype2", "virtio"]
      end
    end
  end
end
```

Jag är nu redo att skapa mina nya virtuella maskiner med Vagrant enligt instruktionerna/konfigurationen i min Vagrantfile.

```
vagrant up
````

![Starting Vagrant](images/Vagrant_up.png)

Jag har nu skapat mina virtuella maskiner med Vagrant och kan se dom i min VirtualBox.

![Vagrant_Virtual box](images/Vagrant_VMs.png)


Jag kan se och undersöka statusen på mina virtuella maskiner som jag skapat med Vagrant genom:

```powershell
vagrant status
```

![vagrant status](images/Vagrant_machines.png)

Vagrant har nu automatiskt skapat användaren *vagrant* samt privata SHH-nycklar.  <br>
*SSH-nycklarna finns här:<br>
.vagrant/machines/<maskin>/virtualbox/private_key*<br>
Jag kan använda följande kommando (i Vagrant-mappen) för att få mer information om respektive SSH-anslutning:

```powershell
vagrant ssh-config
```

![SSH-config](images/Vagrant_ssh_config.png)

Jag kan gå in på respektive VM genom att stå i min Vagrant-mapp *(~/corpITshare/01_Vagrant/)* och där använda SSH.
Exemplevis:

```bash
vagrant ssh corpIT-nfs-server
```