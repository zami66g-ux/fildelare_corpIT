# Uppgift 2 – Vagrant

## 1. Syfte

Syftet med uppgiften är att automatisera skapandet av
virtuella maskiner med hjälp av Vagrant och VirtualBox.

Till skillnad från uppgift 1, där maskinerna skapades
manuellt, använde jag nu  Vagrantfile för att beskriva
och skapa en server och två klienter.

Detta är ett exempel på Infrastructure as Code (IaC),
vilket innebär att infrastrukturen beskrivs i kod.
Det gör det enklare att återskapa samma miljö.

Arbetet utgår från Kokchuns föreläsning
[10 – Vagrant](https://github.com/AIgineerAB/linux_intermediate_course/tree/main/10_vagrant).

## 2. Installation av Vagrant

Vagrant installerades på min Mac med Homebrew enligt
Kokchuns föreläsning 10.

Eftersom VirtualBox redan var installerat behövde jag
endast installera Vagrant.

```bash
brew install --cask vagrant
```

För att kontrollera att installationen lyckades använde jag:

```bash
vagrant --version
```

Resultatet visade att Vagrant 2.4.9 var installerat.

Min Mac använder ARM64, vilket innebär att jag behöver
använda en Vagrant-box som stödjer denna arkitektur.

![Installation av Vagrant](images/uppgift2/35_vagrant_installation.png)

*Figur 1. Installation och kontroll av Vagrant-versionen.*

## 3. Konfiguration av Vagrantfile

Jag skapade en Vagrantfile i mitt GitHub-repository
med hjälp av Vim.

```bash
vim Vagrantfile
```

Jag utgick från Kokchuns
[Vagrantfile i föreläsning 10](https://github.com/AIgineerAB/linux_intermediate_course/blob/main/10_vagrant/Vagrantfile).

Lärarens konfiguration innehöll en server och en klient.
Eftersom uppgiften kräver två klienter kopierade jag
klientens kodblock och ändrade namn, hostname och IP-adress.

Samtliga maskiner använder följande inställningar:

- Operativsystem: Oracle Linux 10 (ARM64).
- Provider: VirtualBox.
- RAM: 1024 MB per maskin.
- CPU: 1 per maskin.
- Nätverk: private_network.

| Maskin | IP-adress |
|---|---|
| nfs-server-iac | 192.168.56.10 |
| nfs-client-iac | 192.168.56.11 |
| nfs-client2-iac | 192.168.56.12 |

Varje maskin har ett unikt namn och en unik IP-adress.

Jag behöll lärarens övriga inställningar och
kontrollerade konfigurationsfilen med:

```bash
vagrant validate
```

Resultatet blev `Vagrantfile validated successfully`.

Den fullständiga konfigurationen finns i
[Vagrantfile](Vagrantfile).

## 4. Start av virtuella maskiner

Enligt Kokchuns föreläsning 10 används kommandot
vagrant up för att skapa och starta virtuella maskiner.

Eftersom jag hade begränsat diskutrymme valde jag
att starta en maskin i taget. Förslaget kom från AI.

Jag började med servern:

```bash
vagrant up nfs-server-iac
```

Därefter startade jag de två klienterna:

```bash
vagrant up nfs-client-iac
vagrant up nfs-client2-iac
```

Vid första starten laddade Vagrant ner en Oracle
Linux-box. Samma box återanvändes sedan för klienterna.

Mellan starterna kontrollerade jag diskutrymmet med:

```bash
df -h /
```

För att kontrollera maskinernas status använde jag:

```bash
vagrant status
```

Resultatet visade att samtliga tre virtuella maskiner
hade status running.

![Virtuella maskiner](images/uppgift2/36_vagrant_all_vms_running.png)

*Figur 2. Samtliga tre virtuella maskiner körs i VirtualBox.*

## 5. SSH och nätverkskonfiguration

Enligt Kokchuns föreläsning 10 kan man ansluta till
maskinerna med vagrant ssh.

Jag anslöt till varje maskin med följande kommandon:

```bash
vagrant ssh nfs-server-iac
vagrant ssh nfs-client-iac
vagrant ssh nfs-client2-iac
```

På varje maskin kontrollerade jag värdnamnet och
IP-adressen med hostname och ip a eller ip -4 a.

Varje maskin har två nätverksgränssnitt:

- eth0: NAT, som används för internetanslutning.
- eth1: Privat nätverk för kommunikation mellan maskinerna.

Till skillnad från uppgift 1 behövde jag inte använda
mobildata eller Bridged Adapter.

För att testa nätverkskommunikationen körde jag
följande kommandon från klient 2:

```bash
ping -c 3 192.168.56.10
ping -c 3 192.168.56.11
```

Testerna visade att klient 2 kunde kommunicera med
både servern och klient 1 utan paketförlust.

![Nätverkstest](images/uppgift2/37_vagrant_network_test.png)

*Figur 3. Test av kommunikationen i det privata nätverket.*

## 6. Problem och lösningar

Vid installationen av Vagrant angav jag först fel
lösenord. Problemet löstes genom att köra
installationskommandot igen och ange rätt lösenord.

När klient 1 startades uppstod en portkonflikt.
Vagrant löste detta automatiskt genom att ändra
SSH-porten från 2222 till 2200.

Jag fick även en varning om att Guest Additions
och VirtualBox hade olika versioner. Detta hindrade
inte maskinerna från att starta eller SSH från att fungera.

Eftersom jag hade begränsat diskutrymme valde jag
att starta maskinerna en i taget och kontrollera
det lediga utrymmet mellan starterna.

Samtliga tre maskiner kunde startas och användas
utan att jag behövde ändra lärarens övriga konfiguration. Alltså kunde följa lärarens instroktioner.

## 7. Resultat

Med hjälp av Vagrant skapade jag tre virtuella
maskiner med Oracle Linux, en server och två klienter.

Samtliga maskiner kunde startas och nås via SSH.
De fick även de IP-adresser som angavs i Vagrantfile.

Genom att använda Infrastructure as Code (IaC)
kan jag återskapa samma miljö utan att behöva
konfigurera varje virtuell maskin manuellt.

Lämnade maskinerna på så att de är  förberedda för uppgift 3, där
Ansible ska användas för att automatisera
konfigurationen av NFS-servern och klienterna.
