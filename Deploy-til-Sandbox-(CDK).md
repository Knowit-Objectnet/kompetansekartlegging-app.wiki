## Krav
For å kjøre kompetansekartlegging, er man nødt til å ha [npm](https://nodejs.org/en/) installert. \
Man er også nødt til å ha [AWS CLI](https://aws.amazon.com/cli/) og [CDK](https://docs.aws.amazon.com/cdk/v2/guide/work-with.html#work-with-prerequisites) installert.

Alle scriptene er skrevet i shell-script. For å kjøre disse på windows, kan man bruke WSL (Windows Subsystem for Linux) eller Git Bash.

Python scriptene i scripts-mappen krever alle at man har python 3.8, og at man har installert [boto3](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/quickstart.html)

## Forhåndssteg
Konfigurer en aws profil ved hjelp av AWS CLI-et som er knyttet opp mot sandbox-kontoen din. \
Dette gjøres ved aws configure --profile {profilnavn}

Når man har konfigurert en AWS konto ved hjelp av AWS CLI-et, kan man bruke export AWS_PROFILE={profilnavn} for å si til CDK og AWS SDK at dette er kontoen du ønsker å bruke under denne sesjonen. \
Dersom man ikke bruker export kommandoen, vil CDK og AWS SDK bruke default profilen fra AWS CLI.

I Windows er kommandoen set AWS_PROFILE={profilnavn} istedet for export

## Backend Deploy
### Install script
Før man deployer Backend til AWS kontoen, er man nødt til å installere NPM pakkene til prosjektet. Det er flere nested NPM prosjekter som trenger at man installerer pakkene (Alle lambda funksjonene i backenden, for eksempel, har hver sine pakker). \
For å gjøre denne prosessen enklere, har vi inkludert et script i Root-mappen kalt "install.sh". Dersom man kjører dette scriptet via kommandoen ./install.sh, vil den gå gjennom hver mappe og kjøre npm install. \
Dersom man ikke har lyst til å kjøre scriptet, må man kjøre npm install i mappene:

* frontend
* frontend-cdk
* cdk
* backend/functions/* (Altså hver under mappe i backend/functions)
* backend/presignup
### Deploy steg
1. Gjør export AWS_PROFILE={profilnavn} for å velge korrekt AWS konto
2. Kjør cd cdk for å bytte til Backend-mappen
3. Kjør cdk bootstrap første gangen man deployer, for å installere CDK Toolkit på AWS kontoen.
4. Lag en fil kalt cdk.context.json, og legg til et felt kalt ENV \
i. Dersom man skal deploye til PROD eller DEV så må man legge til felt kalt GOOGLE_ID, GOOGLE_SECRET og AZURE. Legg også til GOOGLE_ID og GOOGLE_SECRET er henholdsvis Google App Id og Google App Secret fra Google Cloud Platform, og brukes til å sette føderert innlogging med google. \
AZURE er metadatalenken til AzureAD for føderert innlogging. \
ii. EXCEL parameteret skrur på excel-apiet, som krever at man har Docker installert og kjørende på PC-en \
\
ENV er navnet på sandboksmiljøet. Vi støtter kun små bokstaver, tall og bindestrek. Dette burde være unikt for sandboxen (f.eks. "ksandbox") ettersom at Cognito domenet blir bygget opp fra denne. Produksjonsmiljøet har "prod" som ENV verdi, og Devmiljøet har "dev" som ENV verdi. Tom cdk.context.json fil:

For sandbox:
```
{
   "ENV": "", 
} 
```

For dev/prod:
```
{ 
    "GOOGLE_ID": "", 
    "GOOGLE_SECRET": "", 
    "AZURE": "", 
    "ENV": "", 
    "EXCEL":true 
} 
```

1. Kjør npm run deploy (Alternativt kan man bruke scriptet "deploybackend.sh" via ./deploybackend.sh)
1. Kjør npm run codegen for å generere GraphQL Scriptet som blir brukt i frontend (Dette trengs ikke å gjøre hver gang, bare hvis man har endret på GraphQL schema-et)

Alternativt kan man kjøre ./deploybackend.sh full i hovedmappen. Da kjøres både npm run deploy og npm run codegen.

### Frontend Deploy
Når man utvikler på Sandbox, vil man antageligvis ikke ha behov for å deploye frontend, ettersom at man kan kjøre den lokalt på egen PC. \
For å kjøre frontend lokalt på egen PC, bruk kommandoen cd frontend etterfulgt av npm start eller npm run start.

Dersom man ønsker å deploye frontenden til AWS for å teste at deploystacken fremdeles virker, kan man gå til hovedmappen og kjøre "deployfrontend.sh" scriptet ./deployfrontend.sh.
Scriptet går da inn i frontend-mappen og kjører npm run build, og går så inn i frontend-cdk mappen og kjører cdk deploy. \
Igjen er det viktig at man har kjørt export AWS_PROFILE={profilnavn} for å velge rett AWS konto.

### Migrering av data
Eksempel parameters.json fil:
```
{
    "source_iam_user":"ProdNavn",
    "source_graphql_api_id": "KompetanseStack",
    "source_env":"prod",
    "source_userpool_id": "eu-central-1_xxxxx",
    "destination_userpool_id": "eu-central-1_xxxxx",
    "destination_iam_user":"SandboxNavn",
    "destination_graphql_api_id":"KompetanseStack",
    "destination_env":"kstambox"
}
```

### Migrere DynamoDB data
1. Lag og fyll inn en parameters.json fil i scripts-mappen.
2. Kjør import.py scriptet
### Migrere Cognito brukere
1. Lag og fyll inn parameters.json i scripts-mappen
2. Kjør migrate_cognito.py scriptet
## Nyttige sider
* [AWS Credentials Setup](https://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/setup-credentials.html)
* [AWS CDK Docs](https://docs.aws.amazon.com/cdk/api/v2/)
* [AWS SDK Docs](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/)
* [AppSync Transformer](https://github.com/kcwinner/cdk-appsync-transformer)
* [AppSync codegen](https://github.com/kcwinner/advocacy/tree/master/cdk-amplify-appsync-helpers)