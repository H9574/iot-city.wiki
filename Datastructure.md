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

status

|id|status|explanation|
|---|---|
|1|on|
|0|off|
|2|unknown|

durability

|id|explanation|
|---|---|
|SN4|Kevyemmin kuormitetut kohteet, esim. peltoputkitukset, viheralueet ja yksityisteiden liittymärummut|
|SN8|Raskaammin kuormitetut kohteet, esim. liikennealueet, tien- ja kadunrakentaminen.|
|SN16|Raskaammin kuormitetut kohteet, esim. liikennealueet, tien- ja kadunrakentaminen.|

tyyppi

|avain|lyhenne|tyyppi|selite|
|---|---|---|---|---|
|---|s|suora|suora putki|
|---|hy|haarayhde|Jakaantuu kahteen suuntaan joko t tai y mallisesti|
|---|kh|kaksoishaara|jakaantuu kolmeen suuntaan x-maisesti|
|---|ky|kulmayhde|mutka|

kaatokulmat jätevedelle

|avain|putken halkaisija|kulma|
|---|---|---|---|
|---|200mm|7%|
|---|250mm|6%|
|---|300mm|5%|
|---|400mm|3,5%|
|---|500mm|3%|
|---|600mm|2,5%|
|---|700-800mm|2%|
|---|1000mm|1,5%|
|---|1200mm|1%|

material

|id|material|aptitude_id|
|---|---|---|
|Cu|kupari|kv, l, j, pi|
|rst|ruostumaton teräs|kv, jv, sv, l, j, pi, h|
|mp|mustaputki eli teräsputki|kv, jv, sv, l, j, pi, h|
|mkmp|komposiitti eli monikerrosmuoviputki|kv, l, j|
|PEH|kova eli korkeatiheyksinen polyeteeni|kv, jv, sv|
|PEM|matalatiheyksinen polyeteeni|kv, jv, sv|
|PEX|ristisiloitettu polyeteeni|kv, l, j|
|PP|polypropeeni|kv, j, sv|
|PVC|polyvinyylikloridi|jv, sv|
|vr|valurauta|jv, sv|

aptitude

|id|aptitude|
|---|---|---|
|w|water-Käyttövesi|
|h|heating-Lämmitys|
|c|cooling-Jäähdytys|
|ca|compressed air-Paineilma|
|sg|sewage-Jätevesi|
|r|rainwater-Sadevesi|
|st|steam-Höyry|

### Attribuuttimäärittely
Apache Cassandra does not perform any checks on writes, so constraints are not possible right away with Cassandra.

dbo.pipe

|name|type|long|size|adjunct|mandatory|remark|
|---|---|---|---|---|---|---|
|id|uuid|---|---|PK, UQ, Auto|1|Surregaatti|
|country_id|uuid|5|---|FK|1|---|
|city_id|uuid|5|---|FK|1|---|
|postalcode|text|10|---|---|1|---|
|location|text|50|---|UQ|1|---|
|elevation_sea|text|10|---|---|1|---|
|diameter|text|10|---|---|1|---|
|material_id|uuid|4|---|FK|1|---|
|durability_id|uuid|5|---|FK|1|---|
|status_id|uuid|1|---|FK|1|---|
|energy|text|10|---|---|1|---|
|flowrate|text|10|---|---|0|---|
|surface|text|10|---|---|0|---|
|temperature|text|10|---|---|0|---|
|electrical_conductivity|text|10|---|---|0|---|
|pressure|text|15|---|---|0|---|
|time|timestamp|---|---|---|1|---|

dbo.durability

|name|type|long|size|adjunct|mandatory|remark|
|---|---|---|---|---|---|---|
|id|uuid|---|---|PK, UQ, Auto|1|Surregaatti|
|duarability|text|30|---|---|1|---|
|explanation|text|100|---|---|0|---|

dbo.country

|name|type|long|size|adjunct|mandatory|remark|
|---|---|---|---|---|---|---|
|id|uuid|---|---|PK, UQ, Auto|1|Surregaatti|
|country|text|40|---|---|1|---|

dbo.city

|name|type|long|size|adjunct|mandatory|remark|
|---|---|---|---|---|---|---|
|id|uuid|---|32bt|PK, UQ, Auto|1|Surregaatti|
|city|text|50|---|---|1|---|

dbo.material

|name|type|long|size|adjunct|mandatory|remark|
|---|---|---|---|---|---|---|
|id|uuid|---|---|PK, UQ, Auto|1|Surregaatti|
|material|text|50|---|---|1|---|
|aptitude_id|uuid|---|---|FK|0|---|

dbo.status

|name|type|long|size|adjunct|mandatory|remark|
|---|---|---|---|---|---|---|
|id|uuid|---|32bt|PK, UQ, Auto|1|Surregaatti|
|status|text|15|---|---|1|---|
|explanation|text|100|---|---|0|---|