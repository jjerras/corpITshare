# Uppgift 2 – Automatisering av VMs med Vagrant

## Virtual Machine and server setup – Infrastructure as Code

### Skapa virtuella maskiner med Vagrant

I Uppgift 1 märkte vi att manuell installation, kloning och nätverkskonfiguration tar tid och lätt kan leda till mänskliga misstag. För att lösa detta inför vi **Infrastructure as Code (IaC)** med hjälp av [HashiCorp Vagrant](https://hashicorp.com).

* Installationsanvisningar finns i [Vagrants officiella dokumentation](https://hashicorp.com).

![validate vagrant](images/Vagrant_validate.png)

* Jag skapar mappen `01_vagrant` i mitt repository och lägger till filen `Vagrantfile`.

```ruby
# 01_vagrant/Vagrantfile
# Lista över maskinerna i corpITshare-klustret (egna IP-adresser så de inte krockar med Uppgift 1)

VMS = [
  { name: "corpIT-nfs-server",  ip: "192.168.56.20" },
  { name: "corpIT-nfs-client1", ip: "192.168.56.21" },
  { name: "corpIT-nfs-client2", ip: "192.168.56.22" }
]

Vagrant.configure("2") do |config|
  # Officiell Oracle Linux 10 (x86_64) direkt från Oracle
  config.vm.box = "oraclelinux/10"
  config.vm.box_url = "https://github.io"

  # Stäng av synkad mapp för snabbare uppstart utan VirtualBox Guest Additions-strul
  config.vm.synced_folder ".", "/vagrant", disabled: true

  # Generella hårdvaruinställningar i VirtualBox
  config.vm.provider "virtualbox" do |vb|
    vb.memory = 1024
    vb.cpus = 1
  end

  # Skapa upp server och klienter dynamiskt via en loop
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

**Motivering av tekniska val i `Vagrantfile`:**
* **Loop (`VMS.each`):** Istället för att upprepa samma kodblock tre gånger definierar vi maskinerna i en lista. Det följer principen *DRY (Don't Repeat Yourself)* och gör det trivialt att skala upp till fler klienter i framtiden.

* **`synced_folder` avstängt:** Oracle Linux-boxar saknar ibland förinstallerade Guest Additions. Genom att stänga av Vagrants standarddelning slipper vi felmeddelanden vid uppstart och håller miljön ren.

* **`--nictype2 virtio`:** Använder paravirtualiserade nätverkskort för bättre nätverksprestanda och stabilitet mellan gästmaskinerna.

---

### Starta och hantera miljön

Från mappen `01_vagrant/` startar jag samtliga tre maskiner med ett enda kommando:

```powershell
vagrant up
```

![Starting Vagrant](images/Vagrant_up.png)

Maskinerna skapas nu automatiskt och dyker upp i VirtualBox:

![Vagrant_Virtual box](images/Vagrant_VMs.png)

Jag verifierar att samtliga noder är igång med `vagrant status`:

```powershell
vagrant status
```

![vagrant status](images/Vagrant_machines.png)

Vagrant genererar automatiskt en unik privat SSH-nyckel för varje maskin under `.vagrant/machines/<maskin>/virtualbox/private_key` (vilken vi exkluderar från Git via `.gitignore`). 

För att inspektera exakt vilken port och nyckel som används kör jag:

```powershell
vagrant ssh-config
```

![SSH-config](images/Vagrant_ssh_config.png)

För att logga in på en specifik maskin kör jag:

```bash
vagrant ssh corpIT-nfs-server
```