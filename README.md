# gUFO-JSON

A gUFO specification ontology of JSON. Namespace `https://hiltonroscoe.com/ns/gufo/json#`. Turtle prefix `json`.

The modeled edition is RFC 8259, December 2017. It obsoletes RFC 7159. No separate corrigendum is in force. The pinned copy is `references/rfc8259.txt`. ECMA-404 is a second host of the same grammar and is not pinned: the RFC cites it without a date, and the HTML landing page is not the standard.

The ontology is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The factory copyright switch is `w3c` because the text is free to copy and its conformance words are the RFC 2119 words. The publication is an IETF standard. It is not a W3C Recommendation.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. The spine imports `http://purl.org/nemo/gufo#` and `https://hiltonroscoe.com/ns/gufo/markup#` only. Domain classes are in `ontology/language.ttl` and `ontology/encoding.ttl`.

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalogs, and a coverage entry for every leaf. A negative is an inconsistency probe or an asserted `owl:disjointWith`. Definitions in the Turtle are original wording. `json:specQuote` is declared and unused.

Sibling checkouts named in `ci/upstream.lock` are fetched at the default branch tip. This repository does not pin those tips to a commit.

```
references/rfc8259.txt          pinned RFC 8259 text
ontology/foundational.ttl       spine. Imports gUFO and markup. No domain class
ontology/language.ttl           the JSON language, its productions, and its constraints
ontology/encoding.ttl           UTF-8 interchange outside a closed ecosystem
ontology/references.ttl         citation records. Not part of the reasoned ontology
ontology/clauses.ttl            leaf manifest
ontology/coverage.ttl           one Coverage- entry per leaf
eventb/                         Camille sources for parser acceptance and generation
docs/clause-map.md              edition, reference rows, and leaves
LICENSE                         CC BY 4.0
```

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.
