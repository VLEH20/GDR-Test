# Förbereda en IG för publicering och göra en release

Den planerade publiceringsplatsen är `https://pub.regionstockholm.se/fhir`
med [regionstockholm/pub](https://github.com/regionstockholm/pub) som mål för
landningssida, katalog och artefakter. Den gemensamma lösningen och
`regionstockholm/region-stockholm-fhir-ig-workflows` är ännu inte färdiga.
Publicera inte innan målvägar, arbetsflöden, åtkomst, testmiljö och
godkännandeprocess har fastställts och verifierats.

## Förbered IG:n

1. Skapa IG-repot från mallen och utveckla i Codespaces, eller öppna det i
   en utvecklingsmiljö på KIM-plattformen.
2. Ange ett unikt paket-id, en stabil canonical och korrekt metadata i
   `sushi-config.yaml`. Den föreslagna sökvägen är
   `https://pub.regionstockholm.se/fhir/ig/<namn>`; bekräfta den med
   förvaltningen innan den används. Uppdatera `ig.ini` med samma id.
3. Ersätt FSH-exempel och fyll i innehållssidor, informationsunderlag,
   säkerhetskrav, kontakt och länkar till relevanta regionala riktlinjer.
4. Kör `sushi .` och bygg med IG Publisher, exempelvis
   `java -jar /sökväg/till/publisher.jar -ig ig.ini`. Granska
   `output/qa.html`, åtgärda fel och motivera kvarvarande varningar.
5. Kontrollera `publication-request.json`: beskrivning, titel, registryfält
   och `ci-build` är exempel och ska stämma med den faktiska IG:n och dess
   repo. `first` ska vara `true` endast vid den första publiceringen.

## Inför varje release

1. Kom överens om version enligt [versionshantering](versionshantering-och-release.md).
   Uppdatera `version` i `sushi-config.yaml`, versionshistoriken och
   `publication-request.json`; lås beroenden till publicerade versioner.
2. Granska ändringarna i en PR och kontrollera SUSHI, IG Publisher och QA.
   Kontrollera att inga patientuppgifter finns i exemplen.
3. När de gemensamma workflowen och publiceringsmålen är etablerade, verifiera
   först en publicering i en överenskommen testmiljö. Bekräfta därefter
   godkännande, behörigheter och publiceringsadress före produktionsrelease.
4. Skapa en tagg utan `v`, till exempel `1.2.0`, som matchar versionen.
   Följ upp publiceringen, kontrollera paket, sidor, länkar och versionshistorik.
   Den faktiska proceduren kan behöva ändras när workflowen har implementerats.

Mallen har `package-feed: false` i `release.yml`. Ändra inte detta förrän
paketregistrering, flöden och den nya workflowens gränssnitt har beslutats.
Lägg inte in åtkomsttoken i repot; använd godkänd hantering av GitHub-secrets
när publiceringslösningens behörigheter är kända.
