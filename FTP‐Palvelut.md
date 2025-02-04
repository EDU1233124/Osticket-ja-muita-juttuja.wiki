# Ylläpitäjän tiedostojen siirto
Ylläpitäjä ei yleensä ole IT-ammattilainen, jolloi webmin saattaa olla liian monimutkainen sovellus.
Sivujen siirtoa varten asennettiin SFTP-palvelihn.

Suojattu FTP-siirto (SFTP) edellyttää SSH-palvelun asentamisen. Se on asennettu koneeseen perusasennukseen yhteydessä. Jos asennus puuttuu, katso https://www.linuxtechi.com/setup-sftp-server-on-debian/.Asennuksen voi varmistaa komennolla `systemctl status sshd`.

FTP-palvelimen käyttöoikeuksien määrittely helpottuu, kun ne annetaan ryhmälle. Ryhmän voi luoda esim. seuraavasti: `groupadd contentcreators

Seuraavaksi luodaan käyttäjätunnus ja liitetään se tähän ryhmään. Tyypillisesti käyttäjä ainoastaan siirtää tiedostoja omalta työasemaltaan palvelimemlle, jolloin hänelle luodaan tunnus, jolla ei voi kirjautua suoraan palvelimelle.

`useradd -m -G contentcreators -s /usr/sbin/nologin creator1` . Seuraavaksi määritellään salasana ko.
käyttäjälle komennoilla `passwd creator1` ja annetaan salanaksi Q2werty

#Restric commands to SFTP only
ForceCommand internal.sftp

# Allow client to pass locale environment variables
AcceptEnv LANG LC_*

# override default of no subsystems
#Subsystem      sftp    /usr/lib/openssh/sftp-server
Subsystem sftp internal-sft
p
# Example of overriding settings on a per-user basis
#Match User anoncvs
#       X11Forwarding no
#       AllowTcpForwarding no
#       PermitTTY no
#       ForceCommand cvs server

# Add group contentcreators to settings
Match Group contentcreators
