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