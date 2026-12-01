# Fallontologien für die 20 kanonischen NaC-Vorgangsarten

Jeder Fall hat eine eigenständig pflegbare Turtle-Datei und eine daraus erzeugte Mermaid-Sicht. Die beiden historischen NaC-Aliase gehören nicht zu diesem Katalog.

| Vorgangsart | Turtle-Ontologie | Mermaid-Sicht |
| --- | --- | --- |
| Adoption / familienrechtliche Erklärungen | [Turtle](../../cases/adoption-familienrechtliche-erklaerungen/ontology.ttl) | [Mermaid](../../cases/adoption-familienrechtliche-erklaerungen/README.md) |
| Bauträgervertrag | [Turtle](../../cases/bautraegervertrag/ontology.ttl) | [Mermaid](../../cases/bautraegervertrag/README.md) |
| Ehevertrag / Scheidungsfolgenvereinbarung | [Turtle](../../cases/ehevertrag-scheidungsfolgenvereinbarung/ontology.ttl) | [Mermaid](../../cases/ehevertrag-scheidungsfolgenvereinbarung/README.md) |
| Erbausschlagung | [Turtle](../../cases/erbausschlagung/ontology.ttl) | [Mermaid](../../cases/erbausschlagung/README.md) |
| Erbscheinsantrag / Nachlassangelegenheiten | [Turtle](../../cases/erbscheinsantrag-nachlass/ontology.ttl) | [Mermaid](../../cases/erbscheinsantrag-nachlass/README.md) |
| Geschäftsanteilsübertragung GmbH | [Turtle](../../cases/geschaeftsanteilsuebertragung-gmbh/ontology.ttl) | [Mermaid](../../cases/geschaeftsanteilsuebertragung-gmbh/README.md) |
| Gesellschafterbeschluss bei GmbH/UG | [Turtle](../../cases/gesellschafterbeschluss-gmbh-ug/ontology.ttl) | [Mermaid](../../cases/gesellschafterbeschluss-gmbh-ug/README.md) |
| Grundschuld / Hypothekenbestellung | [Turtle](../../cases/grundschuld-hypothekenbestellung/ontology.ttl) | [Mermaid](../../cases/grundschuld-hypothekenbestellung/README.md) |
| Handelsregisteranmeldung | [Turtle](../../cases/handelsregisteranmeldung/ontology.ttl) | [Mermaid](../../cases/handelsregisteranmeldung/README.md) |
| Immobilienkaufvertrag | [Turtle](../../cases/immobilienkaufvertrag/ontology.ttl) | [Mermaid](../../cases/immobilienkaufvertrag/README.md) |
| Löschungsbewilligung / Grundbuchlöschung | [Turtle](../../cases/loeschungsbewilligung-grundbuchloeschung/ontology.ttl) | [Mermaid](../../cases/loeschungsbewilligung-grundbuchloeschung/README.md) |
| GmbH-/UG-Gründung (online) | [Turtle](../../cases/online-gmbh-gruendung/ontology.ttl) | [Mermaid](../../cases/online-gmbh-gruendung/README.md) |
| Pflichtteilsverzicht / Erbverzicht | [Turtle](../../cases/pflichtteilsverzicht-erbverzicht/ontology.ttl) | [Mermaid](../../cases/pflichtteilsverzicht-erbverzicht/README.md) |
| Schenkungsvertrag / Übertragungsvertrag | [Turtle](../../cases/schenkungsvertrag-uebertragungsvertrag/ontology.ttl) | [Mermaid](../../cases/schenkungsvertrag-uebertragungsvertrag/README.md) |
| Teilungserklärung nach WEG | [Turtle](../../cases/teilungserklaerung-weg/ontology.ttl) | [Mermaid](../../cases/teilungserklaerung-weg/README.md) |
| Testament / Erbvertrag | [Turtle](../../cases/testament-erbvertrag/ontology.ttl) | [Mermaid](../../cases/testament-erbvertrag/README.md) |
| Beglaubigung von Unterschriften | [Turtle](../../cases/unterschriftsbeglaubigung/ontology.ttl) | [Mermaid](../../cases/unterschriftsbeglaubigung/README.md) |
| Vereinsregisteranmeldung | [Turtle](../../cases/vereinsregisteranmeldung/ontology.ttl) | [Mermaid](../../cases/vereinsregisteranmeldung/README.md) |
| Vollmacht für Immobilien- oder Gesellschaftsgeschäfte | [Turtle](../../cases/vollmacht-immobilien-gesellschaftsgeschaefte/ontology.ttl) | [Mermaid](../../cases/vollmacht-immobilien-gesellschaftsgeschaefte/README.md) |
| Vorsorgevollmacht und Patientenverfügung | [Turtle](../../cases/vorsorgevollmacht-patientenverfuegung/ontology.ttl) | [Mermaid](../../cases/vorsorgevollmacht-patientenverfuegung/README.md) |

Die Turtle-Dateien sind die Pflegequelle. Der [Browser-Editor](https://github.com/ontologie8/editor8#lokal-starten) bearbeitet sie über Formulare und erzeugt die Mermaid-Seiten automatisch. Bei manueller Turtle-Pflege `python scripts/render_case_docs.py --write` ausführen. `python scripts/validate_cases.py` prüft die 20 Dateien und ihre Sichten.
