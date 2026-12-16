# Uppgift 3 – Automatisering med Ansible

## 1. Syfte

Syftet med uppgiften är att automatisera konfigurationen av en NFS-server och två NFS-klienter med Ansible. Till skillnad från uppgift 1, där jag konfigurerade maskinerna manuellt, använder jag här en playbook för att automatisera arbetet.

Jag använder de virtuella maskiner som skapades med Vagrant i uppgift 2.

## 2. Installation av Ansible

Jag utgick från [Kokchuns föreläsning 11 – Ansible](https://github.com/AIgineerAB/linux_intermediate_course/tree/main/11_ansible).

Eftersom jag använder Mac installerade jag Ansible med Homebrew:

```bash
brew install ansible
ansible --version
```

Ansible körs från min Mac och kommunicerar med de virtuella maskinerna via SSH.

## 3. Nätverkskonfiguration

Eftersom min Mac har en ARM-processor använder jag nätverkskort av typen `virtio` i min Vagrantfile.

Enligt lärarens instruktioner skapade jag filen `/etc/vbox/networks.conf` med följande innehåll:

```
* 192.168.56.0/24
```

Jag startade sedan mina tre virtuella maskiner med Vagrant.

| Maskin | IP-adress |
|---|---|
| nfs-server-iac | 192.168.56.10 |
| nfs-client-iac | 192.168.56.11 |
| nfs-client2-iac | 192.168.56.12 |

## 4. Inventory

Jag utgick från lärarens `inventory.ini` och anpassade filen för att inkludera min andra klient.

Inventory-filen innehåller information om maskinernas IP-adresser, SSH-nycklar, användare och gemensamma variabler.

Jag delade in maskinerna i två grupper:

- `nfs_server` – NFS-servern.
- `nfs_client` – båda NFS-klienterna.

Jag lade även till variabeln:

```ini
nfs_client2_ip=192.168.56.12
```

För att kontrollera anslutningen använde jag:

```bash
ansible -i inventory.ini all -m ping
```

Alla tre maskiner svarade med `pong`, vilket visade att Ansible kunde kommunicera med dem.

[Visa inventory.ini](inventory.ini)

## 5. Anpassning av playbook

Jag använde lärarens `nfs.yml` från föreläsning 11 som grund.

En playbook beskriver vilka uppgifter Ansible ska utföra och skrivs i YAML.

Eftersom lärarens exempel innehöll en klient anpassade jag konfigurationen av `/etc/exports` så att båda mina klienter fick tillgång till den delade mappen.

Playbooken automatiserar bland annat:

- Installation av NFS.
- Skapande av den gemensamma gruppen `nfsshare` med GID 2000.
- Konfiguration av SetGID och ACL.
- Konfiguration av `/etc/exports`.
- Start av NFS-tjänsten.
- Montering av den delade mappen på båda klienterna.
- Permanent montering genom `/etc/fstab`.

SetGID gör att nya filer ärver katalogens grupp. ACL används för att ge gruppen behörigheter som även ärvs av nya filer och kataloger.

[Visa nfs.yml](nfs.yml)

## 6. Automatisk NFS-konfiguration

Innan jag körde playbooken kontrollerade jag syntaxen:

```bash
ansible-playbook -i inventory.ini nfs.yml --syntax-check
```

Därefter körde jag kommandot från lärarens föreläsning:

```bash
ansible-playbook -i inventory.ini nfs.yml
```

Konfigurationen genomfördes på alla tre maskiner utan fel.

![Resultat från Ansible](images/uppgift3/43_ansible_playbook_result.png)

Resultatet visar att alla maskiner kunde nås och att konfigurationen genomfördes utan misslyckade uppgifter.

## 7. Test av fildelning

Jag använde lärarens test från föreläsning 11 och anpassade det för två klienter.

På servern finns den delade mappen:

```
/srv/nfs/shared
```

På klienterna monteras den under:

```
/mnt/nfs_shared
```

Jag skapade filen `hej` på servern och lade sedan till innehåll från båda klienterna.

![Test av NFS-fildelning](images/uppgift3/44_ansible_nfs_sharing_test.png)

Resultatet visar att innehållet från båda klienterna finns i samma fil på servern.

Jag skapade även filerna `client1.txt` och `client2.txt` från respektive klient. Båda filerna var synliga från klient 2 och hade gruppen `nfsshare` samt läs- och skrivbehörighet för ägaren och gruppen.

## 8. Test av idempotens

Idempotens innebär att samma playbook kan köras flera gånger utan att göra onödiga ändringar när önskat tillstånd redan har uppnåtts.

För att testa detta körde jag playbooken en andra gång.

![Test av idempotens](images/uppgift3/45_ansible_idempotence.png)

Alla tre maskiner visade `changed=0` och `failed=0`. Det visar att inga nya ändringar behövdes vid den andra körningen.

## 9. Problem och överväganden

Under körningen fick jag varningar om Python och den äldre algoritmen DSA. Varningarna hindrade inte Ansible från att genomföra konfigurationen.

Brandväggsuppgiften hoppades över eftersom villkoret för en aktiv `firewalld` inte uppfylldes. Detta är en begränsning i den genomförda konfigurationen, även om NFS-fildelningen fungerade.

Jag valde att fortsätta använda Vim i stället för VS Code eftersom jag ville utveckla mina kunskaper i terminalen.

## 10. Resultat

Med hjälp av Vagrant och Ansible har jag automatiserat skapandet och konfigurationen av en NFS-server och två NFS-klienter.

Jag har verifierat att fildelningen fungerar, att nya filer ärver den gemensamma gruppen och att playbooken kan köras igen utan onödiga ändringar.

Uppgiften har gett mig en bättre förståelse för Infrastructure as Code, automatisering och hur flera Linuxmaskiner kan konfigureras från en gemensam playbook.
