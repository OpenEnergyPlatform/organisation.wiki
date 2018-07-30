[[metadata]]

Protokoll: 
Vorstellung der aktuellen Metadatenfassung (1.4) durch RLI und gemeinsame Diskussion je Element.
Vorläufige Entschlüsse je Element in oben verlinkter Version (ja / nein / eintrag überarbeiten / best-practice für eintrag spezifizieren) = Anforderungen an Datenbank inkl. Info zu Überarbeitungen vor Implementierung:

* general
** title: ja 
** identifier: ja / ggf. eintrag überarbeiten /  Ausgestaltung: persistente URL
** description: ja / ggf. im Hinblick auf Dokumentation nochmal angucken / Ausgestaltung: Freitextfeld 
** language: ja / Standard: IETF (BCP47) 
** keywords: ja / zu klären: key-value pairs; Obergrenze gegen Mißbrauch einfügen
** spatial: ja 
*** location: ja
*** extent: ja
*** resolution: ja  
** temporal: ja 
*** reference_date: ja / eintrag überarbeiten / Standard: ISO 8601 prüfen ob UTC Offset inkludieren  / best-practice beispiele geben
*** start: ja / ISO 8601 prüfen ob UTC Offset inkludieren  / best-practice beispiele geben
*** end: ja / ISO 8601 prüfen ob UTC Offset inkludieren  / best-practice beispiele geben
*** *NEU*: UTC-Offset: möglicherweise  / prüfen in welcher Kombination mit start/end 
*** resolution: ja / Standard: Zahl und Einheit durch Leerzeichen trennen
* sources: ja
** name: ja
** description: ja
** url: ja 
** license: ja / kompletter Name und in Klammern Lizenz ID. Standard: SPDX License List
** copyright: ja 
** *NEU*: source_type: noch zu entscheiden
* license: ja
** ID: ja / Standard: SPDX
** name: ja - wenn ID leer
** url: ja - wenn ID leer
** instructions: ja / Standard: https://tldrlegal.com 
** copyright: ja 
* contributors: ja
** name: ja 
** email: ja / Standardemail 
** date: ja / Standard: ISO 8601
** comment: ja / Freitext
* resources: 
** name: ja 
** format: ja 
** encoding: ja
** fields: ja
*** name: ja
*** description: ja
*** type: ja 
*** unit: ja
** _comment:
*** metadata_version: ja
*** metadata_license: ja 
*** metadata_license_url: ja  
