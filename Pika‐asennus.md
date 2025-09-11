# Tiivistetyt asennusohjeet
Jos palvelinta ollaan asentamassa aiemmin luotuun virtuaalikoneeseen, asennus voidaan tehdä tämän tiivistetyn ohjeen mukaisesti. Ohjeessa ne tehdään `sudo`-komennon avulla

## Käyttäjän luominen
Tehdään ensimmäisestä käyttäjästä `sudoers`-ryhmän jäsen. Jos olet kirjautunut pääkäyttötunnuksella `(root)`, voit tehdä luonnin suoraan. Jos olet tavallisena käyttäjänä, vaihda pääkäyttäjäksi ensin. Korvaa `user` käyttämälläsi tunnuksella.
```shell
su -l
usermod -aG sudo user
```
Käynnistä kone uudelleen ja kirjaudu ensimmäisen käyttäjän tunnuksella.

## Tarvittavien pakettien asennus
```
sudo apt-get install postgres postgres-contrib
```

```
sudo apt-get install nginx
```

```
sudo apt install git
```

```
sudo apt install
```

## Tietokannan luonti

## Repositorion kloonaus

## Virtuaaliympäristön luonti

## Migraatio

## Staattiset elementit

## Gunicorn-asennus

## Palveluiden automaattinen käynnistys

# NGINX-konfiguraatio
