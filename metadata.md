## DCAT-AP

1. [EC JoinUp](https://joinup.ec.europa.eu/collection/semantic-interoperability-community-semic/dcat-ap)
1. [Vokabulare und Dokumente für DCAT-AP.de](https://www.dcat-ap.de/def/)
1. [Deutscher IT-Planungsrats](https://www.it-planungsrat.de/SharedDocs/Sitzungen/DE/2018/Sitzung_26.html?pos=9)
1. [DCAT-AP Validator](http://dcat-ap.semic.eu/dcat-ap_validator.html)
1. [DCAT-AP.de Spezifikation](https://www.dcat-ap.de/def/dcatde/1.0.1/spec/specification.pdf)

## OEP-Metadata-Set v1.4 - discussion

Presentation of the [current metadata version (v1.4)](https://github.com/OpenEnergyPlatform/examples/blob/5358a6b1abbd3e11d388cda84bbf86e2144136ef/metadata/oep_metadata_example_v1.4.sql) by RLI and discussion per element.  
Preliminary decisions per element in the current version are marked with (OK; Revise key; Specify best-practice).

|Attribute name |Attribute DCAT-AP name |Source| Status |Comment |
|---|---|---|---|---|
|**title**|dct:title |OK | 5.  |    | 
|   |   |   |   |    | 
|   |   |   |   |    | 


* :  
* **identifier**: Revise key / Comment: use persistent URL (URI), ensure that the metadata exists even when the data is deleted. see [A2](https://www.go-fair.org/fair-principles/a2-metadata-accessible-even-data-no-longer-available/)
* **description**: OK / Specify best-practice / Comment: Free text field
* **language**: OK / Standard: [IETF (BCP47)](https://tools.ietf.org/html/bcp47)
* **keywords**: OK / Specify best-practice / Comment: tags or key-value pairs; Insert upper limit against abuse.
* **spatial**: OK
  * **location**: OK / Specify best-practice
  * **extent**: OK / Specify best-practice
  * **resolution**: OK / Specify best-practice
* **temporal**: OK 
  * **reference_date**: ja / eintrag überarbeiten / Standard: ISO 8601 prüfen ob UTC Offset inkludieren  / best-practice beispiele geben
  * **start**: OK / Specify best-practice/ Comment: Check ISO 8601
  * **end**: OK / Specify best-practice/ Comment: Check ISO 8601
  * **resolution**: OK / Standard: Separate the number and unit with a space
  * **utc_timezone**: NEW! Revise key / Specify best-practice / Comment: Check combination with start/end 
### sources and inputs
* **sources**: OK
  * **name**: OK
  * **type**: NEW! Specify best-practice (website, documentation, code)
  * **description**: OK
  * **url**: OK
  * **license**: OK / Comment: complete name and license id in brackets. Standard: [SPDX License List](https://spdx.org/licenses/)
  * **copyright**: OK
### license
* **license**: OK / Comment: complete name and license id in brackets. Standard: [SPDX License List](https://spdx.org/licenses/)
  * **ID**: OK / Standard: SPDX
  * **name**: OK / Comment: if no ID
  * **url**: OK / Comment: if no ID
  * **instructions**: OK / Standard: [tldrlegal](https://tldrlegal.com)
  * **copyright**: OK
### history
* **contributors**: OK
  * **name**: OK / Comment: GitHub username possible
  * **email**: OK / Comment: optional
  * **date**: OK / Standard: ISO 8601
  * **comment**: OK / Specify best-practice 
### data
* **resources**: OK
  * **name**: OK
  * **format**: OK
  * **encoding**: OK
  * **fields**: OK
    * **name**: OK
    * **description**: OK
    * **type**: OK
    * **unit**: OK
  * **_comment:**: OK / Comment: Comments start with an underscore
    * **_metadata_version**: OK
    * **_metadata_license**: OK
    * **_metadata_license_url**: OK