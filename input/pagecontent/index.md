### [Domännamn]

*Ange ett namn som ringar in det avgränsade område som denna IG realiserar, t.ex. "Genomic Data Repository".*

*Välj ett kort, stabilt och beskrivande namn som speglar informationsmängden eller API:ets syfte. Den föreslagna canonical-adressen är `https://pub.regionstockholm.se/fhir/ig/<namn>`; bekräfta strukturen med Region Stockholms förvaltning före publicering. Canonical ska inte innehålla versionsnummer. Använd namnet konsekvent i paketnamn, repo och dokumentation.*

---

### Omfattning

*Definiera vad som ingår i denna IG och beskriv eventuella avgränsningar. Specificera vilka användningsfall, kliniska scenarier eller informationsutbyten som beskrivs. Om denna IG är avsedd att användas som en basprofil/gemensam profil för mer specialiserade guider, beskriv det här.*

---

### Syfte

*Beskriv målet med denna IG. Förklara vilket problem den löser och hur den passar in i det bredare e-hälsolandskapet. Hänvisa till nationella eller regionala program, standarder eller mandat som motiverat arbetet.*

---

### Målgrupp
*Ange målgrupper för IG:n, exempelvis systemarkitekter, utvecklare, leverantörer och verksamhetsarkitekter. Hänvisa gärna nya läsare till [Inledning](introduction.html) och implementatörer till [REST-interaktioner och sökparametrar](rest-interactions.html).*


---

### Terminologi

*Beskriv vilka kodsystem och värdemängder som används. Lägg till länkar till
relevanta regionala eller nationella terminologikällor när de är fastställda.*

---

### Beroenden

*Om denna IG har ett beroende till t ex SE-core, definierat av HL7 Sweden ska detta beskrivas här. Detta återspeglas även i de profiler som ärver från eller refererar till SECore-profiler.*

---

### Dokumentation

Mer information finns på [Region Stockholm on FHIR](https://vardgivarguiden.se/it-stod/informatik/region-stockholm-on-fhir/).

Information om hur denna IG förvaltas finns under [Om](about.html).

---

### Om mallens struktur

Menyn i denna IG är medvetet utformad efter samma mönster som europeiska specifikationer, t.ex. FHIR ePS (Hem / Inledning / Funktionellt / Implementering / Om / Artefakter), för att ge implementatörer en igenkännbar ingång oavsett vilken europeisk FHIR-IG de arbetar med.

Informationsmodellen för denna förmåga publiceras externt och fristående i en egen informationsspecifikation (se [Informationsunderlag](information-basis.html) under Funktionellt) snarare än i denna IG. Det håller informationsspecifikationen som den auktoritativa källan för begrepp och informationsstruktur, och undviker att IG:n och specifikationen glider isär över tid.
