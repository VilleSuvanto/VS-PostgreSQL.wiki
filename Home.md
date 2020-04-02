## ## # Peruskäyttöjärjestelmän asennus
Käyttöjärjestelmänä on Debian 10.2. Asennus tehtiin suomeksi, jolloin saatiin maa-asetukset tietokantakäyttöön sopiviksi.

| Asetus | Arvo |
|---|---|
| Host name | postgresql |
| Super user | root |
| Super user password | Q2werty |
| User full name | Ville Suvanto |
| User name | ville |
| User password | Q2werty |
| Desktop Environment | KDE-Plasma |

## VMWare Tools
VMWare Tools -asennus ei onnistu 10.2 versioon puuttuvien kirjastojen takia. Tästä syystä asennettiin open VM Tools.

```
apt-get update
apt-get install open-vm-tools
```
## Sudoers-ryhmän päivitys 
Oma käyttäjätunnus lisättiin super user käyttäjiin
```
su -l
usermod -aG sudo ville
```
# EDB PostgreSQL
Koneeseen asennettiin PostgreSGL versio 11 jakelun viralleseta repositoriosta.

```
apt-get update 
apt-get install postrgesql-11
```
## Asennushakemistot
Tietokantapalvelimen asennushakemisto `usr/share/postgresql/11/`

Asetusten hakemisto on `etc/postgresql/11/main/`

Yhteydet paikalliseen lähiverkkoon on sallittu lisäämällä `pg_hba.conf`-tiedostoon seuraavat rivit.
```
# Allow local area network connections to all databases
host	all				all				192.168.222.0/24		md5
```
Palvelimen varsinainen verkkokortti otetaan käyttöön `pastgresql.conf`-tiedostossa.

Jakelun versiossa ainoastaan loopback-osoite on käytössä. Tiedostoon lisätään rivi.
```
listen-addresses = '*'
``` 

## Pääkäyttäjän määrittely
Asennus ei luo pääkäyttäjälle`postgres` salasanaa. se määritellän seuraavasti.
```
su
su - postgres
psql -c "alter user postgres with password 'password'"
ALTER ROLE
```
## PGadmin 4 pääkäyttötyökalu
Pääkäyttötoimia varten koneeseen asennettiin Pgamin 4 sekä apache 2 wed-palvelin.

Asennuksessa otetaan käyttöön erillinen repositorio ja siihen liityvät salausavaimet:
```
su
apt-get install curl ca-certificates gnupg
curl https://www.postgresql.org/media/keys/ACCC4CF8.asc | apt-key add -
```
Lisäyksen jälkeen muokataan 'pgdg.list* -tiedostoa komennolla:
```
nano /etc/apt/sources.list.d/pgdg.list
```
Tiedostoon lisätään rivi:
```
deb http://apt.postgresql.org/pub/repos/apt/ buster-pgdg main
```
Tiedosto tallennetaan ja suljetaan nano-editori. Web-palvelimen ja pääkäyttötyökalun asennus käynnistetään komennolla:
```
apt-get update
apt-get install pgadmin4  pgadmin4-apache2
```
## PostGis -paikkatietolaajennus
Paikkatietokyselyjen ja funktioiden käyttö edellyttää PostGis-laajennuksen asentamisen.
```
apt-get update
apt install postgis postgresql-11-postgis-2.5
```
 
