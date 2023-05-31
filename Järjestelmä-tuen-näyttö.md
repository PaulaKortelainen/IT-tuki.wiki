# Asensin Linux Ubuntu tietokoneen
Asensin ensin PostGRESQL:n komentokehoitteilla Ubuntu käyttöjärjestelmään

```
sudo apt update

sudo apt install postgresql postgresql-contrib

sudo systemctl start postgresql.service

sudo -i -u postgres

psql

\q

exit

sudo -u postgres psql

\q

createuser --interactive

sudo -u postgres createuser --interactive

Output
Enter name of role to add: admin
Shall the new role be a superuser? (y/n) y

createdb admin

postgres createdb admin

sudo adduser admin

sudo -i -u admin

psql

sudo -u admin psql

psql -d postgres

\conninfo 

```

Seuraavaksi asensin PostGIS:n komentokehoitteilla Ubuntuun myös

# Päivitetään järjestelmä

```
sudo apt update
sudo apt -y upgrade

```

# Uudelleen käynnistys on tarpeen

```
sudo reboot

```

# Lisää PostgreSQL repositorioksi

```
sudo apt -y install gnupg2
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -


echo "deb http://apt.postgresql.org/pub/repos/apt/ `lsb_release -cs`-pgdg main" |sudo tee  /etc/apt/sources.list.d/pgdg.list

```

# PostGRESQL konfiguraatio


```
nano etc/postgresql/12/main

Muunna kaikki verkkokortit 

# Asennetaan PostGIS Ubuntuun


## Päivitä käyttöjärjestelmä


```

sudo apt update
sudo apt install postgis postgresql-12-postgis-3


```
## Käynnistä uudelleen
```
sudo reboot

```

# Lisää PostgreSQL repositorioksi

```
sudo apt -y install gnupg2
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -

echo "deb http://apt.postgresql.org/pub/repos/apt/ `lsb_release -cs`-pgdg main" |sudo tee  /etc/apt/sources.list.d/pgdg.list

```
# Asenna PostGIS Ubuntuun

sudo -i -u postgres

-bash-4.2$ createuser postgis_test
-bash-4.2$ createdb postgis_db -O postgis_test

-bash-4.2$ psql -d postgis_db
psql (11.5 (Debian 11.5-3.pgdg100+1))
Type "help" for help.

postgis_db=# CREATE EXTENSION postgis;
CREATE EXTENSION

GRANT ALL PRIVILIGES ON DATABASE TO Mansikka 

postgis_db=# SELECT PostGIS_version();
            postgis_version            
---------------------------------------
 3.5 USE_GEOS=1 USE_PROJ=1 USE_STATS=1
(1 row)
```


# Tämän jälkeen asensin Windows 10 työaseman 

Tein Excel taulukon loppuun liittyen niihin AD:n käyttäjiin

Tallensin sen Excel taulukko muodossa sekä csv tiedostona

Asensin Microsoft SQL Serverin 

Liitettiin koneet bridged verkko asetuksiin

Asennettiin Qgis työasemaan

Asennettiin WebODM

Asennettiin myös Mirsosoft SQL server management studio työasemaan

Lisättiin käyttäjät csv tiedostosta AD:iin


