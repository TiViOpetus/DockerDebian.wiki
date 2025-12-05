Asennetaan Debian 13 WWW-serverillä.

Poista näytön lukitus asetuksista: _Power &rarr; Automatic screen blank_ sekä _Privacy & Security &rarr; Automatic Screen Lock_ tai
```bash
gsettings set org.gnome.desktop.session idle-delay 0
gsettings set org.gnome.desktop.screensaver lock-enabled false
```

Lisää käyttäjä sudoers-ryhmään:
```ShellSession
$ su -
# usermod -aG sudo user
# exit
$
```

Kirjaudu ulos ja takaisin sisään, tai käynnistä kone uudelleen (varmempi), jotta ryhmän jäsenyys tulee voimaan.

Varmistetaan, että järjestelmä on ajan tasalla:
```bash
sudo apt update && sudo apt upgrade
```

## PHP:n asennus

Asennetaan php, sen apache-moduuli sekä php:n postgresql-moduuli.

```
sudo apt install php php-pq libapache2-mod-php
```

## Adminer

Annetaan käyttäjälle omistusoikeus `/var/www/html`:ään:
```
sudo chown $USER:$USER /var/www/html
```

Siirrytään kyseiseen hakemistoon:
```
cd /var/www/html
```

Ladataan tuorein adminer [kopioimalla täältä ylin linkki](https://www.adminer.org/en/#download), esim:
```
wget -O adminer.php https://github.com/vrana/adminer/releases/download/v5.4.1/adminer-5.4.1.php
```

Nyt adminerin pitäisi olla käytössä `http://localhost/adminer.php`-osoitteessa.

## Docker

Asennetaan Docker [virallisten "Install using the apt repository"-ohjeen mukaan](https://docs.docker.com/engine/install/debian/#install-using-the-repository). Muista tehdä otsikon alta kaikki kohdat ykkösestä kolmoseen.

