# Versionshantering, brancher och releaser

Utveckla i en separat branch och granska ändringar via pull request innan
de förs in i `main`. Använd Codespaces eller en utvecklingsmiljö i KIM.
Mallen har även triggers för `develop`, `feature/**` och `support/**`, men
branchbyggen fungerar först när Region Stockholms återanvändbara workflows
finns och är åtkomliga.

## Versioner

Använd semantisk versionering `MAJOR.MINOR.PATCH`: major för ändringar som
bryter befintliga implementationer, minor för bakåtkompatibel funktionalitet
och patch för bakåtkompatibla rättningar. Bedöm även påverkan på profiler,
terminologi och narrativa krav. En förhandsversion kan märkas exempelvis
`1.2.0-rc1`.

Ange IG-versionen i `sushi-config.yaml`, dokumentera ändringar i
`input/pagecontent/version-history.md` och uppdatera beskrivningen i
`publication-request.json`. Uppdatera berörda profilers versionsmetadata
när de ändras. Release-taggen ska matcha IG-versionen utan `v`, exempelvis
`1.2.0`.

## Validering och publicering

Kör SUSHI och IG Publisher och granska QA före sammanslagning. Se
[förberedelser och release](forbereda-och-releasa-ig.md) för kommandon och
checklista. PR- och release-workflowen är endast platshållare tills
`regionstockholm/region-stockholm-fhir-ig-workflows` har skapats.

Avsikten är att samla publicerade artefakter och katalogen i
[regionstockholm/pub](https://github.com/regionstockholm/pub). Vägar,
versionshistorik, testpublicering och eventuell registrering av paket är
ännu inte fastställda. Bekräfta därför processen med förvaltningen innan en
tagg eller publicering görs.
