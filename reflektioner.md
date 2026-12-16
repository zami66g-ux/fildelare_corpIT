 Reflektioner - Fildelaren CorpIT

## 2026-12-09 - Uppgift 0

### Kunskap
- Ett repository på Github skapdes och klonade det till min värddator.
- Repositoryt ligger på värddatorn då Vargant och Ansible ska köras därifrån.
- Därefter skapades en .gitignore för undgå att onödiga filer laddas upp till GitHub.


### Beränkande 
- Utgick från Vim-mallen som Kokchun deladen på Discord 23/11.
- Ladde till .vargant/ och .env enligt labbinstruktioner.
- Ladde ocskå till -DS_Store eftersom jag använder macOS.

## 2026-12-10 - Uppgift 1

### Kunskap

- Jag har lärt mig hur NFS fungerar och hur flera Linuxmaskiner kan använda samma delade mapp.
- Jag har lärt mig hur gruppbehörigheter och SetGID fungerar.
- Jag har lärt mig hur /etc/fstab används för automatisk montering.

### Svårigheter

- Det svåraste var att få nätverket och SSH-anslutningen att fungera.
- Jag löste nätverksproblemet genom att använda mobilens internetdelning.
- Jag hade begränsat diskutrymme och valde därför Linked Clone för klienterna.

### Överväganden

- Jag utgick från Kokchuns föreläsning om NFS.
- Jag valde att begränsa åtkomsten till klienternas IP-adresser istället för hela nätverket.
- Jag använde AI som stöd för att få nätverket och SSH-anslutningen att fungera då jag hade samma problem på Linux1.

## 2026-12-11 - Uppgift 2

### Kunskap

- Jag har lärt mig hur Vagrant fungerar och hur man kan skapa flera virtuella maskiner med hjälp av en Vagrantfile.
- Jag har lärt mig skillnaden mellan Vagrant och VirtualBox.
- Jag har fått en bättre förståelse för Infrastructure as Code (IaC).

### Svårigheter

- Jag hade först problem med lösenordet vid installationen av Vagrant.
- Det uppstod en portkonflikt som Vagrant löste automatiskt.

### Överväganden

- Jag utgick från Kokchuns föreläsning om Vagrant.
- Jag använde lärarens Vagrantfile och anpassade den för att skapa en till klient.
- Eftersom jag hade begränsat diskutrymme valde jag att starta en maskin i taget.


## 2026-12-16 - Uppgift 3

### Kunskap

- Jag har lärt mig hur Ansible kan automatisera konfigurationen av flera Linuxmaskiner.
- Jag förstår skillnaden mellan inventory och playbook.
- Jag har fått en bättre förståelse för ACL, SetGID och gruppbehörigheter.
- Jag har lärt mig vad idempotens innebär och testat det i praktiken.

### Svårigheter

- Att förstå hur variablerna i inventory används i playbooken.
- Att anpassa lärarens exempel från en till två klienter.
- Att förstå varningarna under körningen.
- Fick stöd av AI för att dels förstå variblerna.

### Överväganden

- Jag utgick från Kokchuns föreläsning 11 om Ansible och behöll lärarens kodstruktur.
- Jag valde att ge båda klienterna åtkomst genom deras specifika IP-adresser.
- Jag fortsatte använda Vim för att utveckla mina kunskaper i terminalen.
- Jag testade idempotens genom att köra samma playbook två gånger.
- Brandväggsuppgiften hoppades över eftersom villkoret för en aktiv firewalld inte uppfylldes.


## 2026-12-11 - Uppgift 4

### Kunskap
- Jag har lärt mig hur Samba fungerar och hur Mac och Linux kan använda samma delade mapp.
- Jag har lärt mig hur Samba-användare och lösenord fungerar.
- Jag har fått en bättre förståelse för SELinux och brandväggar.
- Jag har sett hur SetGID fungerar även när filer skapas via Samba.

### Svårigheter
- Till en början fungerade inte inloggningen från Mac.
- Jag testade inloggningen lokalt med smbclient och kunde sedan ansluta via Finder.
- Jag behövde ändra SELinux-kontexten för att Samba skulle få tillgång till mappen.

### Överväganden
- Jag valde att använda den befintliga NFS-servern istället för att skapa en ny virtuell maskin.
- Jag behöll SELinux aktiverat och tillät inte gäståtkomst av säkerhetsskäl.
- Jag byggde vidare på Kokchuns föreläsning 09 om NFS, framför allt hantering av tjänster, brandvägg och gruppbehörigheter.
- Jag använde AI som stöd vid installation, konfiguration och felsökning av Samba, eftersom detta inte har gåtts igenom i kursen och läraren tillåter AI i denna uppgift.
- Jag testade att Samba och NFS fungerade tillsammans genom att skapa en fil från Mac och läsa den från Linuxklienterna.

## 2026-12-11 - Uppgift 5

### Kunskap
- Jag har lärt mig hur en README kan användas för att ge en tydlig överblick över ett projekt.

### Svårigheter
- Att välja ut den viktigaste informationen utan att upprepa den detaljerade dokumentationen.

### Överväganden
- Jag utgick från Kokchuns uppgiftsbeskrivning och valde att hålla README kort och tydlig.
- Jag valde skärmbilder som visar de viktigaste resultaten.
- Jag kompletterar avsnittet om Ansible när uppgift 3 är genomförd.


