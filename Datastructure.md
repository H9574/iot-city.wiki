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

|id|status|
|---|---|
|1|on|
|0|off|
|2|unknown|

durability

|id|explanation|
|---|---|
|SN4|Lightly burdened area, example park, private area and field.|
|SN8|Heavily burdened area, example traffic area and street construction.|
|SN16|Heaviest burdened area, example factories.|

gravity sewers

|diameter|angle|angle(%)|flowrate|
|---|---|---|---|
|200mm|7%|0,45|2,5l/s|
|250mm|6%|---|---|
|300mm|5%|0,30|6l/s|
|400mm|3,5%|0,25|9l/s|
|500mm|3%|0,20|14l/s|
|600mm|2,5%|0,16|25l/s|
|700-800mm|2%|0,13|35l/s|
|1000mm|1,5%|0,10|---|
|1200mm|1%|0,10|---|

pressurized sewers

In pressurized sewers flowrate is around 0,7-1,3 m/s. Best possible flowrate is 1,0 m/s. Lowest possible is 0,3-0,4 m/s, but there is huge change to sludge block the pipe.

aptitude

|id|aptitude|
|---|---|---|
|w|water|
|h|heating|
|c|cooling|
|ca|compressed air|
|sg|sewage|
|r|rainwater|
|st|steam|

material

|id|material|aptitude_id|
|---|---|---|
|Cu|copper|w, h, c, ca|
|rst|stainless steel|w, sg, r, h, c, ca, st|
|mp|black steel pipe|w, sg, r, h, c, ca, st|
|mkmp|composite|w, h, c|
|PEH|high-density polyethylene|w, sg, r|
|PEM|low density polyethylene|w, sg, r|
|PEX|cross-linked polyethylene|w, h, c|
|PP|polypropylene|w, c, r|
|PVC|polyvinyl chloride|sg, r|
|vr|cast iron|sg, r|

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