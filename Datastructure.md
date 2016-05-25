![IoTitude Logo](http://student.labranet.jamk.fi/~H9142/cf2016/IoTinity_logos/IoTitude_logo.png "IoTitude Logo")


## Data Structures in iotCity-solutions



## Measurement sample from sewer meter

This is data structure of one measurement sample from one selected meter point.


Remember to check

* Time (GMT ?)
* Location (GPS or pixels?)
* State of Meter unit (1= Perfect condition, 50 = breaking, 100 = Totally broken)
* State of meter 

|  Attribute | Value | Size | ? | ? |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|  - | - | - | - | - | - |

## Measurement time seri from sewer meter

This is data structure of one measurement sample from one selected meter point.


* Time
* Location
* Condition (1= Very good, 50 = breaking, 100 = Totally broken)


|  Attribute | Value | Size | ? | ? |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|  - | - | - | - | - | - |
|  - | - | - | - | - | - |
|  - | - | - | - | - | - |
|  - | - | - | - | - | - |
|  - | - | - | - | - | - |
|  - | - | - | - | - | - |
|  - | - | - | - | - | - |
|  - | - | - | - | - | - |

## Tietokanta arkkitehtuuri
###Taulut ja käsitemalli
[lucidchart](https://www.lucidchart.com/invitations/accept/75b24cc3-74a1-470f-a0b2-0efbe278b4fe)

![Database](https://raw.githubusercontent.com/JAMK-IT/iot-city/master/PipelineDatabase.PNG)

[Database](https://raw.githubusercontent.com/JAMK-IT/iot-city/master/PipelineDatabase.PNG)

tila

|avain|lyhenne|tila|
|---|---|---|
|---|1|on|
|---|0|off|
|---|2|unknown|

lujuus

|avain|lujuus|selite|
|---|---|---|
|---|SN4|Kevyemmin kuormitetut kohteet, esim. peltoputkitukset, viheralueet ja yksityisteiden liittymärummut|
|---|SN8|Raskaammin kuormitetut kohteet, esim. liikennealueet, tien- ja kadunrakentaminen.|

tyyppi

|avain|lyhenne|tyyppi|selite|
|---|---|---|---|---|
|---|s|suora|suora putki|
|---|hy|haarayhde|Jakaantuu kahteen suuntaan joko t tai y mallisesti|
|---|kh|kaksoishaara|jakaantuu kolmeen suuntaan x-maisesti|
|---|ky|kulmayhde|mutka|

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

|avain|lyhenne|soveltuvuus|
|---|---|---|---|
|---|kv|Käyttövesi|
|---|l|Lämmitys|
|---|j|Jäähdytys|
|---|pi|Paineilma|
|---|jv|Jätevesi|
|---|sv|Sadevesi|
|---|h|Höyry|

### Attribuuttimäärittely
dbo.putki

|nimi|tyyppi|pituus|koko|määre|pakollisuus|huomioita|
|---|---|---|---|---|---|---|
|id|integer|---|32bt|PK, UQ, Auto|1|Surregaatti|
|id|nvarchar|15|---|UQ|1|---|
|country_key|viittaus|5|---|FK|1|---|
|city_key|viittaus|5|---|FK|1|---|
|postalcode|nvarchar|10|---|---|1|---|
|location|nvarchar|50|---|UQ|1|---|
|elevation_sea|nvarchar|10|---|---|1|---|
|diameter|nvarchar|10|---|---|1|---|
|material_key|viittaus|4|---|FK|1|---|
|shape_key|viittaus|2|---|FK|1|---|
|durability_key|viittaus|5|---|FK|1|---|
|status_key|viittaus|1|---|FK|1|---|
|energy|nvarchar|10|---|---|1|---|
|flowrate|nvarchar|10|---|---|0|---|
|surface|nvarchar|10|---|---|0|---|
|temperature|nvarchar|10|---|---|0|---|
|electrical_conductivity|nvarchar|10|---|---|0|---|
|pressure|nvarchar|15|---|---|0|---|
|time|timestamp|---|---|---|1|---|

dbo.durability

|nimi|tyyppi|pituus|koko|määre|pakollisuus|huomioita|
|---|---|---|---|---|---|---|
|avain|kokonaisluku|---|32bt|PK, UQ, Auto|1|Surregaatti|
|lyhenne|merkkijono|5|---|---|1|---|
|lujuus|merkkijono|30|---|---|1|---|
|selite|merkkijono|100|---|---|0|---|

dbo.maa

|nimi|tyyppi|pituus|koko|määre|pakollisuus|huomioita|
|---|---|---|---|---|---|---|
|avain|kokonaisluku|---|32bt|PK, UQ, Auto|1|Surregaatti|
|lyhenne|merkkijono|5|---|---|1|---|
|maa|merkkijono|40|---|---|1|---|

dbo.kaupunki

|nimi|tyyppi|pituus|koko|määre|pakollisuus|huomioita|
|---|---|---|---|---|---|---|
|avain|kokonaisluku|---|32bt|PK, UQ, Auto|1|Surregaatti|
|lyhenne|merkkijono|5|---|---|1|---|
|kaupunki|merkkijono|50|---|---|1|---|

dbo.tyyppi

|nimi|tyyppi|pituus|koko|määre|pakollisuus|huomioita|
|---|---|---|---|---|---|---|
|avain|kokonaisluku|---|32bt|PK, UQ, Auto|1|Surregaatti|
|lyhenne|merkkijono|2|---|---|1|---|
|tyyppi|merkkijono|30|---|---|1|---|
|selite|merkkijono|100|---|---|0|---|

dbo.materiaali

|nimi|tyyppi|pituus|koko|määre|pakollisuus|huomioita|
|---|---|---|---|---|---|---|
|avain|kokonaisluku|---|32bt|PK, UQ, Auto|1|Surregaatti|
|lyhenne|merkkijono|5|---|---|1|---|
|materiaali|merkkijono|50|---|---|1|---|
|selite|merkkijono|100|---|---|0|---|
|soveltuvuus_avain|viite|100|---|FK|0|---|

dbo.tila

|nimi|tyyppi|pituus|koko|määre|pakollisuus|huomioita|
|---|---|---|---|---|---|---|
|avain|kokonaisluku|---|32bt|PK, UQ, Auto|1|Surregaatti|
|lyhenne|merkkijono|1|---|---|1|---|
|tila|merkkijono|15|---|---|1|---|
|selite|merkkijono|100|---|---|0|---|