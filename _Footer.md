# Tools zum Erstellen von Rest-API Dokumentationen
Es gibt verschiedene Tools die einen beim Erstellen einer API Dokumentation helfen können. Diese Tools arbeiten jedoch mit verschiedenen Spezifikationen und Definitionen wie OpenAPI oder RAML.
API Dokumentationslösungen können diese Definitionen automatisch in eine strukturierte API Dokumentation umwandeln. 

# OpenAPI Spezifikation

Die OpenAPI Spezifikation ist ein Standard zur Beschreibung von REST-konformen Programmierschnittstellen und begann als Teil des Softwareprojekts Swagger. Nachdem sie 2016 ein eigenständiges Projekt wurde, wird sie von der OpenAPI Initiative ([https://www.openapis.org](https://www.openapis.org)) gefördert. Die Initiative verfolgt die Vision, im Sinne einer vernetzten Welt ein offenes und herstellerneutrales Beschreibungsformat für API-Dienste bereitzustellen.

![Swagger.io Service](https://github.com/ASE-Projekte-WS-2021/ase-ws-21-vp-manager/blob/main/wiki_Images/swagger.JPG)

Die Swagger Tools zur API Entwicklung umfassen:

* Design
* Build-Prozess
* Dokumentation

# RAML
RAML (RESTful API Modeling Language) unterstützt die Nutzer bei der Verwaltung des gesamten API-Lebenszyklus vom Design bis zur Nutzung. Mit RAML können die Nutzer ein leicht lesbares Format verwenden, anstatt Code zu schreiben, was bedeutet, dass nach dem Entwurf jeder ohne große Fachkenntnisse Änderungen an der Dokumentation vornehmen kann, ohne etwas zu beschädigen.

RAML basiert auf weit verbreiteten Standards wie YAML und JSON und erlaubt es den Nutzern die RAML-Datei in zahlreiche Tools zu importieren, um die API in der Programmiersprache ihrer Wahl zu generieren, sobald sie die API entworfen haben. 

Um Ihre API-Dokumentation mit RAML zu erstellen, können Sie Open-Source-Tools wie die API-Konsole oder RAML 2 HTML auswählen. Die Dokumentation kann schnell und ohne Probleme erstellt werden.

## RAML vs Open API

![OpenAPI vs RAML](https://www.q-perior.com/wp-content/uploads/2018/05/OpenAPIvsRAML_Abbildung1.png)


# Open Source API Dokumentationswerkzeuge
Es gibt je nachdem welchen Spezifikationen und Programmiersprachen man verwendet unterschiedliche Werkzeuge zum erstellen der Dokumentationen. Diese haben jedoch auch alle unterschiedliche Anforderungen an den Input der Definitionen, etc. RAML 2 HTML benötigt beispielsweise RAML Dateien und ist somit weniger für APIs geeignet die mit Hilfe von SwaggerHub oder SwaggerUI erstellt wurden. 

![Vergleich Dokumentationswerkzeuge](https://github.com/ASE-Projekte-WS-2021/ase-ws-21-vp-manager/blob/main/wiki_Images/API%20doc%20Tools.PNG?raw=true)