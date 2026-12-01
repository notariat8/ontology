<!-- Generated from rdf/knowledge.ttl; edit RDF, not this file. -->
# Notariats-Ontologie für NaC

## Verbindlicher lokaler Projektbetrieb (17.10.2026)

Der aktuelle Projektordner unter `C:\of\srv` ist der maßgebliche Arbeitsstand. Entwicklung, Prüfung und lokale Bereitstellung benötigen weder Git noch ein `.git`-Verzeichnis. Der Projektstamm liegt außerhalb von OneDrive; automatische Cloud-Synchronisierung und OneDrive-Dateiversionen sind für neue Änderungen nicht eingerichtet. Eine unabhängige Sicherung und Wiederherstellbarkeit sind noch nicht nachgewiesen.

Gespeicherte Ergebnisse und passende lokale Prüfungen schließen lokale Arbeit vollständig ab. Commit, Branch, Push, Pull Request, Remote-Parität, CI und Cloud-Deployment sind keine allgemeine Abschlussbedingung. GitHub/GitLab-Zugänge bleiben benutzerbezogen erhalten; Fetch, Pull, Push, PR/MR und Veröffentlichung erfolgen ausschließlich auf ausdrücklichen Auftrag. Bei einer beauftragten Veröffentlichung gelten zusätzlich die jeweiligen Sicherheits-, Fach-, Lizenz- und Providerprüfungen.

Diese Betriebsregel ersetzt frühere GitOps-, GitHub-first-, Commit-/Push- und obligatorische Hosting-Vorgaben in diesem Projekt. Historische Git-Hashes, Quellen-URLs und befristete Release-Nachweise bleiben Herkunftsnachweise; sie sind keine Voraussetzung für normale lokale Entwicklung. Fachliche und rechtliche Freigaben bleiben erhalten. Vorhandene Release-/Cloudwerkzeuge sind optionale Veröffentlichungspfade; ihre Git-gebundenen Sicherheitsprüfungen dürfen nicht als lokale Entwicklungsfreigabe umgangen werden.

Dieses Repository pflegt eine **fallbezogene Ontologie für deutsche Notariate**. Es ist derzeit privat; eine öffentliche Webadresse wird später festgelegt. Für jeden der 20 NaC-Fälle gibt es eine [Turtle-Ontologie und eine Mermaid-Sicht](../../cases/README.md). Das gemeinsame [Vokabular](../../ontology/core.ttl) definiert die Bausteine und Beziehungen. Die [Forschungs- und Architekturentscheidung](../../docs/architekturentscheidung-2026-09-26.md) erklärt den Bezug zu NaC.

**Verbindlicher Startumfang:** genau die [20 kanonischen NaC-Vorgangsarten](../../catalog/nac-baseline.json). Die zwei historischen NaC-Aliase zählen nicht dazu. Zusätzliche Arten werden in diesem Stand nicht aufgenommen. Das ist keine vollständige Taxonomie aller denkbaren notariellen Tätigkeiten und keine rechtliche Freigabe.

```mermaid
flowchart LR
    Recht[Rechtsquelle] -->|begründet| Typ[Vorgangsart / stabiler Begriff]
    Typ -->|hat NaC-ID| NaC[NaC-Usecase und lokaler KG]
    Typ -->|kann referenzieren| BPMN[BPMN-Prozessmodell]
    Typ -->|wird künftig geprüft durch| SHACL[SHACL-Shape]
    Typ -->|gehört zu| Bereich[Fachbereich]
    Mermaid[Mermaid-Übersicht] -. visualisiert .-> Typ
```

## Dateien und Zuständigkeit

| Datei | Zweck |
| --- | --- |
| [ontology/core.ttl](../../ontology/core.ttl) | Fachklassen und Eigenschaften; maschinenlesbares Vokabular |
| [catalog/nac-usecases.ttl](../../catalog/nac-usecases.ttl) | NaC-Basiskatalog mit stabilen `BusinessCaseTypeId`-Werten |
| [catalog/nac-baseline.json](../../catalog/nac-baseline.json) | Festgeschriebener 20-ID-Abgleich mit NaC |
| [cases/README.md](../../cases/README.md) | Einstieg zu allen 20 fallbezogenen TTL-Dateien und Mermaid-Diagrammen |
| [docs/architekturentscheidung-2026-09-26.md](../../docs/architekturentscheidung-2026-09-26.md) | Quellen, Alternativen, Grenzen, Integrationsplan |

Die lokale und GitHub-CI-Prüfung lautet nach Installation von [requirements.txt](../../requirements.txt): `python scripts/validate_catalog.py`, `python scripts/validate_cases.py` und `python scripts/render_case_docs.py --check`. Sie prüft Turtle-Syntax, exakt 20 Fallmodule, ihre fachlichen Knotentypen, Beziehungen und die Synchronität der Mermaid-Seiten. Mit `--nac-root <Pfad-zum-NaC-Checkout>` können Katalog und Fallmodule zusätzlich gegen den gepinnten NaC-Stand geprüft werden. Die fachliche Prüfung bleibt ein eigener Review-Schritt.

## Im Browser bearbeiten

Die Editor-Anwendung wird ausschließlich in [ontologie8/editor8](https://github.com/ontologie8/editor8) gepflegt. Dieses Repository enthält die führenden Fachmodelle und deren Datenwerkzeuge. Für lokale Entwicklung den Editor aus editor8 starten und diesen Checkout ausdrücklich als `EDITOR8_DATA_ROOT` angeben. Im Cloudbetrieb bezeichnet `GITHUB_REPOSITORY=notariat8/ontology` das Datenziel. Installation, Anmeldung, Hosting und Softwaretests stehen im Editorprojekt.

Der [Datenvertrag](../../docs/editor-datenvertrag.md) legt Pfade, Versionsbindung und Review fest. Ein Softwaretest oder ein gespeicherter Entwurf ersetzt keine notarielle Fachprüfung.

Die Ontologie beschreibt **was** eine Vorgangsart ist und welche Angabenfragen, Dokumenttypen, Entscheidungen, Prüfgates und Nachweistypen ihre Vorlage enthält. Die Fallmodule übernehmen deren gerichtete Beziehungen aus NaC und sind hier die Pflegequelle. NaC-BPMN beschreibt **wie** ein bestimmter Ablauf verläuft. Mermaid wird aus Turtle erzeugt. SHACL soll später Qualitätsregeln für Turtle-Daten prüfen. Laufende Akten, Personendaten und Dokumentinhalte gehören nicht in dieses GitHub-Repository.

## Zuständigkeit und Pflege

NaC pflegt den führenden Usecase-Katalog über GitOps. Änderungen an diesem RDF-Katalog erfolgen über Issue, Branch, Pull Request, Prüfung und dokumentierte Freigabe. Notarinnen und Notare übernehmen die fachliche Reviewer-Rolle für Begriffe, Rechtsquellen und fachliche Beziehungen; die technische Pflege und der NaC-Abgleich liegen im GitOps-Prozess. Die konkreten Reviewer-Konten sind noch nicht benannt. Der [PR-Vordruck](../../.github/pull_request_template.md) hält die Nachweise fest.

Für einen Fall die jeweilige [Turtle-Datei](../../cases/README.md) ändern und mit `python scripts/render_case_docs.py --write` die Mermaid-Sicht aktualisieren. Der erstmalige Import aus NaC ist in [bootstrap_from_nac.py](../../scripts/bootstrap_from_nac.py) reproduzierbar dokumentiert; das Skript überschreibt bestehende Fallontologien absichtlich nicht. Die aus NaC übernommenen `open`-Angaben sind **Vorlagenfragen**, keine Daten oder Status realer Mandate. Die 20 Module wurden noch nicht notariell fachgeprüft.

Die in Turtle verwendete IRI-Basis `https://notariat8.github.io/ontology/id/` ist derzeit ein **technischer Bezeichner aus dem ersten Stand**, keine beschlossene Webadresse oder nachgewiesene Website. Die Entscheidung über Auflösung und Hosting wird später getroffen. Bis dahin sind die Git-Dateien der Abrufpfad; eine Änderung der IRI-Basis wäre eine bewusste Migration.

## Lizenz und weiterer Ausbau

Wie bei NaC stehen fachliche Inhalte und Diagramme unter `CC-BY-4.0`, ausführbare Validatoren unter `AGPL-3.0-or-later`; siehe [Lizenzzuordnung](../../LICENSES/README.md) und [Herkunftshinweis](../../NOTICE). SHACL-Core-Shapes können später für diese 20 Fälle ergänzt werden. Eine Erweiterung über die 20 Fälle hinaus braucht eine neue gemeinsame Umfangsentscheidung mit NaC.
