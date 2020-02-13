# Peruskäyttöjärjestelmän asennus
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
# EDB PostgreSQL
Koneeseen asennettiin PostgreSGL versio 11 jakelun viralleseta repositoriosta.

```
apt-get updeate 
apt-get install postresql-11
```
 
