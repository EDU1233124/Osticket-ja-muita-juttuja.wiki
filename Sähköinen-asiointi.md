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

Lisäyksen voi tehdä  Debian 12 versiossa 

```shell
su -
adduser edu sudo

