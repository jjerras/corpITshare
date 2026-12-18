# corpITshare

**corpITs egna Linuxbaserade, interna fildelningstjänst.**

---

## Bakgrund & Syfte

Företaget **CorpIT** har under många år förlitat sig på Microsoft 365 och OneDrive för sin interna fildelning. På grund av ett förändrat omvärldsläge och ett ökat fokus på **IT-suveränitet** och datakontroll har företaget beslutat att fasa ut molnberoendet. Windows har ersatts med **Oracle Linux** och Officepaketet med **LibreOffice**. 

Detta projekt dokumenterar hur vi sätter upp en lokal, säker och automatiserad mappdelning på företagets egna servrar som fungerar sömlöst för både Linux-användare (via **NFS**) och kvarvarande Windows/macOS-klienter (via **Samba**).

---

## Projektstruktur

```text
corpITshare/
├── 00_documentation/
│   ├── images/             # Skärmdumpar för dokumentation
│   ├── reflektioner.md     # Lärdomar, överväganden och LLM-notering
│   ├── uppgift1.md         # Manuell uppsättning i VirtualBox + NFS
│   ├── uppgift2.md         # Automatisering av VMs med Vagrant
│   ├── uppgift3.md         # Konfigurationshantering med Ansible
│   └── uppgift4.md         # Hybriddelning till Windows/macOS med Samba
├── 01_vagrant/
│   └── Vagrantfile         # Infrastructure as Code för VMs
├── 02_ansible/
│   ├── inventory.ini       # Inventering av servrar och klienter
│   └── playbook.yml        # Automatisk installation av NFS & Samba
├── .gitignore              # Ignorerar .vagrant, nycklar m.m.
└── README.md               # Projektöversikt (denna fil)
```

---

## Mina virtuella maskiner

![alt text](00_documentation/images/All_vms.png)

## Highlights & Lösningens arkitektur

Projektet är uppbyggt stegvis från manuell konfiguration till fullständig *Infrastructure as Code* (IaC):

1. **Manuell grundmiljö (VirtualBox & NFS):** Uppsättning av en NFS-server och två Linuxklienter på ett isolerat Host-Only-nätverk (`192.168.56.0/24`) med gemensam gruppbehörighet (`GID 2000` + `setgid`).
2. **Automatiserad infrastruktur (Vagrant):** Reproducerbar provisionering av tre Oracle Linux 10-maskiner med ett enda kommando (`vagrant up`).
3. **Konfigurationshantering (Ansible):** Idempotent installation och konfiguration av NFS-server, brandväggsregler (`firewalld`), klientmonteringar och behörigheter.
4. **Plattformsoberoende åtkomst (Samba):** Exponering av samma delade mapp (`/srv/nfs/corpITshare`) via SMB-protokollet inklusive SELinux-anpassning (`samba_share_t`) så att Windows- och macOS-användare kan arbeta i samma filer.

### Exempel på verifierad miljö

* **Virtuella maskiner i VirtualBox (provisionerade via Vagrant):**
  
  ![Vagrant VirtualBox VMs](00_documentation/images/Vagrant_VMs.png)
* **Synkroniserad mapp åtkomlig från Windows Explorer via Samba:**
  
  ![Windows folder via Samba](00_documentation/images/samba_windows_folder.png)
* **Synkroniserade mappar åtkomlig från samtliga klienter samtidigt:**
  
![alt text](00_documentation/images/Komplett_delning.png)
---

## Detaljerad dokumentation

För fullständiga steg-för-steg-guider, kodexempel och arkitekturbeslut, se respektive dokument:

* [Uppgift 1 – Manuell NFS-server och Linuxklienter i VirtualBox](00_documentation/uppgift1.md)
* [Uppgift 2 – Infrastruktur som kod med Vagrant](00_documentation/uppgift2.md)
* [Uppgift 3 – Automatisk konfiguration med Ansible (Bonus)](00_documentation/uppgift3.md)
* [Uppgift 4 – Fildelning till Windows/macOS med Samba (Bonus)](00_documentation/uppgift4.md)
* [Reflektioner, säkerhetsanalys och LLM-användning](00_documentation/reflektioner.md)
