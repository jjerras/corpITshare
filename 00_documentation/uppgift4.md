# Uppgift 3 - Samba
## Virtual Machine and server setup - Infrastructure as code
### Möjliggör fildelning mellan olika operativsystem med Samba
Jag använder **Samba** för att kunna dela filerna **/srv/nfs/corpITshare** med datorer som använder Windows/macOS.<br>
**Samba** är den öppna källkodsimplementeringen av SMB-protokollet *(Server Message Block)* för Linux och Unix och möjliggör just detta.

### Implementering av Samba
- Jag implementerar Samba genom att redigera min existerande 02_ansible/**playbook.yml**.<br>
Jag lägger till följande under **hosts: nfs_server *(precis före rubriken handlers:)*.**
```    - name: Installera Samba-paket
      ansible.builtin.dnf:
        name:
          - samba
          - samba-client
        state: present

    - name: Konfigurera Samba-utdelning i /etc/samba/smb.conf
      ansible.builtin.blockinfile:
        path: /etc/samba/smb.conf
        block: |
          [corpITshare]
             path = /srv/nfs/corpITshare
             valid users = vagrant
             read only = no
             browsable = yes
             writable = yes
             create mask = 0775
             directory mask = 2775
             force group = corpit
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
```

Samt följande i samma playbook.yml fil under rubriken handlers i server blocket:

```
    - name: Starta om Samba
      ansible.builtin.service:
        name: smb
        state: restarted
```

Vid mitt första försök märker jag att jag kan logga in på den gemensamma mappen men jag ser inga filer och saknar behörighet för att skapa en ny fil.

Detta beror på att i RHEL/Oracle Linux är säkerhetsmekanismen SELinux aktiv som standard *(enforcing)*. Även om mappen har 777-rättigheter blockerar SELinux Samba *(smbd)* från att läsa och skriva i mappar utanför /*home* om de inte har rätt SELinux-kontext (samba_share_t) eller om SELinux-booleans inte är påslagna.

För att åtgärda detta så lägger jag till SELinux-regeln i min **02_ansible/playbook.yml** direkt under rubriken *Öppna brandväggen för Samba*.

```
    - name: Tillåt Samba i SELinux (sätt rätt kontext på delad mapp)
      ansible.builtin.command: chcon -t samba_share_t -R /srv/nfs/corpITshare
      changed_when: true
```

Nu kan jag se och skapa filer i den delade mappen från Windows:

![windows folder](images/samba_windows_folder.png)