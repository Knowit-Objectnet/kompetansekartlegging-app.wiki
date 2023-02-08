## Legge til en ny organisasjon i Produksjonsmiljøet.
Man trenger at en konto med superadmin rettigheter (en cognito bruker som tilhører "admin" gruppen) går til "Rediger Organisasjoner" siden. Her trykker han "Legg til organisasjon" knappen.

## Attributtene til organisasjoner
* Navn-attributten er det navnet som blir synlig på nettsiden (F.eks. i topp-baren)
* ID-attributten er DynamoDB indeksen til organisasjonen. I neste steg må man lage cognito grupper basert på denne ID-en.
* Identifier Attribute er attributten som kommer med når brukeren logger inn første gang. Denne blir brukt av PreSignUp trigger for å koble nye kontoer opp mot organisasjonen.

Identifier Attribute kan enten være navnet på en provider i Cognito (Eksempel: "Google" for Knowit objectnet) eller et navn-verdi som kommer fra den fødererte id-provideren (Eksempel: "Knowit Experience Bergen" fra AzureAD-provideren til Knowit).

## Manuell Cognito steg
Etter at en super-admin har lagt til organisasjonen på "Rediger organisasjon" siden, er man nødt til å gå til Cognito i AWS konsollet.

I User-poolet legger man så til 3 grupper.

1. {id-attributten}
2. {id-attributten}0admin
3. {id-attributten}0groupLeader
Måten applikasjonen skiller på forskjellige organisasjoner, er ved å hente ut data og brukere som er knyttet opp mot disse cognito-gruppene.

Når organisasjonen er blitt lagt til via "Rediger organisasjoner" siden, og gruppene er blitt laget i Cognito, er det mulig for medlemmer av organisasjonen å ta i bruk Kompetansekartlegging

## Python script
1. Lag en fil kalt parameters.json (hvis ikke allerede laget) og legg til "destination_iam_user" og "destination_userpool_id"
Hvor "destination_iam_user" er AWS CLI-profilen til miljøet \
Og "destination_userpool_id" er Userpool ID-en (eksempel: "eu-central-1_xxxxxxxx")
2. Kjør kommandoen python add_cognito_groups.py {orgid} i scripts-mappen

## Lage admin brukere manuelt for organisasjon
For å lage en admin bruker for en organisasjon har man to alternativer. Det første alternativet er at personen som skal bli admin logger inn på nettsiden, slik at PreSignUpTrigger lager en ny bruker for dem og legger dem til i organisasjonen. En superadmin logger så inn i AWS Konsollet og legger personen til i {orgid}0admin gruppen.

Alternativ nr 2: En super-admin lager en ny bruker i Cognito userpoolet, hvor brukernavnet er emailen til personen som skal bli gitt adminrettigheter. Stegene for dette er:

1. Gå til Userpoolet
2. Trykk på "Users" og der etter "Create user"
3. Skriv inn e-posten til personen i Username-feltet og E-mail feltet. Pass på at de er Lowercase. "Mark email as verified" kan bli markert.
4. Pass på at boksen for "Send an invitation to the new user" ikke er avkrysset, vi ønsker ikke å sende en email til dem. (I den nye userpool UI-et er det en radio knapp for "Don't send invitation to user", velg denne)
5. Trykk "Create User"
6. Gå inn på den nye brukerprofilen i Cognito. Dette burde være i det nye Cognito UI-et, ettersom at vi er nødt til å legge til en attributt.
7. Under "Group Memberships", trykk "Add user to Group"
8. Legg brukeren til gruppen kalt {orgid} og gruppen kalt {orgid}0admin.
9. Ved siden av "User Attributes" tabellen, trykk "Edit".
10. Dersom brukeren har attributten kalt "custom:OrganizationID", pass på at det organisasjons-iden står der. Dersom den ikke har attributten, trykk "Add attribute" knappen og velg "custom:OrganizationID". Sett verdien av "custom:OrganizationID" til å være organiasjons-id. (Dette er det samme som {orgid} gruppenavnet)
11. Når man lager en bruker i AWS Konsollet, blir statusen satt til "Force change password". Denne må bli endret til "Confirmed". For å gjøre dette, må man kjøre scriptet "confirm_user.py". Scriptet trenger en parameters.json fil med "destination_iam_user" og "destination_userpool_id" definert. Gå inn i scriptet og endre linje 18 fra users = [] til users = ["{brukerNavn}"]. Kjør så scriptet med kommandoen python create_user.py
## Python script
1. Lag en fil kalt parameters.json (hvis ikke allerede laget) og legg til "destination_iam_user" og "destination_userpool_id"
Hvor "destination_iam_user" er AWS CLI-profilen til miljøet
Og "destination_userpool_id" er Userpool ID-en (eksempel: "eu-central-1_xxxxxxxx")
2. Kjør kommandoen python add_admin_user_to_org.py {adminEmail} {orgid} i scripts-mappen
Da skal organisasjonen ha en Admin bruker.

## Legge til Mal Katalog i ny organisasjon
1. Ha en parameters.json fil som inneholder "destination_iam_user", "destination_graphql_api_id", "destination_env" og "api_key".
destination_iam_user er AWS CLI profilen til miljøet kategorien skal legges til i.
destination_graphql_api_id er "KompetanseStack", og "destination_env" er det samme som "ENV" context variablen.
"api_key" er en API nøkkel som er knyttet opp mot api.kompetanse.knowit.no
2. Pass på at Boto3 er installert, og at du har Python 3.8 (eller nyere?) installert.
3. Kjør så kommandoen python create_default_form_definition.py {orgid} i scripts-mappen, hvor {orgid} er ID-en til organisasjonen du ønsker å lage en mal-katalog for
