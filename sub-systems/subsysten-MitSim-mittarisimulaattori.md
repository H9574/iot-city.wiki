![IoTitude Logo](http://student.labranet.jamk.fi/~H9142/cf2016/IoTinity_logos/IoTitude_logo.png "IoTitude Logo")


# Alijärjestelmä MitSim-mittarisimulaattori

* Ominaisuuden vastuuhenkilö: Marko Rintamäki
* Status (Draft/Hyväksytty)

## Kuvaus

MitSim-simulaattorin avulla luodaan luentajärjestelmälle liikennettä virtuaalisista mittaripaikoista. Tavoitteena on simuloida useampia mittaripisteitä luomalla erillisiä prosesseja, jotka ottavat yhteyttä KAA-luentajärjestelmään. 
Simulaattori suunniteltaessa on otettava huomioon mahdolliuus yhdistää City Skylines-pelin API ja MitSim-simulaattori. Tämän yhdistelmän avulla voidaan ajaa virtuaalista peliympäristöä, kerätä siitä mittaustietoa ja välittää tämä IOTCity-tietokantaan.

Oleellista on, että jokainen mittapaikka käyttäytyy "lähes" samoin, kuin yksittäinen mittari

Mittapaikkojen IP:n generointiin on ajateltu käytettävän Mininet ohjelmistoa.

http://mininet.org/
  

## Käyttötapaukset (Use Cases)

Täitä käyttötapauksia voidaan tarvittaessa käyttää hyväksyntätesteinä tai pohjana niille.

* [Use Case 1](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/pohja-kayttotapauskuvaus.md)
* [Use Case 2](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/pohja-kayttotapauskuvaus.md)

## Alustavat käyttäjätarinat (User Storys)

* Simulaattorin käyttäjän haluan, että voin luoda useita mittapaikkoja
* Ylläpitäjänä haluan, että simulaattorin tuottama liikenne voidaan erottaa normaaleista mittapaikoista
* Testaajana haluan, että voin käyttää City Skylines-pelimoottoria generoimaan mittausdataa

## Karkea arkkitehtuuri

![](https://camo.githubusercontent.com/c609ea5e1dbb896f54940e829caef701308ce99d/68747470733a2f2f7777772e6c7563696463686172742e636f6d2f7075626c69635365676d656e74732f766965772f66353336663264342d373435362d346161392d383636302d3664343362656531643733322f696d6167652e706e67)


## Ominaisuuteen liittyvät toiminnalliset vaatimukset

+ Jokaisella simuloidulla mittapaikalla on itsenäinen data

|nimi|maa|kaupunki|postinumero|sijainti/koordinaatti|korkeus merenpinnasta|
|---|---|---|---|---|---|
|---|---|---|---|---|m|

|halkaisija|materiaali|tyyppi|lujuus|tila|
|---|---|---|---|---|
|m|Cu|suora|SN4|on|
|---|rst|haarayhde|SN8|off|
|---|mp|kaksoishaara|---|not responding|
|---|mkmp|kulmayhde|---|---|
|---|PEH|---|---|---|
|---|PEM|---|---|---|
|---|PEX|---|---|---|
|---|PP|---|---|---|
|---|PVC|---|---|---|
|---|vr|---|---|---|

|virtausnopeus|vedenpinta|lämpötila|happamuus|paine|
|---|---|---|---|---|
|m/s^2|m|C|pH|Pa|

+ Jokaisella simuloidulla mittapaikalla on itsenäinen IP-osoite
+ Yksittäiset mittapaikat voidaan asettaa tilaan, jolloin niiden luenta menee satunaisesti poikki 
+ Simulaattorin toimintaa säädetään komentorivi parameterein
+ Simulaattorissa ajettava prosessi, on oltava lähellä alkuperäistä rasberry-pi toteutusta


## Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* Testaajana pystyn simuloimaan MitSimin avulla yli 20 mittapaikaa

## Ominaisuuteen liittyvät rajaukset

* MitSim-työkalun on toimittava myös ilman City Skylines peliä (rajoitetusti)
* MitSim-simulaattorin on oltava ajettavissa Linux, Mac ja Windows ympäristöissä

## Testauksessa huomioitavaa:

* Käyttäjäpalaute on otettava huomioon mahdollisimman aikaisessa vaiheessa
* 

## Tietokanta arkkitehtuuri
###Taulut ja käsitemalli

lujuus

|avain|lujuus|selite|
|---|---|---|
|---|SN4|---|
|---|SN8|---|

tyyppi

|avain|lyhenne|tyyppi|selite|
|---|---|---|---|---|
|---|---|suora|---|
|---|---|haarayhde|---|
|---|---|kaksoishaara|---|
|---|---|kulmayhde|---|

materiaali

|avain|lyhenne|materiaali|materiaali_soveltuvuus_avain|
|---|---|---|---|
|---|Cu|kupari|kv, l, j, pi|
|---|rst|ruostumaton teräs|kv, jv, sv, l, j, pi, h|
|---|mp|mustaputki eli teräsputki|kv, jv, sv, l, j, pi, h|
|---|mkmp|komposiitti eli monikerrosmuoviputki|kv, l, j|
|---|PEH|kova eli korkeatiheyksinen polyeteeni|kv, jv, sv|
|---|PEM|matalatiheyksinen polyeteeni|kv, jv, sv|
|---|PEX|ristisiloitettu polyeteeni|kv, l, j|
|---|PP|polypropeeni|kv, j, sv|
|---|PVC|polyvinyylikloridi|jv, sv|
|---|vr|valurauta|jv, sv|

materiaali_soveltuvuus

|avain|lyhenne|soveltuvuus|selite|
|---|---|---|---|---|
|---|kv|Käyttövesi|---|
|---|l|Lämmitys|---|
|---|j|Jäähdytys|---|
|---|pi|Paineilma|---|
|---|jv|Jätevesi|---|
|---|sv|Sadevesi|---|
|---|h|Höyry|---|

### Attribuuttimäärittely
dbo.putki

|nimi|tyyppi|pituus|koko|määre|pakollisuus|huomioita|
|---|---|---|---|---|---|---|
|avain|kokonaisluku|---|32bt|PK, UQ, Auto|1|Surregaatti|
|nimi/tunnus|merkkijono|15|---|UQ|1|---|
|maa_avain|viittaus|3|---|FK|1|---|
|kaupunki_avain|viittaus|---|---|FK|1|---|
|posti_avain|viittaus|---|---|FK|1|---|
|sijainti/koordinaatti|merkkijono|---|---|UQ|1|---|
|korkeus|merkkijono|---|---|---|1|---|
|halkaisija|merkkijono|---|---|---|1|---|
|materiaali_avain|viittaus|---|---|FK|1|---|
|tyyppi_avain|viittaus|---|---|FK|1|---|
|lujuus_avain|viittaus|---|---|FK|1|---|
|tila_avain|viittaus|---|---|FK|1|---|
|virtausnopeus|merkkijono|---|---|---|1|---|
|vedenpinta|merkkijono|---|---|---|1|---|
|lämpötila|merkkijono|---|---|---|1|---|
|happamuus|merkkijono|---|---|---|1|---|
|paine|merkkijono|---|---|---|1|---|

dbo.lujuus

|nimi|tyyppi|pituus|koko|määre|pakollisuus|huomioita|
|---|---|---|---|---|---|---|
|avain|kokonaisluku|---|32bt|PK, UQ, Auto|1|Surregaatti|
|lujuus|---|---|---|---|1|---|
|selite|---|---|---|---|0|---|

dbo.maa

|nimi|tyyppi|pituus|koko|määre|pakollisuus|huomioita|
|---|---|---|---|---|---|---|
|avain|kokonaisluku|---|32bt|PK, UQ, Auto|1|Surregaatti|
|lyhenne|---|---|---|---|1|---|
|maa|---|---|---|---|1|---|

dbo.kaupunki

|nimi|tyyppi|pituus|koko|määre|pakollisuus|huomioita|
|---|---|---|---|---|---|---|
|avain|kokonaisluku|---|32bt|PK, UQ, Auto|1|Surregaatti|
|lyhenne|---|---|---|---|1|---|
|kaupunki|---|---|---|---|1|---|

dbo.posti

|nimi|tyyppi|pituus|koko|määre|pakollisuus|huomioita|
|---|---|---|---|---|---|---|
|avain|kokonaisluku|---|32bt|PK, UQ, Auto|1|Surregaatti|
|postinumero|---|---|---|---|1|---|

dbo.tyyppi

|nimi|tyyppi|pituus|koko|määre|pakollisuus|huomioita|
|---|---|---|---|---|---|---|
|avain|kokonaisluku|---|32bt|PK, UQ, Auto|1|Surregaatti|
|tyyppi|---|---|---|---|1|---|
|selite|---|---|---|---|0|---|

dbo.materiaali

|nimi|tyyppi|pituus|koko|määre|pakollisuus|huomioita|
|---|---|---|---|---|---|---|
|avain|kokonaisluku|---|32bt|PK, UQ, Auto|1|Surregaatti|
|lyhenne|---|---|---|---|1|---|
|materiaali|---|---|---|---|1|---|
|selite|---|---|---|---|0|---|

dbo.tila

|nimi|tyyppi|pituus|koko|määre|pakollisuus|huomioita|
|---|---|---|---|---|---|---|
|avain|kokonaisluku|---|32bt|PK, UQ, Auto|1|Surregaatti|
|lyhenne|---|---|---|---|1|---|
|tila|---|---|---|---|1|---|
|selite|---|---|---|---|0|---|

### Status/Aikataulu/Roadmap

| Status | |
|:----:|:----:|
| Hyväksytty | 10.5.2016 |