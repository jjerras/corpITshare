# Uppgift 1 - VirtualBox

## Virtual Machine and server setup

### Skapa virituell maskin med VirtualBox

- Jag använder programmet Oracle VirtualBox för att sätta upp en ny virituell maskin av Oracle Linux 10.2 (RHEL).
![virtualbox version](images/Virtualbox_version.png)

- Iso-fil finns för nedladdning här: https://yum.oracle.com/oracle-linux-isos.html#content-1

- Jag ger den följande egenskaper:

```text
Hårdvara: 
- 1 CPU 
- 1024 MB (1 GB) RAM
- 10–15 GB hårddisk
```

Ett alternativt arbetssätt hade varit att klona en befintlig VM och utgå från denna. Jag väljer dock att installera en ny Linux 10.2 VM då jag vill vara säker på att jag utgår från en "ren" och ny maskin.

### Klona virituell maskin med VBoxManage

Efter att jag har skapat min första virtuella maskin så klonar jag den till två nya "VM" genom att använda VBoxManage i Powershell ("vbox" är mitt alias för VBoxManage).

Jag använder följande kommandon i Powershell för att klona min VM:

```powershell
vbox clonevm "nfs-client1" --name "nfs-server" --register
vbox clonevm "nfs-client1" --name "nfs-client2" --register
```

### Konfiguration av IP-adress och nätverksinställningar

Jag använder följande kommandon i Powershell för att säkerställa att mina olika VM har olika <strong>MAC-adresser</strong> och aktiverar <strong>Adapter 2</strong> som Host-Only på alla tre.

```powershell
vbox modifyvm "nfs-server" --macaddress1 auto --macaddress2 auto
vbox modifyvm "nfs-client2" --macaddress1 auto --macaddress2 auto

vbox modifyvm "nfs-client1" --nic2 hostonly --hostonlyadapter2 "VirtualBox Host-Only Ethernet Adapter"
vbox modifyvm "nfs-server"  --nic2 hostonly --hostonlyadapter2 "VirtualBox Host-Only Ethernet Adapter"
vbox modifyvm "nfs-client2" --nic2 hostonly --hostonlyadapter2 "VirtualBox Host-Only Ethernet Adapter"
```

Ett alternativ väg hade varit att klona mina VM med tillägget:

```powershell
--options=generateallmacs
```

Detta hade gett mina VMs unika MAC-adresser direkt.<br>
Jag visar mina nuvarande VMs med:

```powershell
vbox list vms
```

![list vms](images/vbox_list_vms.png)

Jag sätter IP-adress och kollar SSH. Jag gör detta i det grafiska gränsnittet i var och en av mina tre VMs.

```powershell
sudo nmcli con add type ethernet con-name hostonly ifname enp0s8 ipv4.addresses 192.168.56.12/24 ipv4.method manual
sudo nmcli con up hostonly
sudo systemctl enable --now sshd
```

Jag ger de tre maskinerna olika fasta ip-adresser genom att variera slutet av ip-adressen: 192.168.56.xx/24.

```powershell
Server: 192.168.56.10/24
Klient 1: 192.168.56.11/24
Klient 2: 192.168.56.12/24
```

Jag kan nu komma in i de tre maskinerna via SSH.

```bash
ssh <användarnamn>@192.168.56.xx
```

### Konfiguration NFS-server

Jag börjar med att installera verktyget nfs-utils:

```bash
sudo dnf install nfs-utils -y
```

Jag skapar en grupp och ger gruppen behörighet till den delade mappen:

```bash
sudo groupadd -g 2000 corpit
sudo usermod -aG corpit $USER

sudo mkdir -p /srv/nfs/corpITshare
sudo chown -R nobody:2000 /srv/nfs/corpITshare
sudo chmod 2777 /srv/nfs/corpITshare
```

*(Siffran 2 i 2777 aktiverar setgid, vilket tvingar alla nya filer/mappar som skapas inuti /srv/nfs/corpITshare att automatiskt få grupp 2000 istället för användarens privata grupp).*
<br>
<br>

Jag konfigurerar utdelningen av den delade mappen genom att redigera <strong>/etc/exports</strong>. Antingen gör man detta i en text-redigerare eller genom att använda kommandot:

```bash
echo "/srv/nfs/corpIT_share 192.168.56.0/24(rw,sync,no_subtree_check)" | sudo tee -a /etc/exports
```

Jag ändrar brandväggsinställningarna för att öppna upp tjänsten och göra den tillgänglig:

```bash
sudo exportfs -ra
sudo systemctl enable --now nfs-server
sudo firewall-cmd --permanent --add-service=nfs
sudo firewall-cmd --permanent --add-service=mountd
sudo firewall-cmd --permanent --add-service=rpc-bind
sudo firewall-cmd --reload
```

Slutligen verifierar jag att mappen delas och att tjänsten är igång:

```bash
sudo exportfs -v
systemctl status nfs-server --no-pager
```

### Konfiguration av klienter

Jag börjar med att installera verktyget nfs-utils:

```bash
sudo dnf install nfs-utils -y
```

Jag skapar den delade mappen (monteringspunkten) och monterar den (en symlink skapas):

```bash
sudo mkdir -p /mnt/corpITshare
sudo mount 192.168.56.10:/srv/nfs/corpITshare /mnt/corpITshare
```

Jag gör monteringen permanet i <strong>/etc/fstab</strong>:

```bash
echo "192.168.56.10:/srv/nfs/corpITshare  /mnt/corpITshare  nfs  defaults  0  0" | sudo tee -a /etc/fstab
sudo mount -a
```

Jag ser till att klienterna har rätt grupp och behörigheter:

```bash
sudo groupadd -g 2000 corpit
sudo usermod -aG corpit $USER
```
