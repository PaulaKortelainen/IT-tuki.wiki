# Järjestelmätuen ympäristö

Palvelimet on toteutettu virtualisoituna **VMWare**-alustalle. Sen rakenne on seuraava:


![Verkkokaavio](https://github.com/PaulaKortelainen/IT-tuki/blob/main/docs/Pictures/JTVerkko.drawio.png)

## JTAD1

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

### Asennetut roolit

Kone on metsän ensimmäinen kontrolleri. Siinä on seuraavat roolit

1. Active Directory Domain Services
2. Domain Name Services

ADDS:n asetukset ovat seuraavat:


``` powershell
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
Allow connections from local area network
host	all		all		192.168.192.0/24	scram-sha-256
```

## Taustapalvelimet
Kuormituksen tasausta varten luotiin 2 kpl Apache 2 -webpalvelimia. Ensimmäisessä palvelimessa käyttöjärjestelmänä on Debian 11 ja toisessa Linux Mint 21 Vanessa. Apache 2 -palvelinten konfiguraatiotiedostojen ja www root -hakemistojen polut ilmenevät seuraavasta taulukosta:

| Palvelin | Hakemisto tai tiedosto | Polku |
|---|---|---|
www1 | www root | var/www/html
www1 | apache2.conf | /etc/apache2/apache2
www2 | www root | var/www/html
www2 | 

# Java-pohjaiset web-palvelut
Apache on luonut Java sovelluksia tukevan Tomcat web-palvelimen. 

## Tomcat
Paikkatietojen jakamiseen ja karttojen katseluun käytetään usein GeoServer-palvelinta. Sen voi asentaa suoraan tai lisätä sen Tomcat sovelluksena. Seuraavassa esimerkissä on asennusohje Tomcat 9 palvelimeeen. Alkuperäinen ohje on ladattavissa osoitteesta.

<role rolename="admin"/>
<role rolename="admin-gui"/>
<role rolename="manager"/>
<role rolename="manager-gui"/>

<user username="mikav" password="Q2werty" roles="admin.admin-gui,manager,manager-gui"/>

Asetusten tekemisen jälkeen konfiguraatio ladataan uudella komennolla: sudo systemctl restart tomcat9 .
Tässä versiossa pääkäyttösivujen komponentit asennetaan erikseen komennolla: sudo apt install tomcat9-admin
Tämän jälkeen voi avata hallintaistunnon osoitteesta: `localhost:8080/manager/html`.

## Geoserver
Geoserver on Java-servelet-pohjainen palvelin erilaisten karttojen tallentamiseen web-pohjaiseen esittämiseen. Sen voi ladata **var**-tiedostona
osoitteesta https://geoserver.org/release/maintain/ ja purkaa Tomcat-palvelimeen `/var/lib/tomcat9/webapps` -hakemistoon. Tiedosto tulee **zip**-pakattuna, koska sitä käytetään myös Windows-pohjaisissa Tomcat-palvelimissa. Debianissa ei ole vakiona `unzip`-sovellusta, vaan se on ensin asennettava komennolla `sudo apt install unzip`. Purkaminen pitää suorittaa pääkäyttöoikeuksin: `sudo unzip geoserver-2.21.4.war.zip *.war -d
/var/lib/tomcat9/webapps`. 

Tämä saattaa kestää jonkin aikaa. Sovellus voidaan avata osoitteesta `localhost:8080/geoserver`