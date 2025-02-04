# sähköinen asiointi
Yritys myy ja markkinoi sähköisiä paikkatietopalveluita. Niitä tuotetaan useilla eri tekniikoilla . 
yhteistä niille on se, että asiakas käyttää niitä selaimen avulla. palveluihin päästään yritykseb web-sivustolta. palveluita tuottavat palvelimet halutaan suojata suoralta käytöltä. asiakkaat eivät koskaan pääse niihin intenetistä käsin. Liikenne sallitaan ainoastaan edustapalvelimena toimivalle **NGINX**-web palvelimelle
## NGINX-palvelin
Palvelin luodaan **HyperV**-virtuaalikoneelle, jonka käyttöjärjestelmä on **Debian 12**.
  
virtuaalikoneen asetusten yhteenveto
![mmc_3NV5m4PCKy](https://github.com/user-attachments/assets/fc3515e9-20f0-4604-80c8-aee38be5f30b)

Koneelle määritellään kiinteä IP-osoite `192.168.222.80/24` . Muut asetukset ilmenvät seuraavasta taulukosta
| asetus |
Reititin |192.168.222.1
DNS-palvelin 1 | 10.66.0.2
DSN-palvelin 2 | 10.66.0.3


Koneen palveluihin lisättiin  **SSH**-Palvelin. muutoin asnnus tehtiin oletusasetuksin

Koneen asennuksen jälkeen lisättiin ensimmäinen kääyttäjä sudoers-ryhmään

Lisäyksen voi tehdä  Debian 12 versiossa useilla eri tavoilla https://docs.vultr.com/how-to-install-nginx-webserver-on-debian-12

```shell
su -
adduser edu sudo

###NGINX_palvelun asennus 

Web-palvelu asennetaan seuraavia komentoja käyttämällä
` apt update
` apt install nginx
`systemctl enable nginx 
```
viimeinen komento tekee web-palvelimesta automaattisesti käynistyvän  `systemctl`-komennoilla
käynnistetään ja sammutetaan palveluita

* `systemctl status nginx`näyttää palvelimen tilan ja sen käyttämät resurssit
* `systemctl stop nginx`pysäyttää palvelimen 
* `systemctl start nginx`käynnistää palvelimen
* `systemctl restart nginx`käynnistää palvelimen uudelleen . käytetään päivitysten yhteydessä.

### Webmin-hallinta
Sivujen päivittämistä ja tiedostojen siirtoa helpottamaan asennettiin **Webmin** sovellus:
curl -o setup-repos.sh https://raw.githubusercontent.com/webmin/webmin/master/setup-repos.sh

```shell 
apt install curl
curl -o setup-repos.sh https://raw.githubusercontent.com/webmin/webmin/master/setup-repos.sh
sh setup-repos.sh
apt-get install  --install-recomends webmin usermin
systemctl enable webmin
systemctl start nginx
systemctl status nginx
```
webmin-palvekuubn päästään todellisen koneen selaimella osoitteessa `http://192.168.222.80:10000`
palveluun voi kirjautua pääkäyttötunnuksella `root`. työkalun avulla voidaan suorittaa palvelimen pääkäyttöön liittyvät tehtävät graafisesta käyttöliittymästä käsin. 
web-sivujen päivitykseen voidaan käyttää ohjelman `Tools`-ryhmästä löytyvää File Manager-työkalulla. NGINX-palvelimen sivut sijaitsevat hakemistossa `var/www/html`. Alkuperäisen index.nginx-debian.html-tiedoston voi nimetä uudelleen esim. `old.index.nginx-debian.html`, jolloin sitä ei enää käsitellä aloitussivuna. Tämän jälkeen kansioon tuodaan uusi aloitussivu `index.html` ja kansio assets, jossa on mm. sivuston kuvat.

