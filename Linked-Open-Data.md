# Linked Open Data (LOD)

Informationen und Überlegungen zu _Linked_ Open Data.

Ein *wesentliches* Kriterium für OParl ist, dass auch für solche RIS keine Barrieren bei der Implementierung von OParl errichtet werden, die nur wenige oder keine Verlinkungen der Daten anbieten können. Der Weg von Open Data zu Linked Open Data soll inkrementell erfolgen können.

Gleichzeitig sollte jedoch OParl nicht selbst unnötig dem Angebot solcher Verlinkungen durch RIS entgegen stehen. Es gibt unterschiedliche Auffassungen dazu, ob dies bereits für Version 1.0 gilt.

Ein Mitautor der JSON-LD Spezifikation hat Unterstützung angeboten.

## JSON-LD

OParl wird JSON verwenden. Eine Teilmenge von JSON ist JSON-LD, d.h. JSON-LD-Dokumente sind auch JSON-Dokumente. "LD" steht dabei für Linked Data.

JSON-LD 1.0 - A JSON-based Serialization for Linked Data

* W3C Last Call Working Draft, 11 April 2013,
http://www.w3.org/TR/json-ld-syntax/

* W3C Editor's Draft, enthält Änderungen gegenüber Last Call Working Draft,
https://dvcs.w3.org/hg/json-ld/raw-file/default/spec/latest/json-ld/index.html

## Inkrementeller Ansatz

Ein inkrementeller Ansatz wird auch von der Linked Data Szene gewünscht:

>  Definitions for Linked Data are often stricter than is required for many applications, where it is not feasible or desirable to identify every object with an IRI which resolves to a Linked Data representation of the IRI used to reference it. In such cases, graphs may be described with unlabeled nodes, or nodes having non-dereferencable IRIs.

> Structured Data is described as a super-set of Linked Data in which subject or object nodes are not labeled with a dereferencable IRI. The concept of a linked data graph is extended to include nodes in which nodes are not labeled with dereferencable IRIs.

Quelle: http://json-ld.org/requirements/latest/#structured-data

## Empfohlene Lektüre

* Linked Data: Evolving the Web into a Global Data Space,
Tom Heath und Christian Bizer, 
[[http://linkeddatabook.com]]

## Offene Punkte

* [[https://github.com/OParl/specs/issues/10]]
* [[https://github.com/OParl/specs/issues/12]]
* [[https://github.com/OParl/specs/issues/18]]