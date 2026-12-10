# Uppgift 1 – NFS server och Linuxklienter

## 1. Syfte
Syftet med uppgiften är att skapa en gemensam fildelning med hjälp av NFS. Jag använder tre virtuella maskiner, en som server och två som klienter. Alla tre maskiner ska kunna läsa, skapa och ändra filer i samma delade mapp.

## 2. Skapande av virtuella maskiner
Jag utgick från lärarens föreläsning om NFS, där han visar hur man klonar en virtuell maskin och minskar serverns resurser. Jag valde däremot att klona maskinerna direkt i VirtualBox istället för via terminalen.

![Kloning av NFS-server](images/uppgift1/05_nfs_server_clone.png)

*Skapande av NFS-server genom kloning i VirtualBox.*

![Serverns resurser](images/uppgift1/06_nfs_server_resources.png)

*Serverns resurser efter ändring.*

Källa: [Föreläsning 09 – Network File System (NFS)](https://github.com/AIgineerAB/linux_intermediate_course/tree/main/09_nfs)


## 3. Nätverkskonfiguration och SSH
För att de tre virtuella maskinerna skulle kunna kommunicera med varandra använde jag Bridged Adapter i VirtualBox.

Jag hade problem med anslutningen via Wi-Fi och bytte därför till mobilens internetdelning. Därefter kunde maskinerna kommunicera med varandra.

Maskinerna fick följande IP-adresser:

| Maskin | IP-adress |
|---|---|
| NFS-server | 172.20.10.4 |
| Klient 1 | 172.20.10.5 |
| Klient 2 | 172.20.10.6 |

Jag använde kommandot `ip a` för att kontrollera IP-adresserna.

Enligt lärarens föreläsning om NFS använde jag SSH för att ansluta till maskinerna från min Mac.

```bash
ssh zamira@172.20.10.4
ssh zamira@172.20.10.5
ssh zamira@172.20.10.6
```

IP-adresserna är dynamiska och kan därför ändras vid byte av nätverk eller omstart.

![Nätverksinställningar](images/uppgift1/07_nfs_server_network.png)

*Konfiguration av Bridged Adapter i VirtualBox.*

![SSH-anslutning](images/uppgift1/10_nfs_server_ssh_connection.png)

*SSH-anslutning till NFS-servern från min Mac.*

Källa: [Föreläsning 09 – Network File System (NFS)](https://github.com/AIgineerAB/linux_intermediate_course/tree/main/09_nfs)

## 4. Konfiguration av NFS-server
Jag utgick från lärarens NFS-föreläsning för att konfigurera servern.

Först installerade jag nfs-utils och aktiverade NFS-tjänsten.

```bash
sudo dnf install -y nfs-utils
sudo systemctl enable --now nfs-server
```

Därefter skapade jag den delade mappen och ändrade ägaren för att kunna skriva filer i den.

```bash
sudo mkdir -p /srv/nfs/share
sudo chown $USER:$USER /srv/nfs/share
```

Jag öppnade sedan filen /etc/exports för att bestämma vilka klienter som får tillgång till mappen.

```bash
sudo vim /etc/exports
```

Jag lade till följande rad:

```bash
/srv/nfs/share 172.20.10.5(rw,sync,no_subtree_check) 172.20.10.6(rw,sync,no_subtree_check)
```

Till skillnad från lärarens exempel valde jag att ange klienternas exakta IP-adresser för att begränsa åtkomsten till dessa två klienter.

Jag aktiverade och kontrollerade exporten med:

```bash
sudo exportfs -ra
sudo exportfs -v
```

Slutligen öppnade jag brandväggen för NFS och kontrollerade vilken port tjänsten använder.

```bash
sudo firewall-cmd --permanent --add-service=nfs
sudo firewall-cmd --reload
sudo firewall-cmd --info-service=nfs
```

NFS använder port 2049/TCP.

![Delad mapp](images/uppgift1/13_nfs_shared_directory.png)

*Den delade mappen på NFS-servern.*

![NFS-serverns status](images/uppgift1/14_nfs_server_status.png)

*Kontroll av att NFS-tjänsten är aktiv.*

Källa: [Föreläsning 09 – Network File System (NFS)](https://github.com/AIgineerAB/linux_intermediate_course/tree/main/09_nfs)

## 5. Konfiguration av Linuxklienter
Jag följde lärarens NFS-föreläsning för att konfigurera båda klienterna.

Först installerade jag nfs-utils och skapade en mapp där serverns delade mapp skulle monteras.

```bash
sudo dnf install -y nfs-utils
sudo mkdir -p /mnt/nfs/share
```

Därefter monterade jag serverns delade mapp på båda klienterna.

```bash
sudo mount -t nfs 172.20.10.4:/srv/nfs/share /mnt/nfs/share
```

Jag kontrollerade att monteringen fungerade med:

```bash
df -h /mnt/nfs/share
```

Båda klienterna kunde nu komma åt serverns delade mapp.

![Montering på klient 1](images/uppgift1/20_nfs_client1_mount.png)

*Kontroll av NFS-monteringen på klient 1.*

![Montering på klient 2](images/uppgift1/28_nfs_client2_mount.png)

*Kontroll av NFS-monteringen på klient 2.*

Källa: [Föreläsning 09 – Network File System (NFS)](https://github.com/AIgineerAB/linux_intermediate_course/tree/main/09_nfs)

## 6. Gruppbehörigheter och SetGID
Enligt lärarens NFS-föreläsning är det bättre att använda gruppbehörigheter än att ge alla användare full behörighet med chmod 777.

Jag skapade därför gruppen nfsusers med samma grupp-ID (GID 2000) på alla tre maskiner och lade till min användare i gruppen.

```bash
sudo groupadd -g 2000 nfsusers
sudo usermod -aG nfsusers zamira
```

På servern ändrade jag gruppägaren och behörigheterna för den delade mappen.

```bash
sudo chgrp -R nfsusers /srv/nfs/share
sudo chmod -R 775 /srv/nfs/share
sudo chmod g+s /srv/nfs/share
```

Med SetGID får nya filer automatiskt samma grupp som den delade mappen.

Jag kontrollerade gruppmedlemskapet och mappens behörigheter med följande kommandon:

```bash
id
ls -ld /srv/nfs/share
```

Jag skapade även en testfil från klient 2 och kontrollerade att den tillhörde gruppen nfsusers. Testet visade att SetGID fungerade, men den nya filen hade behörigheten 644, vilket innebär att gruppen kunde läsa men inte ändra filen.

![Gruppbehörigheter](images/uppgift1/33_nfs_group_configuration.png)

*Kontroll av gruppmedlemskap och att den nya testfilen ärver gruppen nfsusers.*

Källa: [Föreläsning 09 – Network File System (NFS), Group sharing](https://github.com/AIgineerAB/linux_intermediate_course/tree/main/09_nfs)

## 7. Test av fildelning
För att kontrollera att fildelningen fungerade följde jag lärarens exempel och skapade testfiler från servern och båda klienterna.

På servern:

```bash
touch /srv/nfs/share/server_test.txt
```

På klient 1:

```bash
touch /mnt/nfs/share/client1_test.txt
```

På klient 2:

```bash
touch /mnt/nfs/share/client2_test.txt
```

Jag använde sedan kommandot ls -l för att kontrollera filerna och deras behörigheter.

Alla tre testfiler var synliga på samtliga maskiner. Detta visade att fildelningen via NFS fungerade.

![Fildelning på servern](images/uppgift1/31_nfs_server_all_files.png)

*Kontroll av att samtliga testfiler finns på servern.*

![Fildelning på klient 1](images/uppgift1/32_nfs_client1_all_files.png)

*Kontroll av att samma filer är tillgängliga på klient 1.*

Källa: [Föreläsning 09 – Network File System (NFS)](https://github.com/AIgineerAB/linux_intermediate_course/tree/main/09_nfs)

## 8. Permanent montering
Enligt lärarens NFS-föreläsning kan monteringen göras permanent genom att lägga till den i filen /etc/fstab.

Jag öppnade filen på båda klienterna:

```bash
sudo vim /etc/fstab
```

Jag lade till följande rad:

```bash
172.20.10.4:/srv/nfs/share /mnt/nfs/share nfs defaults,_netdev 0 0
```

Med _netdev väntar systemet på att nätverket ska vara tillgängligt innan monteringen görs.

För att testa att monteringen fungerade automatiskt startade jag om båda klienterna.

```bash
sudo reboot
```

Efter omstarten kontrollerade jag monteringen med:

```bash
df -h /mnt/nfs/share
```

Resultatet visade att den delade mappen monterades automatiskt på båda klienterna.

![Konfiguration av fstab](images/uppgift1/21_nfs_client1_fstab.png)

*Konfiguration av automatisk montering i /etc/fstab.*

![Permanent montering](images/uppgift1/34_nfs_permanent_mount.png)

*Kontroll av att NFS monterades automatiskt på klient 2 efter omstart.*

Källa: [Föreläsning 09 – Network File System (NFS)](https://github.com/AIgineerAB/linux_intermediate_course/tree/main/09_nfs)


## 9. Problem och lösningar
### Nätverksproblem

Jag hade problem med att ansluta till servern via SSH när jag använde Wi-Fi. Jag löste problemet genom att byta till mobilens internetdelning och fortsätta använda Bridged Adapter.

### Begränsat diskutrymme

Eftersom jag hade begränsat diskutrymme på min Mac valde jag att skapa klienterna med Linked Clone istället för Full Clone. På så sätt behövde jag inte skapa flera fullständiga kopior av den ursprungliga maskinen.

### Dynamiska IP-adresser

Eftersom maskinerna har dynamiska IP-adresser kan adresserna ändras. Om det händer behöver jag uppdatera inställningarna i /etc/exports på servern och /etc/fstab på klienterna.


