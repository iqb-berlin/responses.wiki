# Begriffe Unit, Item, Variable

In den Leistungstests des IQB nennen wir die Frageeinheiten `Units`. Diese werden isoliert voneinander entwickelt und getestet. Ein Testablauf sieht dann die Aneinanderreihung von Units vor, ggf. unterbrochen durch Seiten mit Hinweisen, Ermutigungen usw. Eine Unit enthält mindestens eine Instruktion bzw. Frage, die zu einer Interaktion der Testperson mit dem Testsystem führt und also Antwortdaten erzeugt. Eine Unit kann in Analogie zu Papiertests auch als `Aufgabe` verstanden werden.

Die Interaktionen der Testperson und Prozesszustände werden in Variablen gespeichert und übergreifend als `Antworten` bezeichnet. Die Variablenwerte dienen auch der Wiederherstellung des Unit-Zustandes beim Zurückblättern während des Tests. Die Datenstruktur von Antworten ist [hier spezifiziert](https://pages.cms.hu-berlin.de/iqb/ci_cd/responses). Wir unterscheiden `Basisvariablen`, deren Wert direkt während des Tests entsteht, und `abgeleitete Variablen`, deren Wert sich aus anderen Variablen bzw. deren Kodierung ergibt.

Eine Frage oder Handlungsaufforderung nennen wir `Item`, wenn sie in die Analyse zur Leistungsschätzung einfließt. Ein Item kann in Analogie zu Papiertests auch als `Teilaufgabe` verstanden werden. Der Wert eines Items leitet sich aus einer Variablen ab (Basisvariable oder abgeleitete Variable).

# Begriff Kodierung

Die Rohwerte einer Antwort sind selten geeignet, direkt in die Analyse einzufließen. Statt dessen werden die Antworten Kategorien zugeordnet. Im einfachsten Fall gibt es die Kategorien `Richtig` und `Falsch` sowie Kategorien für fehlende Werte. Für detailliertere Analysen können mehr Kategorien eingerichtet werden, z. B. um typische Falschantworten zu ermitteln. Eine Kategorie `Code` ist stets numerisch ganzzahlig, und jeder Kategorie ist eine numerische Bewertung (sog. `Score` als Symbol für Richtig/Falsch) zugeordnet.

Die Zuordnung einer Antwort zu einer Kategorie nennen wir `Kodierung`. Diese kann über Regeln definiert sein und dann automatisch erfolgen, oder sie wird über Text und Bilder definiert als Kodieranweisung. Menschen lesen und verstehen dann diese Instruktionen und können manuell kodieren. Die Definition der Kodierung über Regeln und Instruktionen nennen wir `Kodierschema`. Die Datenstruktur des Kodierschemas ist [hier definiert](https://pages.cms.hu-berlin.de/iqb/ci_cd/responses).

# Status und Kodierverfahren

![Antwort Status1](https://github.com/iqb-berlin/responses/assets/35293259/709adb01-a278-45e5-9a1e-806e47974685)

![Antwort Status2](https://github.com/iqb-berlin/responses/assets/35293259/51615d3b-b9a4-4bcb-8207-e29c09f122d3)
