# Uppgift 4 – Fildelning med Samba

## 1. Syfte

Syftet med uppgiften är att ge användare som använder Mac tillgång till samma delade mapp som Linuxklienterna. NFS används för Linuxklienterna och Samba används för att ansluta från Mac.

## 2. Installation av Samba

Jag använde den befintliga NFS-servern från uppgift 1 och installerade Samba med följande kommando:

```bash
sudo dnf install -y samba samba-client
```

På så sätt behövde jag inte skapa en ny virtuell maskin.

## 3. Konfiguration av Samba

Innan jag ändrade konfigurationsfilen skapade jag en säkerhetskopia.

```bash
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bak
sudo vim /etc/samba/smb.conf
```

Jag lade till följande konfiguration:

```ini
[CorpIT]
    comment = CorpIT shared folder
    path = /srv/nfs/share
    browseable = yes
    read only = no
    guest ok = no
    valid users = zamira
    create mask = 0664
    directory mask = 0775
```

Samba använder samma delade mapp som NFS. Användaren kan läsa och skapa filer, men gäster får inte ansluta.

Jag använde `testparm` för att kontrollera konfigurationen.

![Samba-konfiguration](images/uppgift4/38_samba_configuration.png)

## 4. Användare och tjänst

Jag skapade ett Samba-lösenord för min befintliga Linuxanvändare.

```bash
sudo smbpasswd -a zamira
```

Därefter startade jag Samba och aktiverade automatisk start.

```bash
sudo systemctl enable --now smb
sudo systemctl status smb --no-pager
```

Här använde jag samma princip för hantering av tjänster som vi tidigare använt för NFS i [Kokchuns NFS-föreläsning](https://github.com/AIgineerAB/linux_intermediate_course/tree/main/09_nfs).

## 5. SELinux och brandvägg

För att Samba skulle få tillgång till den delade mappen ändrade jag mappens SELinux-kontext till `samba_share_t`.

```bash
sudo semanage fcontext -m -t samba_share_t '/srv/nfs/share(/.*)?'
sudo restorecon -Rv /srv/nfs/share
```

Jag behöll SELinux i Enforcing-läge för att inte stänga av säkerhetsfunktionerna.

Jag tillät även Samba i brandväggen.

```bash
sudo firewall-cmd --zone=public --permanent --add-service=samba
sudo firewall-cmd --reload
sudo firewall-cmd --zone=public --list-services
```

Jag använde samma princip för brandväggen som i lärarens NFS-föreläsning, men lade denna gång till Samba istället för NFS.

![Brandvägg](images/uppgift4/39_samba_firewall.png)

## 6. Anslutning från Mac

Jag öppnade Finder och använde Cmd + K för att ansluta till servern.

Serveradress:

```text
smb://zamira@172.20.10.4/CorpIT
```

Jag anslöt som registrerad användare med mitt Samba-lösenord.

Efter anslutningen kunde jag se de tidigare testfilerna från uppgift 1.

![Anslutning från Mac](images/uppgift4/40_samba_mac_connection.png)

## 7. Test av fildelning

Jag skapade en ny fil från Mac-terminalen.

```bash
echo "File created from Mac using Samba" > /Volumes/CorpIT/mac_test.txt
```

Därefter kontrollerade jag filen på Linuxservern.

```bash
ls -l /srv/nfs/share
cat /srv/nfs/share/mac_test.txt
```

Filen hade gruppen `nfsusers` och behörigheten 664. Det visar att filen ärvde gruppen från den tidigare SetGID-konfigurationen.

![Test från Mac](images/uppgift4/41_samba_mac_write_test.png)

Jag startade sedan båda NFS-klienterna och kontrollerade att de kunde läsa samma fil.

```bash
df -h /mnt/nfs/share
cat /mnt/nfs/share/mac_test.txt
```

![Test av Samba och NFS](images/uppgift4/42_samba_nfs_integration.png)

Jag byggde vidare på gruppbehörigheterna och SetGID från Kokchuns NFS-föreläsning. Genom testet kunde jag se att även filer som skapas via Samba ärver gruppen nfsusers.

## 8. Problem och lösningar

Till en början fungerade inte inloggningen från Mac. Jag testade därför Samba lokalt på servern med:

```bash
smbclient //localhost/CorpIT -U zamira
```

Den lokala inloggningen fungerade. Därefter anslöt jag från Finder med användarnamnet i serveradressen och valde registrerad användare.

Jag ändrade även den första SELinux-kontexten från `public_content_rw_t` till `samba_share_t` och kontrollerade att NFS fortfarande fungerade.

## 9. Resultat

Mac och båda Linuxklienterna kan nu komma åt samma delade mapp. Mac använder Samba medan Linuxklienterna använder NFS.

Jag har därmed skapat en gemensam fildelningslösning för olika operativsystem.

