## DCAT-AP

1. [EC JoinUp](https://joinup.ec.europa.eu/collection/semantic-interoperability-community-semic/dcat-ap)
1. [Vokabulare und Dokumente für DCAT-AP.de](https://www.dcat-ap.de/def/)
1. [Deutscher IT-Planungsrats](https://www.it-planungsrat.de/SharedDocs/Sitzungen/DE/2018/Sitzung_26.html?pos=9)
1. [DCAT-AP Validator](http://dcat-ap.semic.eu/dcat-ap_validator.html)
1. [DCAT-AP.de Spezifikation](https://www.dcat-ap.de/def/dcatde/1.0.1/spec/specification.pdf)
1. [DCAT-AP.de Konventionenhandbuch](https://www.dcat-ap.de/def/dcatde/1_0/implRules.pdf)
1. [GeoDCAT-AP](https://joinup.ec.europa.eu/solution/dcat-application-profile-data-portals-europe/releases)
1. [w3 - Best Practices for Sharing Public Sector Information](https://www.w3.org/2013/share-psi/bp/)

## Used Ontologies

1. xmlns:dcterms="http://purl.org/dc/terms/" 
1. xmlns:dcat="http://www.w3.org/ns/dcat#" 
1. xmlns:locn="http://www.w3.org/ns/locn#"


## OEP-Metadata-Set v1.4 - discussion

Presentation of the [current metadata version (v1.4)](https://github.com/OpenEnergyPlatform/examples/blob/5358a6b1abbd3e11d388cda84bbf86e2144136ef/metadata/oep_metadata_example_v1.4.sql) by RLI and discussion per element.  
Preliminary decisions per element in the current version are marked with (OK; Revise key; Specify best-practice).

|Attribute name |Attribute DCAT-AP name |Source| Status |Comment |
|---|---|---|---|---|
| **name** |  |  | ? | Name des Datapackages, siehe title | 
| **title** | dct:title | IR S.16 1.1.6.2 | OK | Der Titel einer Datenstruktur oder einer Distribution wird in dct:title hinterlegt. Der Titel sollte dabei a) keine Metadaten, insbesondere keinen Zeit- und Ortsbezug enthalten (diese sollten in den dafür vorgesehenen Metadatenfeldern gemacht werden), b)  menschenlesbar sein. |
| **id** | dct:identifier | IR S18 1.1.8  | OK  | Use persistent URL (URI), ensure that the metadata exists even when the data is deleted. see [A2](https://www.go-fair.org/fair-principles/a2-metadata-accessible-even-data-no-longer-available/). In der Regel soll in dct:identifier der „Original-“URI der Datenstruktur hinterlegt werden| 
| **description** | dct:description | Sp S.20 Nr. 24  | OK |  Diese Eigenschaft enthält eine Beschreibung des Kataloges als Freitext. Diese Eigenschaft kann für parallel existierende Sprachversionen der Katalogbeschreibung wiederholt werden (xml:lang="de").  | 
| **language** | dct:language | Sp S.20 Nr. 29 | OK | Diese Eigenschaft bezieht sich auf die Sprache, welche in der textuellen Beschreibung der Metadaten der dem Katalog zugehörigen Datenstrukturen Verwendung findet (z.B. Titel, Beschreibungen usw.). Diese Eigenschaft kann wiederholt werden, falls die Metadaten in verschiedenen Sprachen zur Verfügung stehen. Standard: [IETF (BCP47)](https://tools.ietf.org/html/bcp47) | 
| **keywords** | dcat:keyword | Sp S.22 Nr. 43 | OK | Diese Eigenschaft enthält ein Schlagwort oder Schlüsselbegriff zur Beschreibung der Datenstruktur. Diese Eigenschaft kann für parallel existierende Sprachversionen von Schlagworten wiederholt werden. Comment: tags or key-value pairs; Insert upper limit against abuse. | 
| **publication_date** |  |  |  | new | 
| **project** |  |  |  | new | 
| homepage |  |  |  | new | 
| documentation |  |  |  | new | 
| source_code |  |  |  | new | 
| contact |  |  |  | new | 
| **spatial** | dct:spatial | Sp S.25 Nr. 66 | OK | Dieses Eigenschaft bezieht sich auf eine geographische Region, welche durch die Datenstruktur abgedeckt wird.  | 
| location | dct:location | IR S6 | OK | kann sowohl geometrische Ortsbezüge, als auch geografische Ortsbezüge per URI und strukturierte Adressanschriften aufnehmen. | 
| extent | locn:geometry / locn:geographicName | IR S6 | OK | Meist wird der Ortsbezug in Form einer Geometrie (z.B. einer Bounding Box) vorliegen. | 
| resolution | rdfs:comment | Geo S.24 | https://github.com/OpenEnergyPlatform/organisation/issues/11 |  | 
| **temporal** | dct:temporal |  | https://github.com/OpenEnergyPlatform/organisation/issues/13 |  | 
| reference_date |  |  |  | Standard: ISO 8601 prüfen ob UTC Offset inkludieren | 
| ts_start | dct:PeriodOfTime & schema:startDate | DCAT1.1 S.16 | OK | Ein Zeitintervall, welches durch Start- und Endzeitpunkt bezeichnet bzw. definiert ist. Comment: Check ISO 8601 | 
| ts_end | dct:PeriodOfTime  & schema:endDate | DCAT1.1 S.16 | OK | Comment: Check ISO 8601 | 
| ts_resolution |  |  | https://github.com/OpenEnergyPlatform/organisation/issues/13 | Separate the number and unit with a space | 
| **sources** | dct:source  | DCAT-ap_1.1 p.13 | https://github.com/OpenEnergyPlatform/organisation/issues/14 |  | 
| title| dct:title | DCAT-ap_1.1 p.14 |  | This property contains a name given to the Catalogue Record. This property can be repeated for parallel language versions of the name. | 
| description | dct:description | DCAT-ap_1.1 p.14 |  | This property contains a free-text account of the Dataset. This property can be repeated for parallel language versions of the description. | 
| url | dcat:landingPage | DCAT-ap_1.1 p.13 | https://github.com/OpenEnergyPlatform/organisation/issues/14 | This property refers to a web page that provides access to the Dataset, its Distributions and/or additional information. It is intended to point to a landing page at the original data provider, not to a page on a site of a third party, such as an aggregator. | 
| license | dct:accessRights & dct:RightsStatement | DCAT-ap_1.1 p.13 | https://github.com/OpenEnergyPlatform/organisation/issues/14 | Comment: complete name and license id in brackets. Standard: [SPDX License List](https://spdx.org/licenses/) ... This property refers to information that indicates whether the Dataset is open data, has access restrictions or is not public. A controlled vocabulary with three members (:public, restricted, :non-public) will be created and maintained by the Publications Office of the EU.| 
| copyright | dct:accessRights & dct:RightsStatement | DCAT-ap_1.1 p.13 | https://github.com/OpenEnergyPlatform/organisation/issues/14 | This property refers to information that indicates whether the Dataset is open data, has access restrictions or is not public. A controlled vocabulary with three members (:public, :restricted, :non-public) will be created and maintained by the Publications Office of the EU. | 
| **licenses** | dct:license & dct:LicenseDocument | DCAT-ap_1.1 p.14 | https://github.com/OpenEnergyPlatform/organisation/issues/17 | Comment: complete name and license id in brackets. Standard: [SPDX License List](https://spdx.org/licenses/) | 
| id | dct:license |  | https://github.com/OpenEnergyPlatform/organisation/issues/17 | Standard: SPDX and [DCAT](https://www.dcat-ap.de/def/licenses/20180514.html#1.0/) | 
| _title_ |  |  | https://github.com/OpenEnergyPlatform/organisation/issues/17 | if no ID | 
| _url_ | dct:LicenseDocument | DCAT-ap_1.1 p.14 |  | if no ID | 
| instruction | dcatde:licenseAttributionByText | IR S.23 | Optional? https://github.com/OpenEnergyPlatform/organisation/issues/17 | Standard: [tldrlegal](https://tldrlegal.com) | 
| copyright | dcatde:originator (foaf:Agent) | IR S.27 | https://github.com/OpenEnergyPlatform/organisation/issues/15 |  | 
| **contributors** | dct:contributor | IR S.27 | https://github.com/OpenEnergyPlatform/organisation/issues/18 | Diese Eigenschaft verweist auf Stellen oder Personen, die die Daten bearbeitet haben (z.B. durch Formatierung derselben). | 
| title | dct:contributor (foaf:Agent) & (foaf:Person) | IR S.27 |  | Comment: GitHub username possible Kommentar: Stellen oder Personen, die die Daten bearbeitet haben.| 
| email | dcat:contactPoint (vCard:Kind) | IR S.26 | https://github.com/OpenEnergyPlatform/organisation/issues/18 | Comment: optional | 
| date |  |  | https://github.com/OpenEnergyPlatform/organisation/issues/18 | Standard: ISO 8601 | 
| comment |  |  | https://github.com/OpenEnergyPlatform/organisation/issues/18 | https://github.com/OpenEnergyPlatform/organisation/issues/16 | 
| **resources** |  |  | https://github.com/OpenEnergyPlatform/organisation/issues/19 | https://github.com/GovDataOfficial | 
| name |  |  | https://github.com/OpenEnergyPlatform/organisation/issues/19 |  | 
| path |  |  | https://github.com/OpenEnergyPlatform/organisation/issues/19 |  | 
| profile |  |  | https://github.com/OpenEnergyPlatform/organisation/issues/19 |  | 
| format |  |  | https://github.com/OpenEnergyPlatform/organisation/issues/19 |  | 
| encoding |  |  |  |  | 
| fields |  |  |  |  | 
| _name_ |  |  |  |  | 
| _description_ |  |  |  |  | 
| _type_ | dcat:mediaType | DCAT-ap_1.1 p.14 |  |  | 
| _unit_ |  |  |  |  | 

  * **_comment:**: OK / Comment: Comments start with an underscore
    * **_metadata_version**: OK
    * **_metadata_license**: OK
    * **_metadata_license_url**: OK

## Decisions

* We use RDF-Turtle
* 