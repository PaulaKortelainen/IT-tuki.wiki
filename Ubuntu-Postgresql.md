# Asennushakemistot ja perusasetukset

Palvelimena käytetään versiota 15 **apt** respositoriota. Asennus suoritetaan komennolla
skriptin avulla, joka löytyy postgresql sivun kautta.

Seuraavassa koodikatkelmassa on keskeiset oletusasetukset

---

## postgresql.conf

Asennuksen jälkeen aktivoidaan kaikki verkkokortit ottamaan vastaan yhteyksiä. Se tehdään muokkaamalla "postgresql.conf" -tiedostoa
sopivalla editorilla esim. **nanolla**. Muokkaus on tehtävä pääkäyttäjänä. Asetustiedostot löytyvät hakemistosta "etc//postgresql/14/main".

"postgresql.conf" -tiedostoon muutetaan kaikki verkkokortit ja poistetaan kommentti merkintä

---

Tiedostoon lisätään kaikkille käyttäjille pääsy kaikkiin tietokantoihin paikallisesta lähiverkosta "192.168.192.0/24

## Tietokannan pääkäyttäjä

Tietokannan pääkäyttäjä luotiin tili ''pgadministrator'' **psql**-komennolla. Komennon suoritus edellyttää impersonointia 'postges'
käyttäjäksi: "sudo -i -u postgres". Tämän jälkeen käynnistetään komentopohjainen sql-tulkki komennolla "psql" Uusi käyttäjätunnus on luotava versio 14:n tukemalla tavalla: "CREATE ROLE pgadministrator PASSWORD 'Q2werty' SUPERUSER INHERIT LOGIN;" Käyttäjänluonnin onnistumisen voi tarkistaa komennolla "\du".

## Paikkatietolaajennus 
Paikkatietojen käsittelyä varten 

## Palomuuriasetukset 

Graafinen palomuurin hallintaohjelma ei välttämättä tee liikenteen sallivaa sääntöä oikein. Säännön voi tehdä terminaalista komennolla: "sudo ufw allow from 192.168.192.0/24 to any port 10000". Terminaalista tehtyjä sääntöjä ei voi muokata graafisesta käyttöliittymästä (Gufw).

# Webmin-hallinta
Palveluiden ja käyttäjien hallintaa varten koneeseen on asennettu **Webmin**-hallintasovellus. Asennus on tehty seuraavan ohjeen mukaisesti:
https://www.digitalocean.com/community/tutorials/how-to-install-webmin-on-ubuntu-20-04

