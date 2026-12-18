# Uppgift 1 – NFS-server och Linuxklienter i VirtualBox

## Virtual Machine and server setup

### Skapa virtuell maskin med VirtualBox

* Jag använder programmet [Oracle VirtualBox](https://virtualbox.org) för att sätta upp en ny virtuell maskin med **Oracle Linux 10 (RHEL-baserad)**.
  
  ![virtualbox version](images/Virtualbox_version.png)

* ISO-filen hämtas från [Oracle Linux ISO-arkiv](https://oracle.com).

* Jag tilldelar den virtuella maskinen följande hårdvaruresurser:

```text
Hårdvara: 
- 1 CPU 
- 1024 MB (1 GB) RAM
- 10–15 GB dynamiskt allokerad hårddisk
```

**Motivering av val:** Eftersom maskinerna endast ska agera som lätta filservrar och CLI-klienter utan tung grafisk miljö räcker 1 CPU och 1 GB RAM gott och väl, vilket sparar resurser på värddatorn (host). Jag valde att göra en nyinstallation från grunden istället för att utgå från en gammal VM för att garantera en ren utgångspunkt utan gamla konfigurationer.

---

### Klona virtuell maskin med VBoxManage

Efter att jag har installerat min första virtuella maskin (`nfs-client1`) klonar jag den till två nya maskiner via `VBoxManage` i PowerShell (`vbox` är mitt lokala alias för `VBoxManage`).

```powershell
vbox clonevm "nfs-client1" --name "nfs-server" --register
vbox clonevm "nfs-client1" --name "nfs-client2" --register
```

> **För- och nackdelar med kloning:** Kloning sparar enormt mycket tid jämfört med tre separata ISO-installationer. Nackdelen är att klonade maskiner kan ärva identiska nätverksinställningar (MAC-adresser) och maskin-ID:n, vilket måste åtgärdas direkt för att undvika nätverkskonflikter. Detta ska dock inte vara fallet i Virtual Box. Skulle MAC-adresserna trots allt vara samma så använd följande kommando:

```powershell
# Generera nya unika MAC-adresser för de klonade maskinerna
vbox modifyvm "nfs-server" --macaddress1 auto --macaddress2 auto
vbox modifyvm "nfs-client2" --macaddress1 auto --macaddress2 auto
```

---

### Konfiguration av IP-adress och nätverksinställningar

För att maskinerna ska kunna nå internet (NAT på Adapter 1) och samtidigt kommunicera säkert med varandra på ett isolerat internt nätverk (Host-Only på Adapter 2) kör jag följande kommandon i PowerShell:

```powershell
# Aktivera Adapter 2 som Host-Only på samtliga maskiner
vbox modifyvm "nfs-client1" --nic2 hostonly --hostonlyadapter2 "VirtualBox Host-Only Ethernet Adapter"
vbox modifyvm "nfs-server"  --nic2 hostonly --hostonlyadapter2 "VirtualBox Host-Only Ethernet Adapter"
vbox modifyvm "nfs-client2" --nic2 hostonly --hostonlyadapter2 "VirtualBox Host-Only Ethernet Adapter"
```

Jag kontrollerar att alla tre maskiner är registrerade:

```powershell
vbox list vms
```

![list vms](images/vbox_list_vms.png)

Jag använder följande kommando för att bl.a. se vilka porta och ip-adresser som jag använder:

```powershell
vagrant ssh config
```
![alt text](images/vagrant_ssh_config2.png)


Därefter loggar jag in på respektive VM och konfigurerar statiska IP-adresser på det interna nätverkskortet (`enp0s8`) med `nmcli` samt aktiverar SSH:

```bash
# Exempel för klient 2 (byt ut IP-adressen för server och klient 1)
sudo nmcli con add type ethernet con-name hostonly ifname enp0s8 ipv4.addresses 192.168.56.12/24 ipv4.method manual
sudo nmcli con up hostonly
sudo systemctl enable --now sshd
```

**Nätverksplan:**

| Maskin | Roll | IP-adress (Host-Only) |
| :--- | :--- | :--- |
| `nfs-server` | NFS-server | `192.168.56.10/24` |
| `nfs-client1` | Linuxklient 1 | `192.168.56.11/24` |
| `nfs-client2` | Linuxklient 2 | `192.168.56.12/24` |

Jag kan nu administrera samtliga servrar smidigt via SSH från min värddator:

```bash
ssh <användarnamn>@192.168.56.10
```

---

### Konfiguration av NFS-server

På `nfs-server` installerar jag `nfs-utils`:

```bash
sudo dnf install nfs-utils -y
```

För att alla på CorpIT ska kunna samarbeta i mappen utan rättighetsproblem skapar jag en gemensam grupp (`corpit` med fast GID `2000`) och konfigurerar den delade katalogen:

```bash
sudo groupadd -g 2000 corpit
sudo usermod -aG corpit "$USER"

sudo mkdir -p /srv/nfs/corpITshare
sudo chown -R nobody:2000 /srv/nfs/corpITshare
sudo chmod 2777 /srv/nfs/corpITshare
```

**Motivering av rättigheter och säkerhetsbrist:** 
* Siffran **2** i `2777` aktiverar **setgid**-biten. Det tvingar alla nya filer och undermappar som skapas i `/srv/nfs/corpITshare` att automatiskt ärva gruppägarskapet `2000` (`corpit`) istället för skaparens primära grupp.
* **Identifierad brist:** Rättigheten `777` innebär att *alla* användare på systemet (även de utanför gruppen `corpit`) kan läsa, skriva och radera filer. I en skarp produktionsmiljö bör detta skärpas till `2770` så att endast medlemmar i `corpit` har åtkomst.

Nästa steg är att definiera utdelningen i `/etc/exports`:

```bash
echo "/srv/nfs/corpITshare 192.168.56.0/24(rw,sync,no_subtree_check)" | sudo tee -a /etc/exports
```

* `rw`: Ger klienterna läs- och skrivrättigheter.
* `sync`: Säkerställer att servern skriver ändringar till disk innan den bekräftar till klienten (minskar risken för dataförlust vid strömavbrott).
* `no_subtree_check`: Förbättrar prestanda och stabilitet när hela filsystemet/katalogen delas ut.

Jag läser in konfigurationen, startar tjänsten och öppnar nödvändiga portar i brandväggen (`firewalld`):

```bash
sudo exportfs -ra
sudo systemctl enable --now nfs-server
sudo firewall-cmd --permanent --add-service=nfs
sudo firewall-cmd --permanent --add-service=mountd
sudo firewall-cmd --permanent --add-service=rpc-bind
sudo firewall-cmd --reload
```

Slutligen verifierar jag att mappen exporteras och att tjänsten körs:

```bash
sudo exportfs -v
systemctl status nfs-server --no-pager
```

---

### Konfiguration av Linuxklienter

På både `nfs-client1` och `nfs-client2` utför jag följande steg:

```bash
# 1. Installera NFS-klientverktyg
sudo dnf install nfs-utils -y

# 2. Skapa en matchande grupp (viktigt att GID 2000 är identiskt på alla maskiner!)
sudo groupadd -g 2000 corpit
sudo usermod -aG corpit "$USER"

# 3. Skapa lokal monteringspunkt och montera utdelningen manuellt
sudo mkdir -p /mnt/corpITshare
sudo mount 192.168.56.10:/srv/nfs/corpITshare /mnt/corpITshare

# 4. Gör monteringen permanent över omstarter via /etc/fstab
echo "192.168.56.10:/srv/nfs/corpITshare  /mnt/corpITshare  nfs  defaults  0  0" | sudo tee -a /etc/fstab
sudo mount -a
```

---

### Verifiering av fildelning och synkronisering

För att bekräfta att lösningen fungerar skapar jag testfiler från samtliga tre maskiner:

```bash
# På nfs-server
touch /srv/nfs/corpITshare/fran_server.txt

# På nfs-client1
touch /mnt/corpITshare/fran_client1.txt

# På nfs-client2
touch /mnt/corpITshare/fran_client2.txt
```

När kommandot `ls -la /mnt/corpITshare` körs på klienterna syns samtliga tre filer omedelbart med gruppägarskap `corpit`.