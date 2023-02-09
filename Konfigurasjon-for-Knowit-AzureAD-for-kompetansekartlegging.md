## Dev-miljø
Det er satt opp Knowit AD-autentisering i dev-miljøet (dev.kompetanse.knowit.no). Alt er gjort manuelt i dev-poolet (arn:aws:cognito-idp:eu-central-1:400993891727:userpool/eu-central-1_znSOUo9KZ)

Følgende endringer i gjort manuelt (dette bør scriptes):

    * User sign ups allowed? Only administrators can create users

    * Added SAML-provider

        * Allowed OAuth-flow: Authorization code grant
        * Allowed OAuth Scopes: Alle
        * Callback og signout-url https://dev.kompetanse.knowit.no/ (inkludert /) Enabled SAML-provider for client _app_clientWeb Added custom attribute, company (string, 1-256, mutable)
    * Attribute-mapping:

        * http://schemas.microsoft.com/identity/claims/displayname -> Name
        * http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress -> Email
        * http://schemas.xmlsoap.org/ws/2005/05/identity/claims/company -> custom:company
Kontaktperson hos Knowit i Sverige og som styrer AD er: Hans-Johan Håland [Hans-Johan.Haland@knowit.se](mailto:Hans-Johan.Haland@knowit.se). Han har satt opp følgende i Azure:

    * EntityID: urn:amazon:cognito:sp:eu-central-1_yC8wOATLL
    * Reply-URL: https://auth.dev.kompetanse.knowit.no
    * Mapping til custom field company
## Prod-miljø
Som over, men:

UserPool:

    * Callback og signout-url https://kompetanse.knowit.no/ (inkludert /)
Azure:

    * EntityID: urn:amazon:cognito:sp:eu-central-1_XXXX (ikke klart enda)
    * Reply-URL: https://auth.kompetanse.knowit.no