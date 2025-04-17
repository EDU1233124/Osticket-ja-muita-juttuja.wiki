# PostgreSQL
Web-palvelimen taustapalveluiden tuottamiseen tarvitaan tietokantapalvelin **PostgredSQL** ja sen 
**PostGIS**-laajennus ovat useimpien paikkatietoja tarjoavien sovellusten taustalla. PostgreSQL-palvelimne
voi asentaa Webmin-hallintasovelluksen avulla. ainoastaan pääkäyttäjän salasana pitää määritellä erikseen joko komentoriviltä tai usermin-työkalulla.

Palvelimen asennus käynistetään avaamalla `Un-used modules`ja valitsemalla sieltä PostgreSQL Server.
asennuksen jälkeen lisätään vielä mahdolliset puuttuvat `perl`-moduulit, jos asennus ilmoittaa niiden puuttuvan. ilmoituskentässä on painike, joka suorittaa niiden asenuksen.

Tämän jälkeen annetaan pääkäyttötunnukselle `postgres`salasanaksi Esim `Q2werty` ja tallennetaan käyttäjätiedot. ulkopuoliset yhteydet sallitaan `Allowed Host`-painikkeella lisäämällä verkko 192.168.222.0/24 sallitujen koneiden listaan.
![firefox_2KJ22CRjgx](https://github.com/user-attachments/assets/1db17dd1-3d37-4563-8d63-b37d4006c5fc)


 Kaikkikäyttäjät pääsevät näistä osoitteista kaikkiin tietokantoihin
ja salasanat salakirjoitetaan MD5-algoritmilla (Message Digest Version 5).tämä luo rivin `Host all all 192.168.222.0/24 md5`tiedostoon `pg_hba.conf`.
PostgreSQW v. 15 ei kuitenkaan kuuntele oletuksena muita verkkokortteja kuin `127.0.0.1`-korttia. Jos halutaan, että kone kuuntelee kaikkia verkkokortteja 
lisätään rivi `listen_addresses = '*' `tiedostoon `postgresql.conf`. Debian-asennuksessa tiedosto löytyy `/etc/postgresql/15/main`. -hakemistossa
![firefox_c3kM9RMHJt](https://github.com/user-attachments/assets/0dae86f4-4d9d-44c5-a315-8f8947be6cb2)

HUOM!!! kun `.conf -tiedostoja on muokattu,palvelin on käynistettä uudelleen webmini stop ja star painikkeiden avulla

# Hallintatyökalujen asentaminen

Windows-asemaan asennetaan **PG admin4 [tästä osoitteesta](https://www.pgadmin.org/download/pgadmin-4-windows/).
Jos koneessa on ennestään hallinta ohjelma se kannattaa poistaa kokonaisuudessaan ennen uuden version asentamista.
suunnittelua varten asennetaan sql power architect - sovellus [tästä linkistä](https://bestofbi.com/architect-download/).koska itse palvelin on asennettu debian -alustalle tarvitaan Windows-ajurit. Java Database connector (JDBC)** ajurit mahdollistavat SQL power Artcitech -sovelluksen ja dBeaver** -monitietokantasovelluksen käyttämisen. Ajurit ladataan [Tästä](https://jdbc.postgresql.org/download/)

## PG Admin
PG Admin on ilmainen hallintatyökalu PostgreSQL-tietokantapalvelinten hallintaan. Sovelluksessa on runsaasti virheitä ja siitä syystä sitä kannattaa päivittää aina, kun ojelma ilmoittaa uudesta päivityksestä. Tietokantayhteyden määritittely näyttää seuraavalta

Hallintaohjelma piilottaa hakemistopuun oletuksena. sitätarvitaan kuitenkin kyselyissä tietokantaobjektien tuomisessa kyselyikkunaan. seb saa näkyviin muuttamalla asetukisa `file - preferences- Miscelanous - user Interfaces - layout - Classic`.

## SQL power architect 
Sovelukseen on alussa  lisättävä JDBC-ajurit lisätään ´.jar´-tiedostoina. lisäystä tapahtuu valikkoriviltä  ´`Connection - Connection manager -JDBC Drivers`. Ajureiden  lisäyksen jälkeen luodaan yhteys tietokantapalvelimeen  connection manager työkalulla 
Tähän kuva
testaa aina luomisen jälkeen että yhteys toimii (test connection napilla) jdbc ajurit löytyy[postgresql.org](https://jdbc.postgresql.org/download/)
.Jos tietokanta palvelin  asennetaan **Windows-alustalle** ajurit asennetaan palvelimen asennusohjelman **Stack Builder** avulla. Jos asennusohjelmaa ei käytetä ajurit on asennettava käsin. ajurien latauslinkit ilmenevät seuraavasta taulukosta:
| Ajurit | Latausosoite |
|---|---|
Java Databse Connector (JDBC) | https://jdbc.postgresql.org/download/
.net (npgsql) | https://github.com/npgsql/npgsql/releases
Open Database Connector (ODBC) |https://www.postgresql.org/ftp/odbc/releases/REL-17_00_0004/


## DBeaver
yhteys tietokantaan luodaan painike valikon "töpseli" painikkeen avulla. Tietokannan tyypiksi valitaan  PostgreSQL ja annetaan tietokannan yhteystiedot

![image](https://github.com/user-attachments/assets/2616120b-ba98-43c2-92f7-65214238c06e)

valitsemalla `show all databases`-ruudun  yhteys  näytää palvelimen kaikki tietokannat. Yhteyden toiminta varmistetaan  `Test Connection`- painikkeella.

## Käyttöoikeudet
Tietokantatoihin liittyviä käyttöoikeuksia voidaan määritellä sekö komentopohjaisesti että pg admin ja dbeaver -sovelluksien graafisista käyttöliittymistä. PostgreSQL:n käyttäjähallinta on erittäin pelkistetty. käyttäjästä ja käyttäjäryhmästä käytetään termiä **rooliÄÄ (role).Jos roolin avulla voi kirjautua, kyseessä on käyttäjätunnus (user,login). Jos roolilla ei ole kirjautuimisminaisuutta SE ON RYHMÄ

![image](https://github.com/user-attachments/assets/e8b0fd07-b54b-48ac-8a12-bfd336ff0560)

Kuvan yläosassa olevat oikeudet mahdollistavat pääkäyttöoikeuksien antamisen (Super User). grete ROle oikeuden omaava käyttäjä voi tehdä uusia käyttäjätunnuksia ja ryhmiä. Create Database -oikeudet omaava käyttäjä voi luoda itseomia tietokantoja palvelimelle.Tietokannan luoja on ns.`OWNER`Jolla on tietokantaan taydet oikeudet. Replication oikeudet omaava käyttäjä voi tehdä tietokannasta kopioita toiselle tietokantapalvelimelle. Yleensä tämä oikeus antaa myös oikeuden  tehdä varmuuskopiointiua tietokannasta. Bybass RLS -oikeudet mahdollistaa rivikohtaisten (Row level Security) käyttöikeusasetusten ohittamisen

Sekä käyttäjälle että ryhmälle voidaan määritellä käyttöoikeuksia eri tietokantaobjekteihin. oikeudet ilmenevät seuraavasta taulukosta:

| Nimitys | Oikeus |
|---|---|
`select` | Lukea tiedot
`INSERT` | Lisätä tiedot
`USAGE`| Proseduurien ja fuktioiden suoritus
`UPDATE` | Muokata tiedot
`DELETE` | Poistaa tiedot
`TRUNCATE` | Poistaa kaikki tiedot
`CREATE` | Luoda tietokantaobjetit
`GRANT`| Myöntää oikeuksia
`REFERENCES`| määritellä relaatioobjektit
`TRIGGER`| käyttää liipaisinta

> :bulb: >Termi `TRUNCATE`voi virheilmotuksissa myös tarkoittaa sitä, että syötetty tieto ei mahdu sille varattuun tilaan taulussa. Truncate -> Katkaista.

Käyttöoikeudet kannattaa ensisijaisesti  määritellä käyttäjäryhmille  (roolleille, joilla ei ole Can login -oikeutta) ja liittää sitten yksittäiset käyttäjät näihin ryhmiin. DBeaver ei kuitenkaan tarjoa mahdollisuutta käyttäjien ryhmään lisääminen, vaan se on tehtävä PGAdmin sovelluksessa

![image](https://github.com/user-attachments/assets/990b94e9-f6bb-46c1-825d-f0c4f8f03b26)

Jos käyttäjä on  jo luotu DBeaver ohjelmassa, käyttäjätunnuns avataan PGAdmin-sovelluksessa ja sitä päästään muokkaamaan valitsemalla ominaisuudet(properties)hiiren 2-painikkeella. Ryhmäjäsenyydet ovat muokattavissa  **mermbership** välilehdessä.

### Harjoitus
Laiterekisteriä käyttävät sekä organisaation tietotekniset palvelut, johto ja taloushallinto. Luo ryhmät näitä ostoja varten. tarvittavat käyttöoikeudet ilmenevät seuraavasta taulukosta

| Rooli | Kohde | Oikeudet |
|---|---|---|
Tietotekniset palvelut | Kaikki Taulut | RWM |
Johto | Kaikki Taulut | r
Taloushallinto | Laite-taulut,laitetyypit-taulu |R
Liisa lipevä | Kaikki taulut | RD

Oikeuslyhenteet:
*R (Read) lukuoikeus
*W (write) Kirjoitus oikeus
*M (Modify) muokkaus oikeus
*D (delete) poisto oikeus

joissakin yhteyksissä käytetään myös lyhennettä CRUD, jossa  C on Create (luonti), R read (luku), U update (päivitys/muokkaus), D delete (poista)

Luo seuraavat käyttäjät:

| Käyttäjä | Ryhmät joihin kuuluu |
|---|---|
Jakke häynä | Tietotekniset palvelut
Calle keckelberg | Tietotekniset palvelut
Harri herkkäusko | Johto
Assi Kalma | Taloushallinto johto
Tuittu Kiukkunen | Taloushallinto
Liisa Lipevä | osastosihteeri, Tietotekniset Palvelut

