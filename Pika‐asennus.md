# Tiivistetyt asennusohjeet
Jos palvelinta ollaan asentamassa aiemmin luotuun virtuaalikoneeseen, asennus voidaan tehdä tämän tiivistetyn ohjeen mukaisesti. Ohjeessa ne tehdään `sudo`-komennon avulla

## Käyttäjän luominen
Tehdään ensimmäisestä käyttäjästä `sudoers`-ryhmän jäsen. Jos olet kirjautunut pääkäyttötunnuksella (`root`), voit tehdä luonnin suoraan. Jos olet tavallisena käyttäjänä, vaihda pääkäyttäjäksi ensin. Korvaa `user` käyttämälläsi tunnuksella.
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
sudo apt install python3-pip
```

```
apt install python3-venv
```

## Tietokannan luonti
Aseta `postgres`-käyttäjän salasana
```
sudo passwd postgres
```

Vaihda käyttäjäksi postgres
```
sudo su postgres
```

Käynnistä SQL-tulkki
```
psql
```

Luo tietokanta varasto ja käyttäjä stockuser sekä määrittele käyttöoikeudet:
```sql
CREATE USER stockuser WITH PASSWORD 'Q2werty7';
CREATE DATABASE varasto;
ALTER DATABASE varasto OWNER TO stockuser;
GRANT ALL PRIVILEGES ON DATABASE varasto TO postgres;
```

Poistu tulkista ja palaa takaisin ensimmäiseksi käyttäjäksi
```sql
\q
exit
exit
```

## Repositorion kloonaus
Varmista, että olet ensimmäisenä käyttäjänä (user) kotihakemistossa.

Koloonaa **Githubista** sovelluksen repositorio
```
git clone https://github.com/dildorababaerova/varasto
```

Siirry `varasto`-hakemistoon.
```
cd varasto
```

## Virtuaaliympäristön luonti
Luo Python-virtuaaliympäristö:
```
python3 -m venv .venv
```

Aktivoi virtuaaliympäristö:
```
source .venv/bin/activate
```

## Django


## Staattiset elementit

## Gunicorn-asennus

## Palveluiden automaattinen käynnistys

# NGINX-konfiguraatio
