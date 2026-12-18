# Uppgift 4 – Fildelning till Windows/macOS med Samba (BONUS)


## Virtual Machine and server setup – Infrastructure as Code


### Möjliggör fildelning mellan olika operativsystem med Samba

Även om CorpIT har migrerat merparten av sina arbetsstationer till Oracle Linux finns det fortfarande medarbetare på Windows och macOS som behöver åtkomst till samma företagsinformation.

Eftersom Windows inte har inbyggt stöd för NFS som standard använder vi Samba, som är den öppna källkodsimplementeringen av SMB-protokollet (Server Message Block). För att dela exakt samma katalog (/srv/nfs/corpITshare) till värddatorn (Windows).

### Implementering av Samba i Ansible (02_ansible/playbook.yml)

För att behålla vår Infrastructure as Code-princip integreras Samba direkt i 02_ansible/playbook.yml under hosts: nfs_server och återanvänder variablerna {{ samba_share_name }}, {{ nfs_export_path }} och {{ nfs_group }} från inventory.ini:

```yaml
    # --- BONUS: Samba för Windows/macOS ---
    - name: Installera Samba-paket
      ansible.builtin.dnf:
        name:
          - samba
          - samba-client
        state: present

    - name: Tillåt Samba i SELinux (sätt kontext samba_share_t)
      ansible.builtin.command: chcon -t samba_share_t -R {{ nfs_export_path }}
      changed_when: true

    - name: Konfigurera Samba-utdelning i /etc/samba/smb.conf
      ansible.builtin.blockinfile:
        path: /etc/samba/smb.conf
        block: |
          [{{ samba_share_name }}]
             path = {{ nfs_export_path }}
             valid users = vagrant
             read only = no
             browsable = yes
             writable = yes
             create mask = 0775
             directory mask = 2775
             force group = {{ nfs_group }}
      notify: Starta om Samba

    - name: Skapa Samba-lösenord för användaren vagrant
      ansible.builtin.shell: printf "vagrant\nvagrant\n" | smbpasswd -s -a vagrant
      changed_when: true

    - name: Starta och aktivera Samba-tjänsten (smb)
      ansible.builtin.service:
        name: smb
        state: started
        enabled: true

    - name: Öppna brandväggen för Samba
      ansible.posix.firewalld:
        service: samba
        permanent: true
        state: enabled
        immediate: true
Använd koden med försiktighet.
Under handlers: i serverblocket startas Samba om automatiskt när smb.conf uppdateras:
yaml
    - name: Starta om Samba
      ansible.builtin.service:
        name: smb
        state: restarted
```

#### Motivering av centrala inställningar i smb.conf:
• force group = corpit och directory mask = 2775: Säkerställer att filer och mappar som skapas från Windows via SMB automatiskt tilldelas gruppen corpit (GID 2000) och behåller setgid-biten, vilket matchar serverns 2770- och ACL-konfiguration för Linuxklienterna.

• blockinfile: En idempotent Ansible-modul som kapslar in konfigurationen mellan # BEGIN ANSIBLE MANAGED BLOCK-markörer i /etc/samba/smb.conf utan att skriva över resten av standardfilen.

### Felsökning: SELinux-blockering

Vid mitt första försök kunde jag ansluta och logga in på den gemensamma mappen från Windows, men mappen såg tom ut och jag saknade behörighet att skapa nya filer.

Orsak: I RHEL-baserade system som Oracle Linux är säkerhetsmodulen SELinux aktiv i läget enforcing som standard. Även om Linux-filsystemet tillåter skrivning för gruppen (2770), blockerar SELinux Samba-processen (smbd) från att läsa eller skriva i kataloger utanför /home om de inte har rätt säkerhetskontext.

Lösning: Jag lade till en uppgift i playbook.yml som tilldelar katalogen SELinux-kontexten samba_share_t:
```yaml
    - name: Tillåt Samba i SELinux (sätt kontext samba_share_t)
      ansible.builtin.command: chcon -t samba_share_t -R {{ nfs_export_path }}
      changed_when: true
```

### Anslutning från värddatorn (Windows)

För att ansluta till den delade mappen från värddatorn (Windows):
1. Öppna Utforskaren (File Explorer).

2. Ange serverns Host-Only-IP och utdelningsnamnet i adressfältet: 
```text
\\192.168.56.20\corpITshare 
```
*(alternativt via Anslut nätverksenhet).*

3. Logga in med användarnamn vagrant och lösenord vagrant.
Nu syns filerna som skapats av Linuxklienterna direkt i Windows, och nya filer som skapas i Windows synkas omedelbart tillbaka till Linuxklienterna:

![alt text](images/samba_windows_folder.png)