# Region Stockholm FHIR Implementation Guide Template

En mall för Region Stockholms FHIR Implementation Guides (IG), med FHIR R4,
FSH-exempel, svenska innehållssidor och konfiguration för IG Publisher.
Exempelprofilen och den fiktiva patienten är endast illustrationer, inte
fastställda regionala krav.

## Nuvarande läge

Publiceringslösningen är under uppbyggnad. Samtliga GitHub Actions anropar
platshållare i `regionstockholm/region-stockholm-fhir-ig-workflows` på
taggen `v1`. Det repot och dess workflows finns inte ännu: validering,
PR-granskning, branchbyggen, städning och releaser kommer därför inte att
fungera i GitHub Actions förrän de har skapats och gjorts åtkomliga.

Målbilden är att [regionstockholm/pub](https://github.com/regionstockholm/pub)
samlar landningssida, katalog och publicerade artefakter under
`https://pub.regionstockholm.se/fhir`. Publiceringsvägar, testmiljö,
behörigheter, integration och eventuell registrering av paket behöver
beslutas och implementeras. `publication-request.json` och CI-adressen är
exempel som måste kontrolleras innan publicering.

Den lokala grafiska profilen finns i `input/images/` och `input/includes/`.
Ett planerat gemensamt repo är
`https://github.com/regionstockholm/region-stockholm-fhir-graphic-profile`;
det är ännu inte integrerat. Kontrollera logotyper och grafisk profil innan
publicering.

## Utveckla en IG

1. Skapa ett eget repo från mallen och öppna det i GitHub Codespaces via
   **Code → Codespaces → Create codespace**. Den medföljande
   `.devcontainer/devcontainer.json` anger Node.js och Java.
   Alternativt öppnas repot från en utvecklingsmiljö i KIM-plattformen;
   verktygen behöver då finnas i den miljön.
2. Installera [SUSHI](https://fshschool.org/docs/sushi/installation/) i
   utvecklingsmiljön och använd en version av
   [IG Publisher](https://github.com/HL7/fhir-ig-publisher) som projektet
   har godkänt. Se verktygens dokumentation för installation och krav.
3. Ange IG:ns `id`, `canonical`, `name`, `title`, version och utgivare i
   `sushi-config.yaml`. Den föreslagna canonical-strukturen är
   `https://pub.regionstockholm.se/fhir/ig/<namn>`; stäm av den innan första
   publiceringen och ändra den inte utan migrationsplan efter publicering.
   Uppdatera även `ig.ini` så att filnamnet innehåller samma paket-id.
4. Ersätt exemplen under `input/fsh/` och fyll i sidorna i
   `input/pagecontent/`. Ange relevanta riktlinjer och informationsunderlag
   där mallen ber om dem. Använd aldrig riktiga patientuppgifter i exempel.
5. Kör `sushi .` och bygg därefter med IG Publisher, exempelvis
   `java -jar /sökväg/till/publisher.jar -ig ig.ini`. Granska `output/qa.html`
   och åtgärda fel och relevanta varningar innan en PR.

Läs [versionshantering och release](docs/versionshantering-och-release.md)
och [förberedelser för publicering](docs/forbereda-och-releasa-ig.md).
Ingen release ska göras innan den gemensamma publiceringslösningen och dess
behörigheter har verifierats.
