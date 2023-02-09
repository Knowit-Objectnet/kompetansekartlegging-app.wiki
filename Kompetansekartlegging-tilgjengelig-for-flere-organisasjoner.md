# Bakgrunn
Vi ønsker å bredde ut bruken av kompetansekartleggingen i Knowit. Spesielt Experience Bergen er interessert, men også flere. Dessuten kan dette på sikt være aktuelt for våre kunder enten som en ekstraservice i et partnerskap eller lisenssalg. Vi har satt oss som [mål at produktet skal brukes av flere enn Objectnet internt](https://okr.knowit.no/verktoy-for-digital-transformasjon/).

I første omgang ønsker vi endre løsningen så Knowit Experience Bergen kan logge seg på via Azure AD og ha sitt eget oppsett med egen kompetansekartlegging. Vi skal beholde Objectnet sine data (og evt. pålogging, selv om Objectnet også kan logge på med AD hvis nødvendig). De forskjellige selskapene skal ikke kunne se andres kompetansekataloger.

## Arkitektur
Dagens arkitektur for løsningen er beskrevet her:

[[/imgs/arkitektur/kompetansekartlegging-gui.png]] ??

## Behov for endringer (overordnet)
Integrasjon mot Azure AD finnes ikke i dag. Her må drift involveres for riktige rettigheter mot konsern-AD. Foreløpig implementerer vi manuelt, men på sikt ønsker vi oss mulighet til å dynamisk kunne legge på flere Azure ADer eller andre autentiseringskilder. Hvilken organisasjon du tilhører eksisterer i AD i dag og brukes som utgangspunkt.
Bygge ut datamodellen slik at vi kan ha støtte for flere organisasjoner med sine egne kompetansekataloger (innføre organisasjonsid).
Støtte ny datamodell med RBAC, slik at medlemmer av en organisasjon ikke ser andre organisasjoners data.
Vil også kreve mindre endring i Knowit Folk / og Google Sheet sitt uttrekk fra kompetansekartlegging-api.
Andre ting som kan være aktuelt er: visuell oppfrisking for å synliggjøre hvilken organisasjon man er logget inn som
Funksjonalitet vi kan tenke oss på sikt kan være: relasjoner mellom kompetansekategorier på tvers av hele Knowit, betalimgsløsning, utviklerportal med god OpenAPI (swagger) dok på alle API'er, nye URLer, produktwebsider, etc.
### Avklaringer
* Finnes nærmeste leder i AD og er det noe vi kan bruke direkte som gruppeleder? Hvordan påvirker det andre organisasjoner enn Objectnet?
# Relevante lenker
* [Github kompetansekartlegging-gui](https://github.com/knowit/kompetansekartlegging-gui/)
* [Objective Key Results](https://okr.knowit.no/verktoy-for-digital-transformasjon/)
* [Kompetansekartleggings-gui arkitektur Miro-board](https://miro.com/app/board/o9J_lulC7Es=/?invite_link_id=53065211792)
