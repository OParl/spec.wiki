Die Spezifikation sieht an einigen Stellen Vokabulare zur Klassifikation von Objekten vor. Mittelfristig, das heißt nach Fertigstellung der Spezifikaiton Version 1.0, sollte eine Standardisierung dieses Vokabulars angegangen werden.

Zur Klassifizierung könnte OParl selbst Sammlungen von [skos:Concept](http://www.w3.org/TR/2009/REC-skos-reference-20090818/#concepts) Objekten bereit stellen.

Diese Seite ist eine Notizensammlung darüber, welche Vokabulare benötigt werden könnten.

## Klassifizierung von Gruppierungen (oparl:Organization)

In der Praxis sind zwei Arten von Gruppierungen besonders wichtig, weshalb es hilfreich sein könnte, diese mittels skos:Concept identifizieren zu können:

* **Fraktionen**: politische Gruppierungen, die in Parlamenten und Gremien häufig gemeinsam abstimmen.
* **Ausschüsse**: Fachgremien, die beispielsweise Vorlagen beraten und dem Parlament eine Beschlussempfehlung geben

## Klassifizierung von Drucksachen (oparl:Paper)

Hier scheinen auf den ersten Blick große Ähnlichkeiten zwischen den Parlamenten zu bestehen. Auf den zweiten Blick entpuppen sich die Bezeichnungen als häufig im Detail unterschiedlich.

Bezeichnet beispielsweise die Stadt Köln einen Antrag als "Antrag nach § 3 der Geschäftsordnung", dann ist damit die Geschäftsordnung des Rates der Stadt Köln gemeint. Ob diese Art von Antrag in allen Details identisch mit einem anderen Antrag aus der Geschäftsordnung eines anderen Stadtrates ist, wäre nur nach aufwändiger Prüfung zu ermitteln.

Denkbar ist, dass OParl für die Klassifizierung von Drucksachen nur grobe Kategorien bereitstellt, die dann durch genauere Definitionen vom jeweiligen Betreiber ergänzt werden können. Beispiele:

* **Anfrage**: z. B. Frage einer Fraktion ode mehrerer Fraktionen an die Stadtverwaltung
* **Antrag**
* **Beschlussvorlage**
* **Mitteilung**: z. B. Informationen der Stadtverwaltung an den Rat oder einen Ausschuss
* ...

## Klassifizierung von Mitgliedschaften (oparl:Membership)

