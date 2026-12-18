# Fildelaren – CorpIT

## Om projektet

Detta projekt är en del av Linux 2 inom utbildningen Database Administrator på Nackademin.

Syftet är att skapa en gemensam fildelningslösning för CorpIT där flera användare kan komma åt samma filer från olika maskiner och operativsystem.

## Tekniker och verktyg

- Oracle Linux – operativsystem
- VirtualBox – virtuella maskiner
- NFS – fildelning mellan Linuxmaskiner
- Vagrant – skapande av virtuella maskiner
- Ansible – automatisering av systemkonfiguration
- Samba – fildelning mellan Linux och Mac
- SSH – fjärranslutning
- Git och GitHub – versionshantering
- Vim – redigering av filer

## Uppgift 1 – NFS

Jag skapade en NFS-server och två Linuxklienter i VirtualBox.

Båda klienterna fick tillgång till samma delade mapp. Jag konfigurerade även permanent montering, gruppbehörigheter och SetGID.

Arbetet utgår från [Kokchuns föreläsning om NFS](https://github.com/AIgineerAB/linux_intermediate_course/tree/main/09_nfs).

![NFS-server](images/uppgift1/31_nfs_server_all_files.png)

Bilden visar filerna som finns i den gemensamma mappen på servern.

![Permanent montering](images/uppgift1/34_nfs_permanent_mount.png)

Bilden visar kontrollen av den permanenta NFS-monteringen.

[Läs mer om uppgift 1](uppgift1.md)

## Uppgift 2 – Vagrant

Jag använde Vagrant för att skapa tre virtuella maskiner: en server och två klienter.

Maskinerna fick egna IP-adresser i ett privat nätverk. Jag testade SSH-anslutning och kommunikation mellan maskinerna.

Jag utgick från lärarens Vagrantfile och [föreläsning om Vagrant](https://github.com/AIgineerAB/linux_intermediate_course/tree/main/10_vagrant).

![Vagrant](images/uppgift2/36_vagrant_all_vms_running.png)

Bilden visar att alla tre virtuella maskiner är igång.

[Läs mer om uppgift 2](uppgift2.md)

## Uppgift 3 – Ansible (BONUS)

Jag använde Ansible för att automatisera konfigurationen av en NFS-server och två klienter som skapades med Vagrant.

Jag utgick från [Kokchuns föreläsning om Ansible](https://github.com/AIgineerAB/linux_intermediate_course/tree/main/11_ansible) och anpassade lärarens inventory och playbook för två klienter.

![Ansible](images/uppgift3/43_ansible_playbook_result.png)

Bilden visar att konfigurationen genomfördes på alla tre maskiner utan fel.

Jag testade även fildelningen och idempotens.

![Idempotens](images/uppgift3/45_ansible_idempotence.png)

Bilden visar att inga nya ändringar behövdes när playbooken kördes en andra gång.

[Läs mer om uppgift 3](uppgift3.md)

## Uppgift 4 – Samba (BONUS)

Jag installerade Samba på den befintliga NFS-servern för att även kunna komma åt den delade mappen från min Mac.

Jag använde registrerad användare, konfigurerade brandväggen och behöll SELinux aktiverat.

![Samba på Mac](images/uppgift4/40_samba_mac_connection.png)

Bilden visar den delade mappen CorpIT i Finder.

![Samba och NFS](images/uppgift4/42_samba_nfs_integration.png)

Bilden visar hur en fil som skapats från Mac via Samba kan läsas från en Linuxklient via NFS.

[Läs mer om uppgift 4](uppgift4.md)

## Resultat

Jag har skapat en gemensam fildelningslösning där en Linuxserver, två Linuxklienter och en Mac kan komma åt samma delade mapp.

NFS används för Linuxklienterna och Samba används för Mac. Jag har även använt Vagrant för att skapa en separat miljö med tre virtuella maskiner.

Med Ansible har jag även automatiserat NFS-konfigurationen i Vagrantmiljön. Jag har verifierat att fildelningen fungerar mellan alla tre maskiner och att playbooken är idempotent.

## Dokumentation

- [Uppgift 1 – NFS](uppgift1.md)
- [Uppgift 2 – Vagrant](uppgift2.md)
- [Uppgift 3 – Ansible](uppgift3.md)
- [Uppgift 4 – Samba](uppgift4.md)
- [Reflektioner och lärdomar](reflektioner.md)
- [Vagrantfile](Vagrantfile)
- [Inventory](inventory.ini)
- [Ansible playbook](nfs.yml)
- [Projektpresentation (PDF)](Linux2.pdf)
## Kursmaterial

[Kokchun Giang – Linux Intermediate Course](https://github.com/AIgineerAB/linux_intermediate_course)

## Demonstrationsvideor

Jag har spelat in separata demonstrationsvideor för att visa hur de olika momenten fungerar i praktiken.

- Uppgift 1 – NFS
- Uppgift 2 – Vagrant
- Uppgift 3 – Ansible
- Uppgift 4 – Samba

[Se demonstrationsvideorna på Google Drive](https://drive.google.com/drive/folders/12gHYvyUfy8XhU5lT33fJ-8A6TPrEYC56?usp=sharing)
