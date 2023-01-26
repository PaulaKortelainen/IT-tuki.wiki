# Järjestelmätuen ympäristö

Palvelimet on toteutettu virtualisoituna **VMWare**-alustalle. Sen rakenne on seuraava:


![JTVerkko drawio](https://user-images.githubusercontent.com/115140923/212892629-44dddca1-f59b-403f-8f30-345a060967e1.png)

# # JTAD1

Järjestelmän ensimmäinen hakemistopalvelin on nimeltään _jtad1.sysmaintenance.intra_ ja sillä on kiinteä ip-osoite *192.168.196.10* .

Laiteasetukset ilmenevät seuraavasta taulukosta:

| Asetus | Arvo | 
|---|---|
Keskusmuisti | 4 GB
Ytimet | 4
Levytila | 60 GB
Verkkokortti | Host only VMNet 2

Käyttöjärjestelmänä on Windows Server 2022 standard.

| Asetus | Arvo
|---|---|
Device name	JTAD1
Processor	Intel(R) Core(TM) i5-9500 CPU @ 3.00GHz   3.00 GHz  (4 processors)
Installed RAM	4,00 GB
Device ID	218211F6-E347-4415-9230-F2810133F766
Product ID	00454-10000-00001-AA205
System type	64-bit operating system, x64-based processor

# # # Asennetut roolit

Kone on metsän ensimmäinen kontrolleri. Siinä on seuraavat roolit

1. Active Directory Domain Services
2. Domain Name Services

ADDS:n asetukset ovat seuraavat:


--- powershell

---
#
# Windows PowerShell script for AD DS Deployment
#

Import-Module ADDSDeployment
Install-ADDSForest `
-CreateDnsDelegation:$false `
-DatabasePath "C:\Windows\NTDS" `
-DomainMode "WinThreshold" `
-DomainName "sysmaintenance.intra" `
-DomainNetbiosName "SYSMAINTENANCE" `
-ForestMode "WinThreshold" `
-InstallDns:$true `
-LogPath "C:\Windows\NTDS" `
-NoRebootOnCompletion:$false `
-SysvolPath "C:\Windows\SYSVOL" `
-Force:$true
```
AD:n palautuksen salasana: Q2werty

AD-asennus luo myös DNS-palvelimen siihen lisätään **forwarder** asetukset luokan DNS-palvelimiin

Forwarder-palvelimina toimivat Rasekon sisäiset DNS-palvelimet: 10.06.0.3 ja 10.66.0.2

Manuaalisesti rekisteröidyt osoitteet:

| DNS-Nimi   | IP-Osoite      |
|------------|----------------|
| JTAD-1     | 192.168.192.10 |
| JTAD-2     | 192.168.192.11 |
| linuxtesti | 

# PostgreSQL-tietokantapalvelin
**ADMINWS**-koneeseen on asennettu PostgreSQL 15 **EDB**-jakeluna. Palvelimeen tehtiin seuraavat asetukset:

* Datahakemisto C:\Program Files\PostgreSQL\15\data
* Windows-palvelutunnus postgres
* Pääkäyttäjä postgres
* Salasana Q2werty
* TCP-portti 5432
* PGBouncher-portti 6432
* PGagentti
* PostGIS-laajennus
* Ajurit: JDBC, ODBC 64 b sekä .net

Palvelua varten DNS-palvelimelle luotiin aliastietue `postgresgl.sysmaintenance.intra.`

Palvelimeen sallitaan liikenne kaikista verkon `192.168.192.0/24` osoitteista. Windows-palomuuriin on tehty 
sääntö, joka sallii liikenteen TCP-porttiin 5432 kaikista IP-osoitteista.

Yhteyksien sallimiseksi `pg_hba.conf` tiedostoon lisättiin sääntö:

``` 
![image](https://user-images.githubusercontent.com/115140923/214818682-f1559f5b-df46-4e94-9ed4-c78195d19ea3.png)

```

```
![image](https://user-images.githubusercontent.com/115140923/214819259-7bb7331f-3906-4c20-affa-9c37697db37f.png)

```
![image](https://user-images.githubusercontent.com/115140923/214819616-666a6b69-0519-4351-a99f-500a5aa992a0.png)

```
