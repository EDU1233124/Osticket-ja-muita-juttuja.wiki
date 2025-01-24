# OSTicket-sovellus

_OSTicket on palvelyyntöjen hallintaa tarkoitettu avoimen lähden koodin sovllus. Se asennetaan Linux-
virtuaalikoneeseen._

# Hyper-v virtuaalikone
palvelupyyntöjen hallintajärjestelmä asennetaan **Debian 12**-virtuaalikoneeseen. Hyper-v-koneen asetukset 
ilmenevät seuraavasta taulukosta:


Asetus Arvo
Ram        4gb
CPU/Ydin   3klp
Levytila   20gb
Verkko     Natswitch
SecureBoot Microsoft UEFI Cerificate Authority
kiintolevy Helpdesk.yhdx
DVD-asema  `M:\inx\debian-12.7.0-amd64-netinst.iso`

![image](https://github.com/user-attachments/assets/0f075858-3cac-43b5-8f84-b018b22e9609)
 Nimetään virtuaalikone (1) valitaan tallennus sijainti (2) jatka(3)

![image](https://github.com/user-attachments/assets/1830a324-4d06-4136-9232-d6dfd0e31b82)

Nykyaikaiset Käyttöjärjestelmät kannattaa määritellä 2. sukupolven virtuaalikoneille(generation 2)

![image](https://github.com/user-attachments/assets/0f8ff2b3-fc26-499d-ba3a-ea932ab48022)

Määritellään tarvittavan keskusmuistin minimimäärä ja mahdollistetaan muistin kasvatus, tarkista aina asennettavan järjestelmän dokumentaatiosta minimivaatimukset tai suositukset.

![image](https://github.com/user-attachments/assets/843cbdc5-6235-40a2-aea4-14c6a84f671a)

Valitaan tarkoitukseen soveltuva virtuaalikyjin `bridget´ verkko mahdollistaa virtuaalikoneen kytkemisen suoraan  todelliseen lähiverkkoon. virtuaalikoneelle on silloin annettava oikeassa verkossa toimivat IP-asetukset.´NatSwitch´mahdollistaa sen, etä virtuaalikoneella on jokin muu kuin oikean verkon IP-osoite. Kun kone  liikenneö internettiin, sen  IP-osoitteeb tilalle annetaan oikean koneen IP-osoite.`default Switch´-asetutsta voi kokeilla, mikäli  ´NatSwitch´-asetuksella ei saa yhteyttä internettiin.

![image](https://github.com/user-attachments/assets/6770a3d2-3628-472b-b9ce-d5fd6fa7e9c2)

Virtuaalikoneelle määritellään kiintolevy, joka voidaan luoda samalla kuin virtuaalikone (1) tai
virtuaalikone voi käyttää aiemmin luotua levyä(2) tai se voidaan luoda myöhemmin(3)

> :warning: Oletuksena kiintolevyn koko on 127GB, levyn koko OSTicketille voi olla esim 20GB

![image](https://github.com/user-attachments/assets/8420647b-c848-4fcb-8af2-e7048efc9069)

lopuksi määritellään, mistä virtuaalikoneen käyttöjärjestelmän asennusmedia löytyy. Usein on järkevää  valita myöhemmin tapahtuva asennus(1). asennuksen voi tehdä myös oikealta DVD asemalta tai ISO-tiedostosta (2), levykkeeltä (3) tai verkon asennuspalvelimelta (4)
´´´´
Name: Helpdesk
Generation: Generation 2
Memory: 4096 MB
Network: NatSwitch
Hard Disk: D:\Hyper-V\Helpdesk.vhdx (VHDX, dynamically expanding)
Operating System: Will be installed from M:\lnx\Debian\debian-12.7.0-amd64-netinst.iso
´´´´

![image](https://github.com/user-attachments/assets/4821b60e-48d3-4ed6-990a-6a9c09795801)
muuta UEFIksi(1)

> :warning:DVD-asema ei toimi, jos asennusmedia lisätään jälkikäteen. Valitse siis asennusmedian sijainti ennen virtuaalikoneen käynnistämistä

![mmc_2av1v9X4PB](https://github.com/user-attachments/assets/ee28c85d-3294-4fd3-8b25-d249f0a00f9c)

