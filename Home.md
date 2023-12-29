# Kodieren am IQB - Konzepte und Erfahrungen

Das [IQB - Institut zur Qualitätsentwicklung im Bildungswesen](https://www.iqb.hu-berlin.de/tba) führt in großem Maßstab Leistungstests von Schülerinnen und Schülern durch. Die Antwortverarbeitung ist aus folgenden Gründen komplex:

* Um das Leistungsniveau einer jungen Testperson (jugendlich, Kind) schätzen zu können, müssen neue Interaktionsformate entwickelt werden. Eine simple Eingabe oder ein Ankreuzen reichen nicht aus. Diese speziellen Interaktionselemente erzeugen Daten spezieller Struktur (JSON, Arrays usw.).
* Bevor die Antwort verarbeitet wird, muss festgestellt werden, ob die Testperson überhaupt die Frage oder Instruktion gelesen hat, das Audio gehört hat usw. Es gibt also eine Reihe von Prozessinformationen, die in die Antwortverarbeitung einfließen.
* Für die Analyse werden mitunter mehrere Antworten zusammengefasst oder eine singuläre Antwort wird hinsichtlich mehrerer Aspekte untersucht. Die Ebene "Item" ist nicht kongruent mit einem Interaktionselement, sondern es gibt mitunter eine hierarchische Struktur der Antwortverarbeitung.

"Kodierung" steht hier allgemein für die Übertragung heterogener Antwortdaten in eine flache Datenstruktur, die sich für die Analyse durch wissenschaftliche statistische Methoden eignet. Dieses Wiki deckt technische und methodische Themen der Kodierung ab.

## Zielgruppen

* Wissenschaftler und Wissenschaftlerinnen, die die Entstehung und die Verarbeitung der Antwortdaten verstehen müssen, um geeignete Methoden und Modelle der Analyse anwenden zu können,
* Programmiererinnen und Programmierer, die für die Entwicklung von Software verbindliche Vorgaben brauchen,
* Mitarbeiterinnen und Mitarbeiter für die Feldarbeit bei Leistungstests, um Kosten und Zeitaufand schätzen zu können.

## Themen

* [Allgemeiner Prozess der Kodierung](Allgemeiner%20Prozess%20der%20Kodierung)
* [Struktur der Antwortdaten](Struktur%20der%20Antwortdaten)