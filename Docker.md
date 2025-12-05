# Docker

Asennetaan Docker [virallisen "Install using the apt repository"-ohjeen mukaan](https://docs.docker.com/engine/install/debian/#install-using-the-repository). Muista tehdä otsikon alta kaikki kohdat ykkösestä kolmoseen.

Lisätään käyttäjä `docker`-ryhmään ja kirjataan käyttäjä `newgrp`:llä kyseiseen ryhmään sisään (tällä välttää koneen uudelleenkäynnistyksen):
```
sudo usermod -aG docker $USER
newgrp docker
```
