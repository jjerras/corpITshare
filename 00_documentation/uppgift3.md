# Uppgift 3 – Konfigurationshantering med Ansible (BONUS)

## Virtual Machine and server setup – Infrastructure as Code

### Konfigurera virtuella maskiner med Ansible

Med Vagrant har vi automatiserat själva infrastrukturen (de tre virtuella maskinerna). Nästa steg är att automatisera konfigurationen och tjänsterna inuti maskinerna med **Red Hat Ansible**.

#### Varför Ansible?
• Idempotens: Ansible strävar efter att beskriva ett önskat tillstånd snarare än bara en lista med kommandon. Om ett paket, en grupp eller en montering redan är på plats gör Ansible ingenting.

I min playbook är allt idempotent förutom:
- chcon
- smbpasswd

• Agentlöst: Ingen extra mjukvara behöver installeras på servrarna i förväg – all kommunikation sker krypterat över vanlig SSH.

Jag använder mig av följande versioner relaterat till Ansible.

![Ansible version](images/ansible_version.png)

#### Förberedelser i Ubuntu (WSL2)

1. Starta Ubuntu i Windows

Eftersom Ansible kräver en Linux- eller Unix-miljö som kontrollnod använder jag Ubuntu på WSL2 i Windows.

2. Hantering av SSH-nycklar och filrättigheter

Vagrant skapar unika privata SSH-nycklar på Windows-filsystemet (/mnt/d/...), vilket gör att Linux tolkar dem med öppna rättigheter (0777). SSH blockerar då anslutningen av säkerhetsskäl med varningen UNPROTECTED PRIVATE KEY FILE.
Jag löser detta genom att kopiera nycklarna till Linux-filsystemet i WSL2 och begränsa rättigheterna till enbart ägaren (chmod 600):

```bash
mkdir -p ~/.vagrant_keys
cp /mnt/d/06_dba_utbildning/02_Linux/Linux2/corpITshare/01_vagrant/.vagrant/machines/corpIT-nfs-server/virtualbox/private_key ~/.vagrant_keys/server_key
cp /mnt/d/06_dba_utbildning/02_Linux/Linux2/corpITshare/01_vagrant/.vagrant/machines/corpIT-nfs-client1/virtualbox/private_key ~/.vagrant_keys/client1_key
cp /mnt/d/06_dba_utbildning/02_Linux/Linux2/corpITshare/01_vagrant/.vagrant/machines/corpIT-nfs-client2/virtualbox/private_key ~/.vagrant_keys/client2_key
chmod 600 ~/.vagrant_keys/*
```

3. Nätverksbrygga mellan WSL2 och VirtualBox

Eftersom WSL2 körs bakom en separat virtuell nätverksbrygga mot Windows använder vi Vagrants vidarebefordrade NAT-portar på 127.0.0.1 (2200, 2201 och 2202 enligt vagrant ssh-config) för Ansibles SSH-trafik, medan själva NFS-fildelningen mellan de virtuella maskinerna går över det interna Host-Only-nätverket (192.168.56.20–22).

### Ansible Inventory (02_ansible/inventory.ini)

För att följa principen DRY (Don't Repeat Yourself) och slippa hårdkoda sökvägar, IP-adresser och grupp-ID på flera ställen i koden samlar jag alla variabler under [all:vars] i inventory.ini:

```ini
[nfs_server]
corpIT-nfs-server ansible_host=127.0.0.1 ansible_port=2200 ansible_ssh_private_key_file=~/.vagrant_keys/server_key

[nfs_clients]
corpIT-nfs-client1 ansible_host=127.0.0.1 ansible_port=2201 ansible_ssh_private_key_file=~/.vagrant_keys/client1_key
corpIT-nfs-client2 ansible_host=127.0.0.1 ansible_port=2202 ansible_ssh_private_key_file=~/.vagrant_keys/client2_key

[all:vars]
# SSH- och Python-inställningar för WSL2 -> VirtualBox (Oracle Linux 10)
ansible_user=vagrant
ansible_ssh_common_args='-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o PubkeyAcceptedKeyTypes=+ssh-rsa -o HostKeyAlgorithms=+ssh-rsa'
ansible_python_interpreter=/usr/bin/python3.12

# Centraliserade variabler för corpITshare
nfs_server_ip=192.168.56.20
nfs_network=192.168.56.0/24
nfs_export_path=/srv/nfs/corpITshare
nfs_mount_path=/mnt/corpITshare
nfs_group=corpit
nfs_gid=2000
samba_share_name=corpITshare
```

Motivering av nyckelinställningar i inventory.ini:

• Centraliserade variabler: Om CorpIT i framtiden vill byta sökväg, subnät eller gruppnamn ändras det på ett ställe i inventory.ini istället för i dussintals rader i playbook.yml.

• +ssh-rsa: Vagrants inbyggda nyckelpar använder äldre RSA-signaturer som moderna OpenSSH-klienter i Ubuntu 24.04/WSL2 nekar som standard. Genom att tillåta +ssh-rsa undviker vi handskakningsfel vid SSH-anslutning. I en miljö med endast nyare signaturer bör denna inställning ändras för att stärka säkerheten.

• StrictHostKeyChecking=no: Förhindrar att Ansible stannar och väntar på interaktiv bekräftelse av fingeravtryck (fingerprint) första gången nya Vagrant-maskiner startas.

• ansible_python_interpreter=/usr/bin/python3.12: Oracle Linux 10 använder Python 3.12 som standard, vilket vi pekar ut explicit.

### Ansible Playbook – NFS-konfiguration (02_ansible/playbook.yml)

Min playbook.yml är uppdelad i två huvudspel (plays): ett för NFS- och Samba-servern (hosts: nfs_server) och ett för Linuxklienterna (hosts: nfs_clients). (Samba-konfigurationen i samma fil beskrivs närmare i uppgift4.md.)

```yaml
- name: Konfigurera NFS- och Samba-server (corpITshare)
  hosts: nfs_server
  become: true
  tasks:
    - name: Installera NFS- och ACL-paket
      ansible.builtin.dnf:
        name:
          - nfs-utils
          - acl
        state: present

    - name: Skapa delad grupp ({{ nfs_group }})
      ansible.builtin.group:
        name: "{{ nfs_group }}"
        gid: "{{ nfs_gid }}"
        state: present

    - name: Lägg till användaren vagrant i gruppen {{ nfs_group }}
      ansible.builtin.user:
        name: vagrant
        groups: "{{ nfs_group }}"
        append: true

    - name: Säkerställ rättigheter på föräldramappen /srv/nfs
      ansible.builtin.file:
        path: /srv/nfs
        state: directory
        owner: root
        group: root
        mode: "0755"

    - name: Skapa delad katalog med setgid (2770)
      ansible.builtin.file:
        path: "{{ nfs_export_path }}"
        state: directory
        owner: root
        group: "{{ nfs_group }}"
        mode: "2770"

    - name: Sätt grupp-ACL (rwx) på själva katalogen
      ansible.posix.acl:
        path: "{{ nfs_export_path }}"
        entity: "{{ nfs_group }}"
        etype: group
        permissions: rwx
        state: present

    - name: Sätt standard-ACL så att nya filer/mappar ärver grupp-rwx
      ansible.posix.acl:
        path: "{{ nfs_export_path }}"
        entity: "{{ nfs_group }}"
        etype: group
        permissions: rwx
        default: true
        state: present

    - name: Konfigurera utdelningen i /etc/exports
      ansible.builtin.lineinfile:
        path: /etc/exports
        line: "{{ nfs_export_path }} {{ nfs_network }}(rw,sync,no_subtree_check)"
        create: true
      notify: Ladda om NFS-exports

    - name: Starta och aktivera nfs-server
      ansible.builtin.service:
        name: nfs-server
        state: started
        enabled: true

    - name: Starta och aktivera firewalld
      ansible.builtin.service:
        name: firewalld
        state: started
        enabled: true

    - name: Öppna brandväggen för NFS-tjänster
      ansible.posix.firewalld:
        service: "{{ item }}"
        permanent: true
        state: enabled
        immediate: true
      loop:
        - nfs
        - mountd
        - rpc-bind

  handlers:
    - name: Ladda om NFS-exports
      ansible.builtin.command: exportfs -ra

- name: Konfigurera NFS-klienter
  hosts: nfs_clients
  become: true
  tasks:
    - name: Installera nfs-utils
      ansible.builtin.dnf:
        name: nfs-utils
        state: present

    - name: Skapa delad grupp (samma GID som servern)
      ansible.builtin.group:
        name: "{{ nfs_group }}"
        gid: "{{ nfs_gid }}"
        state: present

    - name: Lägg till användaren vagrant i gruppen {{ nfs_group }}
      ansible.builtin.user:
        name: vagrant
        groups: "{{ nfs_group }}"
        append: true

    - name: Skapa monteringspunkten {{ nfs_mount_path }}
      ansible.builtin.file:
        path: "{{ nfs_mount_path }}"
        state: directory

    - name: Montera NFS-utdelningen permanent i /etc/fstab
      ansible.posix.mount:
        src: "{{ nfs_server_ip }}:{{ nfs_export_path }}"
        path: "{{ nfs_mount_path }}"
        fstype: nfs
        opts: defaults,_netdev
        state: mounted
```

Tekniska förbättringar & Motivering av beslut

Under arbetets gång förfinades konfigurationen utifrån följande säkerhets- och driftsprinciper:
1. Skärpta katalogrättigheter (2770 istället för 2777): I Uppgift 1 användes 2777, vilket gav alla användare på systemet åtkomst. Genom att ändra till owner: root, group: corpit och mode: "2770" stängs obehöriga användare ute samtidigt som setgid-biten (2) tvingar alla nya filer att ärva gruppen corpit.

2. Dubbla ACL-regler (acl-paketet + ansible.posix.acl): I Linux har nya filer normalt rättigheten 644 (-rw-r--r--) på grund av standard-umask, vilket hindrar kollegor i samma grupp från att redigera varandras filer. Genom att installera paketet acl och sätta både en aktiv grupp-ACL (state: present) och en standard-ACL (default: true) tvingas alla nya filer och undermappar att automatiskt ge full läs- och skrivrättighet (rwx) till hela corpit-gruppen (visas med + i ls -la, t.ex. -rw-rw-r--+).

Så här såg mina behörigheter ut innan vi la till dessa ändringar:

![alt text](images/behörigheter_tidigare.png)

Här är ett exempel på hur de ser ut i den senaste versionen:

![alt text](images/behörigheter.png)

3. Nätverksberoende montering (_netdev): I /etc/fstab används monteringsflaggan defaults,_netdev. Flaggan _netdev talar om för operativsystemet att filsystemet kräver nätverksåtkomst och därför måste vänta tills nätverkskorten är aktiva vid omstart – annars riskerar klienterna att fastna i uppstartsfasen.

4. Idempotent monteringspunkt (undvika root_squash-fel): På klienterna anges inget explicit mode på /mnt/corpITshare i file-modulen. Om en playbook körs om medan NFS redan är monterat pekar sökvägen på serverns filsystem, och på grund av NFS standardinställning root_squash (där klientens root översätts till nobody på servern) nekas rättighetsändringar (Operation not permitted). Utan mode på monteringspunkten förblir playbooken 100 % idempotent.

### Körning och verifiering

1. Testa SSH-kontakt med samtliga noder:

```bash
ansible -i inventory.ini all -m ping
```

2. Kör konfigurationen:

```bash
ansible-playbook -i inventory.ini playbook.yml
```

Resultatet bekräftar att samtliga noder konfigureras utan fel (failed=0).

![alt text](images/Ansible_playbook.png)