# Reflektioner, lärdomar & tekniska överväganden

## 1. Lärdomar och svårigheter under arbetet

* **Jämförelse: Manuell uppsättning vs. Vagrant**

| Aspekt | Manuell uppsättning (Uppgift 1) | Vagrant (Uppgift 2) |
| :--- | :--- | :--- |
| **Tidsåtgång** | Långsam (ISO-installation, manuell kloning, manuell IP-konfiguration). | Snabb (ett kommando sätter upp hela klustret). |
| **Reproducerbarhet** | Låg – risk för att glömma ett steg eller skriva fel IP-adress. | Hög – hela infrastrukturen är versionshanterad i kod (`Vagrantfile`). |
| **Återställning** | Kräver manuell ominstallation om något går fel. | Kan rivas och byggas upp på nytt på 2 minuter (`vagrant destroy -f && vagrant up`). |
| **Inlärningströskel** | Låg – visuellt och rakt på sak i VirtualBox. | Medel – kräver först viss förkunskap/förståelse.

* **Från manuellt arbete till Infrastructure as Code:** Att först sätta upp miljön manuellt i VirtualBox (Uppgift 1) gav en tydlig förståelse för hur nätverkskort, MAC-adresser, `/etc/exports` och `/etc/fstab` hänger ihop under huven. När jag sedan gick över till Vagrant och Ansible blev vinsten med automatisering uppenbar – en hel miljö som tog över en timme att bygga manuellt kunde nu rivas och återskapas identiskt på några minuter.

* **Nätverksbryggan och SSH mellan WSL2 och VirtualBox:** En konkret teknisk utmaning var att köra Ansible från Ubuntu (WSL2) mot VirtualBox-maskiner i Windows. Dels nådde inte WSL2 VirtualBox Host-Only-nätverket (`192.168.56.x`) direkt, vilket löstes genom att rikta Ansible mot Vagrants vidarebefordrade NAT-portar (`127.0.0.1:2200–2202`). Dels nekade moderna OpenSSH i Ubuntu Vagrants äldre RSA-nycklar, vilket krävde explicita SSH-flaggor (`+ssh-rsa`) i `inventory.ini`.

* **Filrättigheter över protokollsgränser:** Att få både Linux (NFS) och Windows (Samba) att dela samma mapp utan att låsa varandras filer krävde synkronisering av grupp-ID (`GID 2000`), `setgid`-biten (`2777`) på servern samt `force group = corpit` i Samba.

* **SELinux i skarpt läge:** Felsökningen när Samba nekade åtkomst trots öppna filrättigheter lärde mig hur SELinux skyddar filsystemet och hur man felsöker och tilldelar rätt säkerhetskontext (`samba_share_t`).

---

## 2. Teknisk granskning: Brister & förbättringspotential i vår kod

För att lösningen ska fungera smidigt i en labbmiljö har vissa medvetna förenklingar gjorts som bör åtgärdas innan driftsättning i en skarp produktionsmiljö hos CorpIT:

| Område | Nuvarande implementation | Brist / Risk | Rekommenderad åtgärd i produktion |
| :--- | :--- | :--- | :--- |
| **Filrättigheter** | `mode: '2777'` på `/srv/nfs/corpITshare` | *Alla* lokala användare på servern (även utanför gruppen `corpit`) kan läsa och radera filer. | Skärp rättigheterna till `2770` så att endast ägare och gruppen `corpit` har åtkomst. |
| **Lösenordshantering** | Klartextlösenord (`vagrant`) i `playbook.yml` | Känsliga uppgifter exponeras i Git-historiken. | Kryptera lösenord med **Ansible Vault**. |
| **Idempotens i Ansible** | `command` och `shell` med `changed_when: true` (`chcon`, `smbpasswd`) | Rapporteras alltid som `changed` vid varje körning, även när inget har ändrats. | Använd den idempotenta modulen `community.general.sefcontext` + `restorecon` istället för `chcon`. |
| **SSH-säkerhet** | `StrictHostKeyChecking=no` och `+ssh-rsa` i `inventory.ini` | Öppnar teoretiskt för Man-in-the-Middle-attacker och använder föråldrad krypteringsalgoritm. `+ssh-rsa` möjliggör äldre signaturer men används det inte kan det ändras. | Generera moderna **Ed25519**-nyckelpar och hantera `known_hosts` kontrollerat. |
| **NFS-autentisering** | IP-baserad åtkomst (`192.168.56.0/24`) i `/etc/exports` | Varje maskin som får en IP-adress i subnätet kan montera utdelningen; trafiken är okrypterad. | Inför **NFSv4 med Kerberos (`sec=krb5p`)** för stark autentisering och krypterad filöverföring. |

---

## 3. Notering om användning av LLM (AI)

I enlighet med labbinstruktionerna har en LLM använts som bollplank och stöd enligt följande:

* **Uppgift 1–3:** Använts som bollplank vid felsökning av nätverksbryggan mellan WSL2 och VirtualBox (port forwarding `2200–2202` och `+ssh-rsa`-flaggor) samt för strukturering och språklig granskning av Markdown-dokumentationen.
* **Uppgift 4 (Samba):** Använts mer aktivt (enligt tillåtelse i uppgiftsbeskrivningen) för att ta fram konfigurationen för `/etc/samba/smb.conf` med `force group` samt för att felsöka och lösa SELinux-blockeringen med `chcon -t samba_share_t`. Samtliga steg har testats i labbmiljön och verifierats så att jag kan redogöra för dem i videopresentationen.
* **I reflektionerna:** Utifrån arbetet, mina beslut och mina reflektioner har jag tillsammans med LLM tagit fram avsnittet: 
*Teknisk granskning: Brister & förbättringspotential i vår kod*. 