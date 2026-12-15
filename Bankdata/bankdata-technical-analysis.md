# Bilag 4.2.1: Teknisk kortlægning af Bankdatas Open Banking-API

## 1. Formål og afgrænsning

Formålet med dette bilag er at dokumentere det tekniske grundlag for kortlægningen af Bankdatas Open Banking-API, hvis resultater anvendes i sammenligningsmatrixen i afsnit 4.2. Bilaget redegør for de identificerede fund, deres dokumentationsgrundlag og placering i kildematerialet med henblik på at understøtte undersøgelsens transparens, sporbarhed og efterprøvelighed.

Undersøgelsen tager udgangspunkt i et betalingsscenarie, hvor en privatkunde ønsker at initiere en indenlandsk A2A-straksbetaling i DKK til en forhandler gennem en tredjepartsudbyder.

I det fælles betalingsscenarie er debitoroplysningerne ikke kendte på forhånd, og der er ikke oprettet et AIS-samtykke.

Undersøgelsen afgrænses fra manuel indtastning af kontooplysninger og anvendelse af SCA-undtagelser. Alternative betalings- og autorisationsforløb inddrages, hvor de bidrager til forståelsen af bankintegrationens tekniske muligheder.

Den tekniske kortlægning afgrænses til betalingsinitieringstjenesten (PIS) og de tilhørende API-interaktioner, herunder betalingsautorisation, autentifikation, betalingsstatus og fejlhåndtering. Kontooplysningstjenesten (AIS) og øvrige API'er inddrages, hvor de har direkte relevans for betalingsforløbet. Bankens interne betalingsbehandling, clearing og afvikling undersøges ikke.

Kortlægningen bygger på dokumentanalyse af API-specifikationer, teknisk webdokumentation og sandbox-materiale, suppleret af interviewbaseret empiri (bilag 1).

## 2. Kildeoversigt

Kildeoversigten omfatter de tekniske og empiriske kilder, der anvendes i kortlægningen af Bankdatas Open Banking-API.

Der skelnes mellem Bankdatas egen tekniske dokumentation og interviewbaseret empiri. Kilderne er tildelt kilde-ID'er for at skabe sporbarhed mellem de identificerede fund og deres dokumentationsgrundlag. Kilde-ID'erne anvendes internt i bilaget og supplerer de almindelige kildehenvisninger.

### 2.1 API-specifikationer og sandbox-materiale

| Kilde-ID | Kilde | Kildetype | Version | Relevans for undersøgelsen | APA-henvisning |
| --- | --- | --- | --- | --- | --- |
| BD01 | [Payment API](sources/api-specifications/payment-api-v1-8-0.yaml) | OpenAPI-specifikation | 1.8.0 | Dokumentation af API-standard, API-kontrakt, endpoints, datakrav, autorisation, betalingsstatus og fejlhåndtering. | Bankdata, u.å.-i |
| BD02 | [Consent API](sources/api-specifications/psd2-api-consent-v-1-2-1.yaml) | OpenAPI-specifikation | 1.2.1 | Dokumentation af AIS-samtykke, tilhørende autorisationsforløb og håndtering af kombinerede AIS/PIS-forløb. | Bankdata, u.å.-e |
| BD03 | Bankdata Payment sandbox ([Collection](sources/sandbox/payment-sandbox.postman_collection.json), [Environment](sources/sandbox/sydbank-sandbox.postman_environment.json)) | Postman-collection og environment | Ikke angivet | Supplerende dokumentation gennem eksempler på API-kald, request-body, tokenhåndtering og betalingsrelaterede autorisationsforløb. | Bankdata, u.å.-d |
| BD14 | [Account API](sources/api-specifications/psd2-api-accountadaptor-v-1-3-1.yaml) | OpenAPI-specifikation | 1.3.1 | Dokumentation af kontoindhentning, kontooplysninger og afhængighed af AIS-samtykke. | Bankdata, u.å.-b |

BD03 omfatter både Bankdatas Postman-collection og det tilhørende Postman-environment. Ved henvisning til konkrete fund angives det, hvilken af de to filer fundet stammer fra.

### 2.2 Teknisk webdokumentation

| Kilde-ID | Kilde | Kildetype | Version | Relevans for undersøgelsen | APA-henvisning |
| --- | --- | --- | --- | --- | --- |
| BD04 | Payment | Webdokumentation | - | Forståelse af Bankdatas betalingsinitieringstjeneste og tilhørende betalingsprodukter. | Bankdata, u.å.-h |
| BD06 | Security | Webdokumentation | - | Dokumentation af sikkerhedsmodeller, autorisationsprotokoller og autentifikationsmekanismer. | Bankdata, u.å.-j |
| BD07 | Account | Webdokumentation | - | Forståelse af kontooplysningstjenesten og dens relation til betalingsinitiering | Bankdata, u.å.-a |
| BD08 | Error codes | Webdokumentation | - | Supplerende dokumentation af fejlkoder og fejlhåndtering. | Bankdata, u.å.-f |
| BD09 | App Switching | Webdokumentation | - | Dokumentation af app switching-baserede autentifikationsforløb. | Bankdata, u.å.-c |
| BD11 | FAQ | Webdokumentation | - | Supplerende forståelse af Bankdatas Open Banking-løsning. | Bankdata, u.å.-g |

### 2.3 Interviewbaseret empiri

| Kilde-ID | Kilde | Kildetype | Version | Relevans for undersøgelsen | APA-henvisning |
| --- | --- | --- | --- | --- | --- |
| IE01 | CTO-interview | Kvalitativt interview | - | Praktiske integrationserfaringer og variationer i betalingsforløb. | Bilag 1 |

Interviewbaseret empiri anvendes i anonymiseret form i den tekniske kortlægning. Af hensyn til fortrolighed offentliggøres hverken interviewmaterialet, interviewpersonernes identitet eller casevirksomhedens navn i GitHub-repositoriet. Henvisninger til IE01 refererer til interviewbilaget i hovedopgaven.

## 3. Teknisk kortlægning

Den tekniske kortlægning følger de fem kategorier og ti sammenligningskriterier i sammenligningsmatrixen i afsnit 4.2. For hvert kriterium præsenteres de identificerede fund og deres dokumentationsgrundlag. Der skelnes mellem fund, der fremgår direkte af den tekniske dokumentation, og fund, der bygger på analytisk fortolkning eller interviewbaseret empiri.

### 3.1 API-design

#### 3.1.1 API-standard

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| BD01 | Payment API v1.8.0 | Bankdata, u.å.-i |

**Identificerede fund**

| Undersøgt egenskab | Dokumenteret resultat | Kilde-ID | Placering i dokumentationen |
|---|---|---|---|
| API-standard | Berlin Group NextGenPSD2 v1.3 | BD01 | `info.description` |
| API-version | 1.8.0 | BD01 | `info.version` |
| Specifikationsversion | OpenAPI 3.0.1 | BD01 | `openapi` |

**Dokumentationsuddrag**

Uddrag 1 – API-standard (BD01, `info.description`):

> The API follows the Berlin group standard version 1.3 (errata included).
> Attributes not implemented are removed.

Uddrag 2 – API- og specifikationsversion (BD01, `openapi` og `info`):

```yaml
openapi: 3.0.1
info:
  title: PAYMENT API
  version: 1.8.0
```

#### 3.1.2 Endpoints og HTTP-metoder

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| BD01 | Payment API v1.8.0 | Bankdata, u.å.-i |

**Udvælgelsesprincip**

Kortlægningen afgrænses til API-operationer med direkte relevans for det undersøgte betalingsscenarie. Dette omfatter både operationer, der er nødvendige for gennemførelsen af en betaling, og operationer, der understøtter betalingsforløbet og den efterfølgende statushåndtering.

**Identificerede fund**

| Operation | HTTP-metode | Endpoint | operationId |
|---|---|---|---|
| Betalingsinitiering | POST | `/v1/payments/instant-domestic-credit-transfers` | `initiateInstantDomesticCreditTransfer` |
| Autorisationsinitiering | POST | `/v1/payments/instant-domestic-credit-transfers/{paymentId}/authorisations` | `startPaymentAuthorisation` |
| Betalingsoplysninger | GET | `/v1/payments/instant-domestic-credit-transfers/{paymentId}` | `getPaymentInformation` |
| Betalingsstatus | GET | `/v1/payments/instant-domestic-credit-transfers/{paymentId}/status` | `getPaymentInitiationStatus` |
| Autorisationsressourcer | GET | `/v1/payments/instant-domestic-credit-transfers/{paymentId}/authorisations` | `getPaymentInitiationAuthorisation` |
| SCA-status | GET | `/v1/payments/instant-domestic-credit-transfers/{paymentId}/authorisations/{authorisationId}` | `getPaymentInitiationScaStatus` |

Operationerne findes under `paths` i API-specifikationen og kan genfindes ved hjælp af deres `operationId`. De generiske endpoints er i tabellen tilpasset det undersøgte betalingsprodukt.

**Dokumentationsuddrag**

**Uddrag 1 – Betalingsinitiering**

Kilde-ID: BD01

Placering: `paths`

```yaml
'/v1/payments/instant-domestic-credit-transfers':
  post:
    summary: Instant Domestic Credit Transfer Payment initiation request
    operationId: initiateInstantDomesticCreditTransfer
```

**Uddrag 2 – Autorisationsinitiering**

Kilde-ID: BD01

Placering: `paths`

```yaml
'/v1/{payment-service}/{payment-product}/{paymentId}/authorisations':
  post:
    summary: Start the authorisation process for a payment initiation
    operationId: startPaymentAuthorisation
```

Bankdata beskriver autorisationsoperationen således:

> Create an authorisation sub-resource and start the authorization process.

Bankdata anvender dermed separate POST-operationer til betalingsinitiering og autorisationsinitiering, hvor betalingsautorisationen oprettes som en underressource til betalingsressourcen. Betalingsoplysninger, betalingsstatus og autorisationsoplysninger kan indhentes gennem separate GET-operationer (Bankdata, u.å.-i).

### 3.2 Datakrav

#### 3.2.1 Obligatoriske request-parametre

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| BD01 | Payment API v1.8.0 | Bankdata, u.å.-i |

**Udvælgelsesprincip**

Kortlægningen omfatter de obligatoriske betalingsoplysninger i request-body ved initiering af en indenlandsk straksbetaling, herunder obligatoriske felter i de underliggende objekter. HTTP-headers, path-parametre og query-parametre indgår ikke i kriteriet.

**Identificerede fund**

| Parameter | Betydning | Datakrav | Placering i dokumentationen |
|---|---|---|---|
| `debtorAccount` | Debitorkonto | Obligatorisk | `paymentInitiationInstaDomesticCredit_json` |
| `instructedAmount` | Betalingsbeløb | Obligatorisk | `paymentInitiationInstaDomesticCredit_json` |
| `instructedAmount.currency` | Valuta | Obligatorisk | `amount` |
| `instructedAmount.amount` | Beløb | Obligatorisk | `amount` |
| `creditorAccount` | Kreditorkonto | Obligatorisk | `paymentInitiationInstaDomesticCredit_json` |
| `requestedExecutionDate` | Ønsket betalingsdato | Valgfri | `paymentInitiationInstaDomesticCredit_json` |

De angivne schemaer findes under `components.schemas` i BD01.

**Dokumentationsuddrag**

**Uddrag 1 – Betalingsoplysninger ved straksbetaling**

Kilde-ID: BD01

Placering: `components.schemas.paymentInitiationInstaDomesticCredit_json`

```yaml
paymentInitiationInstaDomesticCredit_json:
  type: object
  required:
    - debtorAccount
    - instructedAmount
    - creditorAccount
  properties:
    debtorAccount:
      $ref: '#/components/schemas/accountReference'
    # ...
    instructedAmount:
      $ref: '#/components/schemas/amount'
    creditorAccount:
      $ref: '#/components/schemas/accountReference'
    # ...
    requestedExecutionDate:
      $ref: '#/components/schemas/requestedExecutionDate'
```

**Uddrag 2 – Krav til betalingsbeløb**

Kilde-ID: BD01

Placering: `components.schemas.amount`

```yaml
amount:
  type: object
  required:
    - currency
    - amount
  properties:
    currency:
      $ref: '#/components/schemas/currencyCode'
    amount:
      $ref: '#/components/schemas/amountValue'
```

Ved betalingsinitiering skal der angives en debitor- og kreditorkonto samt et betalingsbeløb med tilhørende valuta. Begge kontoobjekter refererer til `accountReference`, som gennemgås i afsnit 3.2.2 (Bankdata, u.å.-i).

#### 3.2.2 Debitoroplysninger

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| BD01 | Payment API v1.8.0 | Bankdata, u.å.-i |

**Identificerede fund**

| Undersøgt egenskab | Dokumenteret resultat | Kilde-ID | Placering i dokumentationen |
|---|---|---|---|
| Obligatorisk debitorkonto | `debtorAccount` er obligatorisk ved betalingsinitiering. | BD01 | `paymentInitiationInstaDomesticCredit_json` |
| Kontoidentifikatorer | IBAN eller BBAN. | BD01 | `accountReference` |
| Dansk BBAN-format | 14 cifre fordelt på 4 cifre til registreringsnummer og 10 cifre til kontonummer med eventuel nuludfyldning. | BD01 | `bban` |
| Alternative kontoformater | `otherAccountFormat` dokumenterer formater for indbetalingskort til kreditorkontoen ved almindelige indenlandske overførsler, ikke debitorkontoen. | BD01 | `otherAccountFormat` |
| Kontovaluta | `currency` ignoreres i kontoobjektet. | BD01 | `currencyCode` |

De angivne schemaer findes under `components.schemas` i BD01.

**Dokumentationsuddrag**

Kravet om obligatorisk angivelse af `debtorAccount` fremgår af afsnit 3.2.1, uddrag 1.

**Uddrag 1 – Kontoidentifikatorer**

Kilde-ID: BD01

Placering: `components.schemas.accountReference`

```yaml
accountReference:
  description: |
    Reference to an account by either
      * IBAN, of a payment account, or
      * BBAN, for payment account if there is no IBAN
  type: object
  properties:
    iban:
      $ref: '#/components/schemas/iban'
    bban:
      $ref: '#/components/schemas/bban'
    other:
      $ref: '#/components/schemas/otherAccountFormat'
    currency:
      $ref: '#/components/schemas/currencyCode'
```

**Uddrag 2 – Krav til dansk BBAN**

Kilde-ID: BD01

Placering: `components.schemas.bban`

```yaml
bban:
  description: |
    Basic Bank Account Number (BBAN) Identifier (ISO20022).

    Danish bban needs to follow this format;

    - always 14 digits
    - first 4 is the registrationnummer with padding zeroes (example 7925 here with no padding zero)
    - last 10 is the accountnumber with padding zeroes (example 1234567 here with 3 padding zeroes)

    BBAN is used in Domestic paymenttypes for both debtor- and creditorAccount.

    BBAN is used in Sepa and Cross-border payments only for debtorAccount.
  type: string
  pattern: '[a-zA-Z0-9]{1,30}'
  example: 79250001234567
```

**Uddrag 3 – Alternative kontoformater**

Kilde-ID: BD01

Placering: `components.schemas.otherAccountFormat.properties.schemeNameProprietary.description`

> 01: payment-slip 01. Used for creditorAccount in domestic-credit-transfer only.

Samme afgrænsning til kreditorkontoen fremgår af beskrivelserne for de øvrige dokumenterede formater (73, 04, 15, 71 og 75).

**Uddrag 4 – Kontovaluta**

Kilde-ID: BD01

Placering: `components.schemas.currencyCode.description`

> Ignored when used for accountReference.

**Analytisk fortolkning**

Da `debtorAccount` er obligatorisk ved betalingsinitiering, skal TPP'en have de nødvendige oplysninger til at identificere debitorkontoen inden betalingsinitieringen.

Datakravet fortæller dog ikke, hvordan oplysningerne skal indhentes, eller hvor PSU'en foretager sit kontovalg. Dette undersøges i afsnit 3.3.1 og 3.3.2.

**Dokumentationsmæssige forbehold**

Der er forskel på de datakrav, der fremgår af schemaernes tekstbeskrivelser, og de krav, der er defineret i selve schemaerne:

- `accountReference` indeholder hverken en `required`-liste eller en `oneOf`-definition, der håndhæver valget mellem IBAN og BBAN.
- Det angivne `pattern` for BBAN er mere generelt end det beskrevne krav om 14 cifre for danske BBAN-numre.

Det betyder ikke nødvendigvis, at Bankdata ikke håndhæver kravene, men at håndhævelsen ikke er fuldt defineret i OpenAPI-specifikationen.

### 3.3 Betalingsflow

#### 3.3.1 Kontovalg

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| BD01 | Payment API v1.8.0 | Bankdata, u.å.-i |
| BD04 | Payment | Bankdata, u.å.-h |
| IE01 | CTO-interview | Bilag 1 |

**Identificerede fund**

| Undersøgt egenskab | Identificeret fund | Kilde-ID | Placering i dokumentationen |
|---|---|---|---|
| Tidspunkt for kontoidentifikation | Debitorkontoen skal være identificeret inden betalingsinitieringen. | BD01 | `paymentInitiationInstaDomesticCredit_json` |
| Rækkefølge i betalingsflowet | Betalingsinitiering finder sted før betalingsautorisation. | BD04 | Figur 1 |
| Ansvar for debitoroplysninger | TPP'en skal angive debitorkontoen ved betalingsinitiering. | BD01 | `paymentInitiationInstaDomesticCredit_json` |
| Placering af kontovalg | Kontovalget vurderes at finde sted på tredjepartssiden i det undersøgte AIS-PIS-forløb. | BD01, BD04, IE01 | Afsnit 3.2.2, figur 1 og bilag 1, linje 209 |

**Dokumentationsuddrag**

**Uddrag 1 – Krav om forudgående debitoroplysninger**

Kravet om obligatorisk angivelse af `debtorAccount` fremgår af afsnit 3.2.1, uddrag 1.

**Uddrag 2 – Rækkefølge i betalingsflowet**

Kilde-ID: BD04

![Bankdatas betalingsinitieringsflow](figures/payment-signing-flow3.png)

*Figur 1: Bankdatas betalingsinitieringsflow (Bankdata, u.å.-h).*

Figuren viser, at betalingsressourcen oprettes, inden betalingsautorisationen initieres, og PSU'en omdirigeres til bankens autentifikationsforløb.

**Interviewbaseret empiri**

Kilde-ID: IE01

Placering: Bilag 1, linje 29, 53 og 209.

**Analytisk fortolkning**

Da TPP'en skal angive debitorkontoen ved betalingsinitiering, skal kontoen være identificeret, inden PSU'en omdirigeres til bankens betalingsautorisation.

På baggrund af den tekniske dokumentation og interviewbaseret empiri vurderes kontovalget i det undersøgte AIS-PIS-forløb at finde sted på tredjepartssiden inden betalingsinitieringen (Bankdata, u.å.-h, u.å.-i; bilag 1).

**Dokumentationsmæssige forbehold**

Bankdatas API-dokumentation beskriver ikke direkte kontovalgets placering i brugergrænsefladen. Fundet bygger derfor på en analytisk fortolkning, som understøttes af interviewbaseret empiri.

CTO'en beskriver kontovalgets placering som et generelt integrationsmønster for banker med krav om forudgående debitoroplysninger.

#### 3.3.2 AIS-afhængighed

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| BD01 | Payment API v1.8.0 | Bankdata, u.å.-i |
| BD02 | Consent API v1.2.1 | Bankdata, u.å.-e |
| BD03 | Bankdata Payment sandbox | Bankdata, u.å.-d |
| BD14 | Account API v1.3.1 | Bankdata, u.å.-b |
| BD07 | Account | Bankdata, u.å.-a |
| BD06 | Security | Bankdata, u.å.-j |
| IE01 | CTO-interview | Bilag 1 |

**Identificerede fund**

| Undersøgt egenskab | Identificeret fund | Kilde-ID | Placering i dokumentationen |
|---|---|---|---|
| Direkte teknisk AIS-afhængighed | Der er ikke dokumenteret krav om et forudgående AIS-samtykke ved betalingsinitiering. | BD01 | `POST /v1/payments/instant-domestic-credit-transfers` |
| Forudgående debitoroplysninger | `debtorAccount` er obligatorisk ved betalingsinitiering. | BD01 | Afsnit 3.2.2 |
| AIS-samtykke | Adgang til kontooplysninger kræver et AIS-samtykke fra PSU'en. | BD02 | `info.description` |
| Samtykkeoprettelse | AIS-samtykket oprettes som en selvstændig ressource. | BD02 | `POST /v1/consents` |
| Samtykkeautorisation | Autorisationen initieres gennem en separat API-operation. | BD02 | `POST /v1/consents/{consentId}/authorisations` |
| Kontoindhentning | Kontolisten indhentes med scopet `ais:{consentId}` og obligatorisk angivelse af `Consent-ID`. | BD14 | `GET /v1/accounts` |
| Genanvendelse af samtykke | Et eksisterende gyldigt AIS-samtykke kan anvendes ved efterfølgende kontoforespørgsler. | BD07, BD06 | Account access flow, AIS-autorisationsflow |
| Kombineret AIS/PIS | `combinedServiceIndicator` anvendes ikke. | BD02 | `consents.properties.combinedServiceIndicator` |
| Praktisk anvendelse af AIS | AIS anvendes til indhentning af ukendte debitoroplysninger inden betalingsinitiering i det beskrevne AIS-PIS-forløb. | IE01 | Bilag 1, linje 41 og 77 |
| Selvstændigt PIS-forløb | Sandbox-materialet illustrerer betalingsinitiering med kendte debitoroplysninger uden forudgående AIS. | BD03 | Mappe 0 og 1 i Postman-collectionen |

**Dokumentationsuddrag**

**Uddrag 1 – Direkte teknisk AIS-afhængighed**

Kilde-ID: BD01

Placering: `paths → /v1/payments/instant-domestic-credit-transfers → post`

Operationen anvender følgende OAuth 2.0-scope:

```yaml
security:
    - OAuth2Auth:
          - pisprepare
```

`Consent-ID` indgår ikke blandt operationens parametre. Der er dermed ikke dokumenteret et direkte krav om et forudgående AIS-samtykke ved betalingsinitiering.

Kravet om angivelse af `debtorAccount` fremgår af afsnit 3.2.1, uddrag 1.

**Uddrag 2 – Krav om AIS-samtykke**

Kilde-ID: BD02

Placering: `info.description`

> The consent is needed to be able to access account information and are given from a PSU to a TPP.

**Uddrag 3 – Oprettelse og autorisation af AIS-samtykke**

Kilde-ID: BD02

Placering: `paths`

| HTTP-metode | Endpoint | operationId |
|---|---|---|
| POST | `/v1/consents` | `createConsent` |
| POST | `/v1/consents/{consentId}/authorisations` | `startConsentAuthorisation` |

**Uddrag 4 – Kontoindhentning**

Kilde-ID: BD14

Placering: `paths → /v1/accounts → get`

```yaml
security:
    - OAuth2Auth:
          - ais:{consentId}
```

Operationen refererer desuden til følgende parameterdefinition:

```yaml
- $ref: '#/components/parameters/consentId_HEADER_mandatory'
```

**Uddrag 5 – Kombineret AIS/PIS**

Kilde-ID: BD02

Placering: `components.schemas.consents.properties.combinedServiceIndicator`

```yaml
combinedServiceIndicator:
    description: |
        If "true" indicates that a payment initiation service will be
        addressed in the same "session". Is not used.
    type: boolean
    example: false
```

**Uddrag 6 – AIS-forløb og genanvendelse af samtykke**

Kilde-ID: BD07, BD06

Placering: Account access flow og AIS-autorisationsflow.

Bankdatas illustrationer beskriver rækkefølgen mellem samtykkeoprettelse, autorisation og kontoindhentning samt genanvendelse af eksisterende AIS-samtykker.

Et udløbet access token kan desuden fornyes gennem et refresh token, uden at PSU'en nødvendigvis skal autentificeres igen.

**Uddrag 7 – Selvstændigt PIS-forløb i sandbox**

Kilde-ID: BD03

Placering: Postman-collection, `0 - Authentication (2-legged)` og `1 - Initiate Payment → instant-domestic-credit-transfers (v1)`.

| Trin | Operation | Funktion |
|---|---|---|
| 1 | Get 2-legged access token (client credentials) | Indhentning af access token med scopet `pisprepare`. |
| 2 | instant-domestic-credit-transfers (v1) | Betalingsinitiering med kendte debitoroplysninger. |

Request-body (forkortet uddrag):

```json
{
    "debtorAccount": {
        "bban": 99991234567890,
        "currency": "DKK"
    }
}
```

**Interviewbaseret empiri**

Kilde-ID: IE01

Placering: Bilag 1, linje 41 og 77.

**Analytisk fortolkning**

Bankdatas Payment API stiller ikke direkte krav om et forudgående AIS-samtykke. Kravet om angivelse af `debtorAccount` medfører dog en betinget procesmæssig afhængighed af AIS.

Inden for det afgrænsede betalingsscenarie, hvor manuel indtastning af kontooplysninger ikke indgår, er AIS nødvendigt, når debitoroplysningerne er ukendte og skal indhentes gennem bankens Open Banking-API'er.

På denne baggrund skelnes der mellem tre scenarier:

| Scenarie | Forudgående AIS-forløb |
|---|---|
| A – Kendte debitoroplysninger | Intet behov for AIS. |
| B – Ukendte debitoroplysninger med eksisterende gyldigt AIS-samtykke | Kontoindhentning gennem AIS. Eventuel fornyet autentifikation afhænger af den eksisterende autoriserede adgang. |
| C – Ukendte debitoroplysninger uden gyldigt AIS-samtykke | Samtykkeoprettelse, autorisation og kontoindhentning gennem AIS. |

Scenarie C svarer til det afgrænsede betalingsscenarie i undersøgelsen.

Den procesmæssige afhængighed af AIS udspringer dermed af Payment API'ets datakrav og ikke af et direkte krav om AIS-samtykke (Bankdata, u.å.-a, u.å.-b, u.å.-d, u.å.-e, u.å.-i, u.å.-j; bilag 1).

**Dokumentationsmæssige forbehold**

Den procesmæssige AIS-afhængighed er analytisk udledt på baggrund af den tekniske dokumentation og interviewempirien.

Den manglende anvendelse af `combinedServiceIndicator` dokumenterer, at denne specifikke mekanisme ikke anvendes, men udelukker ikke nødvendigvis andre former for kombinerede AIS-PIS-forløb.

Bankdatas illustrationer dokumenterer AIS-forløbet, men ikke den efterfølgende overgang fra AIS til PIS. Denne sammenhæng understøttes af interviewempirien.

### 3.4 Autentifikation

#### 3.4.1 SCA-forløb

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| BD01 | Payment API v1.8.0 | Bankdata, u.å.-i |
| BD02 | Consent API v1.2.1 | Bankdata, u.å.-e |
| BD03 | Bankdata Payment sandbox | Bankdata, u.å.-d |
| BD04 | Payment | Bankdata, u.å.-h |
| BD06 | Security | Bankdata, u.å.-j |
| BD07 | Account | Bankdata, u.å.-a |
| IE01 | CTO-interview | Bilag 1 |

**Udvælgelsesprincip**

Kortlægningen tager udgangspunkt i betalingsforløbet uden anvendelse af SCA-undtagelser. Der skelnes mellem antallet af separate SCA-forløb, antallet af autentifikationsfaktorer og antallet af autorisationsrelaterede API-kald.

**Identificerede fund**

| Undersøgt egenskab | Identificeret fund | Kilde-ID | Placering i dokumentationen |
|---|---|---|---|
| Betalingsautorisation | Betalingsautorisationen oprettes eksplicit, og hver ny betaling kræver et nyt PSU-autorisationsforløb. | BD01, BD06 | `startPaymentAuthorisation`, indledende beskrivelse under Security |
| SCA ved betaling | SCA indgår i betalingsautorisationsforløbet. | BD04, BD03 | `For every payment`, `2 - Authorisation` |
| SCA ved etablering af AIS | Etablering og autorisation af AIS-samtykke omfatter SCA. | BD02, BD07 | `startConsentAuthorisation`, `For every end user`, `Consent - Try it out` |
| Separate autorisationsforløb | AIS- og PIS-autorisation knyttes til henholdsvis `ais:{consentId}` og `pis:{paymentId}`. | BD06 | `Three-legged Authorization → Authorization Code Grant Flow` |
| Genanvendelse af AIS-adgang | Autoriseret kontoadgang kan genanvendes, og access tokens kan fornyes gennem refresh tokens. | BD06, BD07 | `Finishing Authorization Code Grant Flow`, `Diagram of a PSD2 flow`, `Consent - Try it out` |
| Fornyet SCA ved AIS | Bankdata beskriver fornyet SCA efter 180 dage med samme `consentId`. | BD07 | `After 180 days` |
| SCA-undtagelser | SCA-statusmodellen indeholder statusværdien `exempted`. | BD01, BD02 | `components.schemas.scaStatus` |
| Praktisk AIS-PIS-forløb | Interviewempirien understøtter opdelingen i separate autentifikationsforløb ved kontoindhentning og betalingsgodkendelse. | IE01 | Bilag 1 |

**Dokumentationsuddrag**

**Uddrag 1 – SCA ved betalingsautorisation**

Kilde-ID: BD01, BD03, BD04, BD06

Placering:
- BD01: `info.description → Security`
- BD03: `2 - Authorisation`
- BD04: `For every payment`
- BD06: Indledende beskrivelse under Security

Bankdata angiver i Payment API-specifikationen:

> All authorisations needs to be created explicit to use in the standard redirect OAuth2 flow.

Security-dokumentationen angiver desuden:

> a new PSU authorization flow is always required for each new payment

Betalingsautorisationsforløbet fremgår af figur 1 i afsnit 3.3.1 og understøttes af sandbox-materialet, hvor betalingsinitiering efterfølges af et separat autorisationsforløb.

**Uddrag 2 – SCA ved AIS-autorisation**

Kilde-ID: BD02, BD06, BD07

Placering:
- BD02: `startConsentAuthorisation`
- BD06: `Three-legged Authorization → Authorization Code Grant Flow`
- BD07: `For every end user`, `Consent - Try it out`

Oprettelse og autorisation af AIS-samtykke er dokumenteret i afsnit 3.3.2.

Bankdatas Account-dokumentation beskriver, at PSU'en gennemfører SCA ved etablering af autoriseret kontoadgang.

De separate autorisationsscopes fremgår af Security-dokumentationen:

| Tjeneste | Scope |
|---|---|
| AIS | `ais:{consentId}` |
| PIS | `pis:{paymentId}` |

Autorisationerne knyttes dermed til henholdsvis AIS-samtykket og den konkrete betaling.

**Uddrag 3 – Genanvendelse af AIS-adgang**

Kilde-ID: BD06, BD07

Placering:
- BD06: `Finishing Authorization Code Grant Flow`, `Diagram of a PSD2 flow`
- BD07: `Consent - Try it out`, `After 180 days`

Bankdata angiver under Account:

> The consent is usually only given once.

Security-dokumentationen beskriver anvendelsen af refresh tokens til fornyelse af access tokens. Account-dokumentationen beskriver desuden, at SCA-forløbet gentages efter 180 dage med samme `consentId`.

**Uddrag 4 – SCA-undtagelser**

Kilde-ID: BD01, BD02

Placering: `components.schemas.scaStatus`

Begge API-specifikationer indeholder følgende beskrivelse af statusværdien `exempted`:

> SCA was exempted for the related transaction, the related authorisation is successful.

**Interviewbaseret empiri**

Kilde-ID: IE01

Placering: Bilag 1, linje 41 og 77.

**Analytisk fortolkning**

Bankdata anvender separate autorisationsforløb for AIS og PIS. Betalingsautorisationen er knyttet til den enkelte betaling, mens autoriseret kontoadgang kan genanvendes ved efterfølgende kontoforespørgsler.

Med udgangspunkt i scenarierne fra afsnit 3.3.2 kan følgende antal SCA-forløb udledes:

| Scenarie | Forudsætning | AIS-SCA | PIS-SCA | Samlet antal SCA-forløb |
|---|---|---|---|---|
| A | Kendte debitoroplysninger. | 0 | 1 | 1 |
| B | Ukendte debitoroplysninger med genanvendelig AIS-adgang uden fornyet SCA. | 0 | 1 | 1 |
| C | Ukendte debitoroplysninger uden eksisterende AIS-samtykke. | 1 | 1 | 2 |

I det udledte betalingsforløb for scenarie C gennemfører PSU'en først et SCA-forløb i forbindelse med autorisation af AIS-samtykket og derefter et SCA-forløb i forbindelse med betalingsautorisationen.

De to SCA-forløb er dermed en konsekvens af den procesmæssige afhængighed af AIS og ikke et direkte krav om to SCA-forløb i Payment API'et.

**Dokumentationsmæssige forbehold**

Antallet af SCA-forløb er analytisk udledt på baggrund af den tekniske dokumentation og interviewempirien.

Scenarie B forudsætter, at den eksisterende AIS-adgang kan genanvendes uden fornyet SCA. Et gyldigt AIS-samtykke er ikke i sig selv tilstrækkeligt til at undgå et nyt SCA-forløb.

Selvom API-specifikationerne indeholder statusværdien `exempted`, fremgår det ikke, om SCA-undtagelser kan anvendes i det undersøgte betalingsscenarie.

#### 3.4.2 SCA-tilgang og autentifikationsmekanisme

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| BD01 | Payment API v1.8.0 | Bankdata, u.å.-i |
| BD02 | Consent API v1.2.1 | Bankdata, u.å.-e |
| BD03 | Bankdata Payment sandbox | Bankdata, u.å.-d |
| BD04 | Payment | Bankdata, u.å.-h |
| BD06 | Security | Bankdata, u.å.-j |
| BD09 | App Switching | Bankdata, u.å.-c |

**Identificerede fund**

| Undersøgt egenskab | Dokumenteret resultat | Kilde-ID | Placering i dokumentationen |
|---|---|---|---|
| SCA-tilgang | Redirect anvendes som fast SCA-tilgang ved AIS- og PIS-autorisation. | BD01, BD02 | `TPP-Redirect-Preferred`, `ASPSP-SCA-Approach` |
| Autorisationsframework og identitetsprotokol | OAuth 2.0 og OpenID Connect (OIDC). | BD01, BD02, BD06 | `info.description`, `Three-legged Authorization` |
| Autorisationsflow | Authorization Code Grant Flow. | BD03, BD06 | `2 - Authorisation`, `Authorization Code Grant Flow` |
| Sikkerhedsmekanisme | PKCE med S256. | BD03, BD06 | `Build SCA authorization URL (see console)`, `Authorization Code Grant Flow` |
| OAuth Discovery | Autorisationsserverens konfiguration indhentes gennem det returnerede `scaOAuth`-link. | BD03, BD06 | `Get SCA OAuth well-known`, `Authorization Code Grant Flow` |
| Redirect-håndtering | Redirect-URI håndteres gennem OAuth-flowet frem for Berlin Groups redirect-headers. | BD01, BD02 | `TPP-Redirect-URI`, `TPP-Nok-Redirect-URI` |
| Autentifikationsmekanismer | MitID og betinget mobilbankbaseret autentifikation. | BD06 | `AuthorizationURI parameter descriptions` |
| Valg af autentifikationstype | Angives af TPP'en gennem parameteren `acr`. | BD03, BD06 | `Build SCA authorization URL (see console)`, `AuthorizationURI parameter descriptions` |
| App switching | App switching til MitID-appen understøttes. Direkte app switching til mobilbanken er ikke entydigt dokumenteret. | BD06, BD09 | `AuthorizationURI parameter descriptions`, `App Switching` |

**Dokumentationsuddrag**

**Uddrag 1 – Redirect som fast SCA-tilgang**

Kilde-ID: BD01, BD02

Placering: `components.parameters.TPP-Redirect-Preferred`

Begge API-specifikationer indeholder følgende parameterbeskrivelse:

```yaml
description: |
    The parameter is not used. The SCA approach is always redirect.
```

Dette understøttes af definitionen af `ASPSP-SCA-Approach` under `components.headers`:

```yaml
ASPSP-SCA-Approach:
    description: >
        This data element containes the fixed SCA Approach REDIRECT (OAuth SCA
        approach).
    schema:
        type: string
        enum:
            - EMBEDDED
            - DECOUPLED
            - REDIRECT
        example: REDIRECT
    required: false
```

Selvom enum-listen indeholder flere SCA-tilgange, angiver tekstbeskrivelsen, at Bankdata anvender redirect som fast SCA-tilgang.

Placering: `components.parameters.TPP-Redirect-URI` og `components.parameters.TPP-Nok-Redirect-URI`

Begge parametre indeholder følgende beskrivelse:

```yaml
description: |
    The parameter is not used. The OAuth flow handles the redirect-URI.
```

**Uddrag 2 – OAuth 2.0/OIDC-baseret autorisationsflow**

Kilde-ID: BD03, BD06

Placering:
- BD03: `2 - Authorisation`
- BD06: `Three-legged Authorization → Authorization Code Grant Flow`

Security-dokumentationen beskriver et OAuth 2.0/OIDC-baseret Authorization Code Grant Flow. Dette understøttes af følgende operationer i Postman-collectionen:

| Operation | Funktion |
|---|---|
| `Start authorisation` | Oprettelse af autorisationsressource og indhentning af `scaOAuth`. |
| `Get SCA OAuth well-known` | Indhentning af autorisationsserverens konfiguration. |
| `Build SCA authorization URL (see console)` | Konstruktion af autorisations-URL med OAuth- og PKCE-parametre. |
| `Exchange code for 3-legged token (reference / template only)` | Eksempel på udveksling af authorization code til access token. |

PSU'en omdirigeres til bankens autorisationsmiljø og tilbageføres efter autorisationsforløbet til TPP'ens redirect-URI.

Tokenudvekslingen er angivet som et referenceeksempel i Postman-collectionen og dokumenterer ikke i sig selv, at operationen er nødvendig i alle PIS-forløb.

**Uddrag 3 – PKCE og autorisationsparametre**

Kilde-ID: BD03, BD06

Placering:
- BD03: `Build SCA authorization URL (see console) → event → prerequest → script`
- BD06: `Authorization Code Grant Flow`, `AuthorizationURI parameter descriptions`

Postman-collectionen indeholder følgende JavaScript-uddrag:

```javascript
var verifier = rnd(64);
var challenge = b64url(CryptoJS.SHA256(verifier));
var state = rnd(32);
pm.environment.set('codeVerifier', verifier);
pm.environment.set('oauthState', state);
```

Ved konstruktion af autorisations-URL'en anvendes følgende parameter:

```javascript
+ '&code_challenge_method=S256&code_challenge=' + challenge
```

Uddragene illustrerer anvendelsen af PKCE med S256.

Følgende parametre indgår i sandbox-eksemplet:

| Parameter | Værdi eller funktion |
|---|---|
| `response_type` | `code` |
| `response_mode` | `query` |
| `prompt` | `login` |
| `ui_locales` | Brugergrænsefladens sprog. |
| `client_id` | Identifikation af OAuth-klienten. |
| `scope` | Autorisationens omfang. |
| `state` | Sammenknytning af autorisationsanmodning og callback. |
| `code_challenge_method` | `S256` |
| `code_challenge` | PKCE challenge. |
| `redirect_uri` | TPP'ens redirect-URI. |
| `acr` | Autentifikationstype. |

Tabellen omfatter de identificerede parametre i sandbox-eksemplet og ikke en fuldstændig kortlægning af obligatoriske autorisationsparametre.

**Uddrag 4 – Autentifikationsmekanismer**

Kilde-ID: BD06

Placering: `AuthorizationURI parameter descriptions`

| acr | Autentifikationsmekanisme | Relevans for undersøgelsen |
|---|---|---|
| `psd2` | MitID | Privatkunder på mobil og desktop. |
| `psd2_mobile` | Mobilbankbaseret autentifikation | Privatkunder under bestemte tekniske forudsætninger. |
| `psd2_erhverv` | MitID til erhvervskunder | Uden for undersøgelsens afgrænsning. |

Mobilbankbaseret autentifikation kræver, at autorisationsforløbet initieres fra en mobilapp, og at kundens mobilbank er installeret og aktiveret på samme enhed.

Ved anvendelse af `psd2_mobile` er `prompt=login` obligatorisk. Autentifikationstypen er ikke tilgængelig i sandboxmiljøet.

**Uddrag 5 – Ansvarsfordeling ved autentifikation**

Kilde-ID: BD06

Placering: `Finishing Authorization Code Grant Flow`

Bankdata beskriver den underliggende autentifikationsproces således:

> What happens next is basically a black box to the TPP.

TPP'en konfigurerer og initierer autorisationsforløbet, mens den konkrete autentifikation håndteres i bankens autorisationsmiljø.

**Uddrag 6 – App switching**

Kilde-ID: BD06, BD09

Placering:
- BD06: `AuthorizationURI parameter descriptions`
- BD09: `App Switching`

Bankdata angiver under App Switching:

> App switching is only supported for the MitID code app.

Følgende mekanismer og parametre indgår i dokumentationen:

| Mekanisme eller parameter | Funktion |
|---|---|
| Android Custom Tabs | Initiering af autorisationsforløb fra en Android-app. |
| iOS SFSafariViewController | Initiering af autorisationsforløb fra en iOS-app. |
| Android App Links | Tilbageføring til TPP'ens Android-app. |
| iOS Universal Links | Tilbageføring til TPP'ens iOS-app. |
| `return_app_url` | Returadresse til TPP'ens app. |
| `return_app_type` | Applikationstype i forbindelse med app switching. |

Understøttelse af mobilbankbaseret autentifikation dokumenterer ikke i sig selv understøttelse af direkte app switching til mobilbanken.

**Analytisk fortolkning**

Dokumentationen peger på samme overordnede autorisationsmodel ved MitID og mobilbankbaseret autentifikation. Den underliggende autentifikationsmekanisme håndteres i bankens autorisationsmiljø.

TPP'en skal derfor ikke nødvendigvis implementere separate autorisationsflows for de forskellige autentifikationsmekanismer. Valget af autentifikationstype medfører dog forskellige tekniske parametre og forudsætninger, som TPP'en skal håndtere.

**Dokumentationsmæssige forbehold**

Der er identificeret følgende forskelle og uklarheder i dokumentationen:

| Dokumentationsmæssigt forhold | Kilde-ID og placering | Betydning for kortlægningen |
|---|---|---|
| `ASPSP-SCA-Approach` indeholder flere enum-værdier, mens tekstbeskrivelsen angiver redirect som fast SCA-tilgang. | BD01, BD02: `components.headers.ASPSP-SCA-Approach` | Enum-værdierne dokumenterer ikke i sig selv understøttelse af embedded eller decoupled SCA. |
| API-specifikationerne angiver, at `NEMID_OTP` altid anvendes, mens Security-dokumentationen beskriver MitID og mobilbankbaseret autentifikation. | BD01, BD02: `components.schemas.authenticationType`. BD06: `AuthorizationURI parameter descriptions` | Security-dokumentationen anvendes som primær kilde til autentifikationsmekanismer. |
| Payment-dokumentationen angiver `PIS:authorisationId`, mens Security-dokumentationen angiver `pis:{paymentId}`. | BD04: `Try it out`. BD06: `Authorization Code Grant Flow` | Security-dokumentationen anvendes som primær kilde til autorisationsscopes. Den konkrete værdi er ikke verificeret. |
| Sandbox-scriptet anvender `sepaPaymentId`, mens operationens beskrivelse henviser til `paymentId`. | BD03: `Build SCA authorization URL (see console)` | Sandbox-scriptet kan ikke uden videre anvendes som direkte integrationsvejledning. |
| Dokumentationen beskriver forskellige betingelser for angivelse af `return_app_url` og `return_app_type`. | BD06: `AuthorizationURI parameter descriptions`. BD09: `App Switching` | De præcise betingelser for parametrene kan ikke entydigt fastslås. |

De identificerede forskelle ændrer ikke det overordnede fund om Bankdatas SCA-tilgang og autorisationsmodel, men begrænser muligheden for at fastslå konkrete tekniske detaljer.

### 3.5 Respons- og statushåndtering

#### 3.5.1 Betalings- og autorisationsstatus

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| BD01 | Payment API v1.8.0 | Bankdata, u.å.-i |
| BD03 | Bankdata Payment sandbox | Bankdata, u.å.-d |
| BD04 | Payment | Bankdata, u.å.-h |
| BD11 | FAQ | Bankdata, u.å.-g |

**Identificerede fund**

| Undersøgt egenskab | Dokumenteret resultat | Kilde-ID | Placering i dokumentationen |
|---|---|---|---|
| Respons ved betalingsinitiering | HTTP 201 med obligatorisk `transactionStatus`, `paymentId` og `_links`. | BD01 | `paymentInitationRequestResponse-201` |
| Betalingsstatusmodel | Otte deklarerede ISO 20022-baserede statusværdier. | BD01 | `transactionStatus` |
| Indhentning af betalingsstatus | Separat GET-operation med HTTP 200 og `transactionStatus`. | BD01 | `getPaymentInitiationStatus`, `paymentInitiationStatusResponse-200_json` |
| Respons ved autorisationsinitiering | HTTP 201 med obligatorisk `scaStatus`, `authorisationId` og `_links`. | BD01 | `startPaymentAuthorisation`, `startScaprocessResponse` |
| SCA-statusmodel | Fem særskilte statusværdier for SCA-forløbet. | BD01 | `scaStatus` |
| Indhentning af SCA-status | Separat GET-operation med HTTP 200 og `scaStatus` i responsmodellen. | BD01 | `getPaymentInitiationScaStatus`, `scaStatusResponse` |
| Adgang til statusressourcer | Begge statusoperationer anvender scopet `pisprepare`. Sandbox-eksemplerne anvender et 2-legged access token. | BD01, BD03 | Statusoperationernes `security`, Postman-mappe 0, 1 og 2 |
| Identifikation af statusressourcer | Betalingsstatusforespørgslen konstrueres ud fra betalingsidentifikator, API-version og betalingsprodukt. SCA-statusforespørgslen anvender et returneret link. | BD03 | `Get payment status`, `Start authorisation`, `Get Authorisation SCA status` |
| Produktspecifik statushåndtering | Straksbetalinger kan ifølge Bankdatas FAQ ikke være pending. | BD11 | `Payments` |
| Sandbox-adfærd | Statiske responsdata uden ændringer i betalingsstatus. | BD03, BD04 | `info.description`, `Mockdata` |

De angivne schemaer findes under `components.schemas` i BD01.

**Dokumentationsuddrag**

**Uddrag 1 – Respons ved betalings- og autorisationsinitiering**

Kilde-ID: BD01

Placering: `components.schemas.paymentInitationRequestResponse-201` og `components.schemas.startScaprocessResponse`

```yaml
paymentInitationRequestResponse-201:
  type: object
  required:
    - transactionStatus
    - paymentId
    - _links
```

```yaml
startScaprocessResponse:
  type: object
  required:
    - scaStatus
    - authorisationId
    - _links
```

Betalingsstatus og SCA-status returneres allerede ved oprettelsen af henholdsvis betalingsressourcen og autorisationsressourcen.

**Uddrag 2 – Betalingsstatusmodel**

Kilde-ID: BD01

Placering: `components.schemas.transactionStatus`

```yaml
type: string
enum:
  - ACSC
  - ACSP
  - ACWC
  - RCVD
  - PDNG
  - RJCT
  - CANC
  - PATC
example: ACCP
```

Nedenstående tabel sammenfatter statusdefinitionerne fra schemaets `description` på dansk.

| Status | Betegnelse | Betydning |
|---|---|---|
| RCVD | Received | Betalingsinitieringen er modtaget. |
| ACSP | AcceptedSettlementInProcess | Forudgående kontroller er gennemført, og betalingsinitieringen er accepteret til gennemførelse. |
| ACSC | AcceptedSettlementCompleted | Afviklingen på debitorens konto er gennemført. |
| ACWC | AcceptedWithChange | Betalingsinstruktionen er accepteret med ændringer. |
| PDNG | Pending | Betalingen afventer yderligere kontrol og statusopdatering. |
| RJCT | Rejected | Betalingsinitieringen eller den enkelte transaktion er afvist. |
| CANC | Cancelled | Betalingsinitieringen er annulleret inden gennemførelse. |
| PATC | PartiallyAcceptedTechnical | Syntaktisk og semantisk validering er gennemført, men ikke alle nødvendige autentifikationer er udført. |

Definitionen af `ACSC` lyder:

> Settlement on the debtor s account has been completed.

**Uddrag 3 – SCA-statusmodel**

Kilde-ID: BD01

Placering: `components.schemas.scaStatus`

```yaml
type: string
enum:
  - scaMethodSelected
  - started
  - finalised
  - failed
  - exempted
example: scaMethodSelected
```

| Status | Betydning |
|---|---|
| `scaMethodSelected` | Første rapporterede status i stedet for `received`. SCA-metoden vælges implicit, da kun én metode er tilgængelig. |
| `started` | SCA-forløbet er påbegyndt. |
| `finalised` | SCA-forløbet er gennemført succesfuldt. |
| `failed` | SCA-forløbet er mislykket. |
| `exempted` | SCA er undtaget, og den tilhørende autorisation er succesfuld. |

SCA-undtagelser er afgrænset fra det undersøgte betalingsscenarie, jf. afsnit 3.4.1.

**Uddrag 4 – Indhentning af betalings- og autorisationsstatus**

Kilde-ID: BD01

Placering: `getPaymentInitiationStatus`, `getPaymentInitiationScaStatus` og de tilhørende responsschemaer.

De to GET-operationer fremgår af afsnit 3.1.2.

Responsmodel for betalingsstatus:

```yaml
paymentInitiationStatusResponse-200_json:
  type: object
  required:
    - transactionStatus
  properties:
    transactionStatus:
      $ref: '#/components/schemas/transactionStatus'
```

Responsmodel for SCA-status:

```yaml
scaStatusResponse:
  description: Body of the JSON response with SCA Status
  type: object
  properties:
    scaStatus:
      $ref: '#/components/schemas/scaStatus'
```

I modsætning til `transactionStatus` er `scaStatus` ikke angivet som obligatorisk i den tilhørende GET-responsmodel.

Begge GET-operationer deklarerer følgende sikkerhedskrav:

```yaml
security:
  - OAuth2Auth:
      - pisprepare
```

Responsmodellen for betalingsstatus indeholder ikke særskilte felter for tidspunktet for seneste statusændring, årsagen til statusværdien eller bekræftelse af kreditering på kreditors konto.

**Uddrag 5 – Statusforespørgsler i sandbox**

Kilde-ID: BD03

Placering:
- `0 - Authentication (2-legged)`
- `1 - Initiate Payment`
- `2 - Authorisation`
- Postman-environment: `Sydbank sandbox`

| Operation | Funktion | Forventet HTTP-status |
|---|---|---|
| `instant-domestic-credit-transfers (v1)` | Gemmer `paymentId`, `paymentVersion` og `paymentProduct`. | 201 |
| `Get payment status` | Indhenter betalingsstatus ud fra de gemte miljøvariabler. | 200 |
| `Start authorisation` | Gemmer `authorisationId` og links til OAuth Discovery og SCA-status. | 201 |
| `Get Authorisation SCA status` | Indhenter SCA-status gennem det returnerede statuslink. | 200 |

Betalingsstatusforespørgsel:

```http
GET {{resourceHost}}/{{basePath}}/{{paymentVersion}}/payments/{{paymentProduct}}/{{paymentId}}/status
```

SCA-statusforespørgsel:

```http
GET {{resourceHost}}/{{basePath}}/{{scaStatus}}
```

Begge forespørgsler anvender `{{accessToken}}` som bearer-token. Postman-collectionen og det tilhørende environment dokumenterer, at dette token indhentes gennem Client Credentials Grant med scopet `pisprepare`.

**Uddrag 6 – Produktspecifik statushåndtering**

Kilde-ID: BD11

Placering: `Payments → Why is an instant payment rejected instantly after PSU signed the payment?`

> An instant payment cannot be pending and will therefore immediately be rejected

Bankdata nævner utilstrækkelige midler og overskridelse af den daglige beløbsgrænse som eksempler på årsager til afvisning.

**Analytisk fortolkning**

Bankdata anvender separate statusmodeller for betalingsressourcen og autorisationsressourcen. Der skelnes derfor mellem HTTP-status, betalingsstatus og SCA-status. Et succesfuldt API-kald eller SCA-forløb er ikke i sig selv ensbetydende med, at betalingen er gennemført.

Statusværdien `ACSC` angiver, at afviklingen på debitorens konto er gennemført. Det fremgår dog ikke af statusdefinitionen, om beløbet er krediteret på kreditors konto. Statusværdien kan derfor ikke alene anvendes som bekræftelse på, at beløbet er modtaget på forhandlerens konto.

Der skelnes desuden mellem Payment API'ets generelle statusmodel og statusværdiernes anvendelse ved straksbetalinger. Selvom `PDNG` indgår i den generelle statusmodel, angiver Bankdatas FAQ, at straksbetalinger ikke kan være pending (Bankdata, u.å.-g, u.å.-i).

**Dokumentationsmæssige forbehold**

| Dokumentationsmæssigt forhold | Betydning for kortlægningen |
|---|---|
| `ACCP` anvendes som eksempel i `transactionStatus`, men indgår ikke i enum-listen (BD01). | Værdien medtages ikke som deklareret betalingsstatus. |
| Statusmodellen anvendes på tværs af betalingsprodukter (BD01). | Det kan ikke fastslås, at alle deklarerede statusværdier forekommer ved indenlandske straksbetalinger. |
| Der er ikke identificeret en fuldstændig produktspecifik transitionsmodel. | Rækkefølgen af statusændringer og sammenhængen mellem betalingsstatus og SCA-status kan ikke fastslås. |
| Sandboxmiljøet anvender statiske responsdata (BD03, `info.description`; BD04, `Mockdata`). | Ændringer i betalingsstatus kan ikke undersøges gennem det dokumenterede sandbox-forløb. |
| De undersøgte Postman-operationer indeholder tomme `response`-arrays (BD03). | Collectionen indeholder ikke gemte responseksempler, der dokumenterer faktisk returnerede statusværdier. |

#### 3.5.2 Fejlhåndtering

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| BD01 | Payment API v1.8.0 | Bankdata, u.å.-i |
| BD03 | Bankdata Payment sandbox | Bankdata, u.å.-d |
| BD08 | Error codes | Bankdata, u.å.-f |
| BD11 | FAQ | Bankdata, u.å.-g |

**Udvælgelsesprincip**

Kortlægningen omfatter de seks PIS-operationer fra afsnit 3.1.2 samt det tilhørende OAuth-autorisationsforløb. AIS-specifikke fejlmodeller og annulleringsoperationer indgår ikke i kriteriet.

**Identificerede fund**

| Undersøgt egenskab | Dokumenteret resultat | Kilde-ID | Placering i dokumentationen |
|---|---|---|---|
| HTTP-fejlstatuskoder | Fælles og operationsspecifikke HTTP-fejlstatuskoder. | BD01 | De seks udvalgte operationers `responses` |
| PIS-fejlkoder | Specifikke fejlkoder knyttet til HTTP-statuskoder. | BD01 | `components.schemas.MessageCodeXXX_PIS` |
| Fejlresponsformater | NextGenPSD2- og RFC 7807-baserede fejlmodeller for HTTP 400, 401, 403, 404, 405 og 409. | BD01 | `components.responses` |
| Informationsindhold | Specifikke fejlkoder og mulighed for uddybende fejlbeskrivelser. | BD01 | `Error400_NG_PIS`, `tppMessage400_PIS`, `Error400_PIS` |
| Fejl uden deklareret respons-body | HTTP 406, 408, 415, 429, 500 og 503 har ingen deklareret `content`. | BD01 | `components.responses` |
| OAuth-fejlmodel | Specifikke fejlkoder, fejlbeskrivelser og information om, hvorvidt fejlmeddelelsen allerede er vist til PSU'en. | BD08 | `Error codes`, JSON-eksempel |
| Afhjælpning | Enkelte OAuth-fejlbeskrivelser indeholder anbefalede handlinger. | BD08 | `Error Code / Description` |
| Fejlkorrelation | `X-Request-ID` og betinget tilgængelige fejlkorrelations-ID'er. | BD01, BD08 | `components.headers.X-Request-ID`, `Error codes` |
| Betalingsafvisninger | Begrænset adgang til oplysninger om årsager til betalingsafvisninger. | BD11 | `Payments` |
| Sandbox-testscenarier | Ingen identificerede negative tests for det undersøgte betalingsprodukt. | BD03 | Postman-collectionens testscripts |

**Dokumentationsuddrag**

**Uddrag 1 – HTTP-fejlstatuskoder og PIS-fejlkoder**

Kilde-ID: BD01

Placering: `paths`, de udvalgte operationers `responses`.

| operationId | Deklarerede HTTP-fejlstatuskoder |
|---|---|
| `initiateInstantDomesticCreditTransfer` | 400, 401, 403, 406, 429, 500 |
| `getPaymentInformation` | 400, 401, 403, 404, 405, 406, 408, 409, 415, 429, 500, 503 |
| `getPaymentInitiationStatus` | 400, 401, 403, 404, 406, 429, 500 |
| `startPaymentAuthorisation` | 400, 401, 403, 404, 406, 409, 429, 500 |
| `getPaymentInitiationAuthorisation` | 400, 401, 403, 404, 406, 429, 500 |
| `getPaymentInitiationScaStatus` | 400, 401, 403, 404, 406, 429, 500 |

API-specifikationen definerer desuden specifikke PIS-fejlkoder under `components.schemas.MessageCodeXXX_PIS`.

| HTTP-status | Eksempler på deklarerede PIS-fejlkoder |
|---|---|
| 400 | `FORMAT_ERROR`, `PARAMETER_NOT_CONSISTENT`, `PAYMENT_FAILED`, `EXECUTION_DATE_INVALID` |
| 401 | `CERTIFICATE_INVALID`, `SIGNATURE_INVALID`, `TOKEN_INVALID`, `TOKEN_EXPIRED` |
| 403 | `CONSENT_UNKNOWN`, `SERVICE_BLOCKED`, `RESOURCE_UNKNOWN`, `PRODUCT_INVALID` |
| 404 | `RESOURCE_UNKNOWN`, `PRODUCT_UNKNOWN` |
| 405 | `SERVICE_INVALID` |
| 409 | `STATUS_INVALID` |

Tabellen indeholder udvalgte eksempler. De fulde enum-lister fremgår af BD01.

**Uddrag 2 – Fejlresponsformater og informationsindhold**

Kilde-ID: BD01

Placering: `components.responses.BAD_REQUEST_400_PIS`

```yaml
content:
  application/json:
    schema:
      $ref: '#/components/schemas/Error400_NG_PIS'
  application/problem+json:
    schema:
      $ref: '#/components/schemas/Error400_PIS'
```

Begge medietyper er deklareret for HTTP-statuskoderne 400, 401, 403, 404, 405 og 409.

De øvrige undersøgte fejlresponser (406, 408, 415, 429, 500 og 503) indeholder ikke en deklareret `content`-definition.

Nedenstående tabel sammenfatter de to fejlmodeller med udgangspunkt i HTTP 400.

Placering: `components.schemas.Error400_NG_PIS`, `tppMessage400_PIS` og `Error400_PIS`.

| Egenskab | NextGenPSD2 | RFC 7807 |
|---|---|---|
| Medietype | `application/json` | `application/problem+json` |
| Responsstruktur | `tppMessages` | Problemobjekt |
| Obligatoriske felter | `category` og `code` i det enkelte meddelelsesobjekt | `type` og `code` |
| Fejlkategori | `ERROR` eller `WARNING` | Ikke særskilt defineret |
| Valgfrie beskrivelsesfelter | `path`, `text` | `title`, `detail` |
| Yderligere fejl | Flere objekter i `tppMessages` | `additionalErrors` |
| Links | `_links` | `_links` |

I NextGenPSD2-modellen er `tppMessages` ikke angivet som obligatorisk, selvom `category` og `code` er obligatoriske i de enkelte meddelelsesobjekter.

**Uddrag 3 – OAuth-fejlmodel og fejlkoder**

Kilde-ID: BD08

Placering: `Error codes`, indledning, JSON-eksempel og `Error Code / Description`.

Bankdata kommunikerer fejl i OAuth-autorisationsforløbet gennem `error` og `error_description`. Hvis sidstnævnte indeholder præfikset `base64UrlEnc-`, kan den resterende værdi afkodes efter den beskrevne kodning.

Dokumentationens JSON-eksempel:

```json
{
  "Description": "A technical error has occurred (error code {0}).",
  "Displayed": "true",
  "Code": "CUR_ERR022"
}
```

| Felt | Betydning |
|---|---|
| `Description` | Fejlbeskrivelse tiltænkt PSU'en. |
| `Displayed` | Angiver, om fejlmeddelelsen allerede er vist til PSU'en. |
| `Code` | Identifikation af fejltypen. |

Hvis banken ikke allerede har vist en fejlmeddelelse, bør TPP'en præsentere en passende meddelelse for PSU'en.

Bankdata dokumenterer følgende OAuth-fejlkoder. Beskrivelserne er sammenfattet på dansk.

| Fejlkode | Betydning |
|---|---|
| `CUR_ERR021` | Teknisk fejl. |
| `CUR_ERR022` | Teknisk fejl med fejlreference. |
| `CUR_ERR023` | Systemfejl; forsøg senere eller kontakt support. |
| `CUR_ERR024` | Teknisk fejl med yderligere beskrivelse. |
| `CUR_CAN021` | Login annulleret. |
| `CUR_LOCK21` | Adgang blokeret; kontakt banken. |
| `CUR_CAN002` | PSU'en har annulleret login. |
| `CUR_CAN003` | Autentifikationssessionen er udløbet. |
| `CUR_SRV001` | Teknisk fejl; kontakt banken. |

Anbefalede handlinger fremgår af enkelte fejlbeskrivelser, men er ikke defineret som selvstændige felter i den beskrevne fejlmodel.

**Uddrag 4 – Fejlkorrelation**

Kilde-ID: BD01, BD08

Placering:
- BD01: `components.headers.X-Request-ID`
- BD08: `Error codes`, teksten før fejlkodetabellen.

```yaml
X-Request-ID:
  description: ID of the request, unique to the call, as determined by the initiating party.
  required: true
  schema:
    type: string
    format: uuid
```

Alle fejlresponsdefinitioner, der refereres til af de seks undersøgte operationer, indeholder `X-Request-ID` og `Location` som responsheaders.

Bankdata beskriver desuden anvendelsen af fejlkorrelations-ID'er i forbindelse med OAuth-fejl. Når disse er tilgængelige, kan de anvendes til at identificere fejlscenariet i serverlogfiler.

Der er ikke dokumenteret en sammenhæng mellem disse korrelations-ID'er og `X-Request-ID`.

**Uddrag 5 – Årsager til betalingsafvisninger**

Kilde-ID: BD11

Placering: `FAQ → Payments`

Bankdatas FAQ beskriver følgende forhold:

- Ved spørgsmål om årsagen til betalingsafvisninger henviser Bankdata til kundekonfidentialitet og anbefaler, at PSU'en kontakter banken.
- Straksbetalinger afvises frem for at være pending, eksempelvis ved utilstrækkelige midler eller overskridelse af den daglige beløbsgrænse.
- Årsager til betalinger med pending-status er ifølge Bankdata ikke tilgængelige via API'et af hensyn til kundekonfidentialitet.

Produktspecifik statushåndtering ved straksbetalinger er desuden dokumenteret i afsnit 3.5.1, uddrag 6.

**Uddrag 6 – Fejlscenarier i sandbox**

Kilde-ID: BD03

Placering: Postman-collectionens testscripts.

Der er ikke identificeret negative HTTP-statustests for det undersøgte betalingsprodukt.

Collectionen indeholder ét identificeret negativt testscenarie, `Delete domestic-credit-transfers 409`, med følgende forventede HTTP-status:

```javascript
pm.response.to.have.status(409);
```

Operationen vedrører annullering af en almindelig indenlandsk betaling og ligger derfor uden for undersøgelsens afgrænsning.

De undersøgte operationers `response`-arrays er tomme, og collectionen indeholder dermed ikke gemte fejlresponser for det undersøgte betalingsprodukt.

**Analytisk fortolkning**

Bankdata anvender strukturerede fejlmodeller, hvor specifikke fejlkoder supplerer HTTP-statuskoden med information om fejltypen. De valgfrie beskrivelsesfelter betyder dog, at en uddybende fejlårsag ikke er garanteret.

Der skelnes mellem fejl ved API-kald, fejl i autorisationsforløbet og afvisninger af selve betalingen. En succesfuld statusforespørgsel kan eksempelvis returnere en afvist betaling (`RJCT`) eller et mislykket SCA-forløb (`failed`), uden at selve API-kaldet er mislykket.

OAuth-fejlmodellen indeholder gennem `Displayed` information om, hvorvidt banken allerede har vist fejlmeddelelsen til PSU'en. Feltet understøtter dermed ansvarsfordelingen mellem banken og TPP'en i forbindelse med præsentation af fejlmeddelelser.

Der skelnes dog mellem information om præsentation af en fejlmeddelelse og information om, hvordan fejlen kan afhjælpes. Anbefalede handlinger fremgår af enkelte fejlbeskrivelser, men ikke som selvstændige maskinlæsbare felter.

Bankdatas FAQ peger desuden på kundekonfidentialitet som en begrænsning for videregivelse af oplysninger om betalingsafvisninger.

**Dokumentationsmæssige forbehold**

| Dokumentationsmæssigt forhold | Betydning for kortlægningen |
|---|---|
| To deklarerede fejlresponsformater | Det faktiske valg af medietype i produktionsmiljøet er ikke verificeret. |
| Fejlresponser uden `content` | Manglende responsdefinition dokumenterer ikke, at respons-body altid er tom. |
| `MessageCode405_PIS` beskrives i relation til betalingsannullering, selvom HTTP 405 også er deklareret for `getPaymentInformation`. | Den konkrete anvendelse af fejlkoden ved indhentning af betalingsoplysninger kan ikke entydigt fastslås. |
| Samme fejlkode kan forekomme under flere HTTP-statuskoder | Fejlkoden bør fortolkes i sammenhæng med HTTP-statuskoden. |
| `Displayed` angives som en string i JSON-eksemplet | Feltets konkrete datatype er ikke entydigt dokumenteret. |
| Forklaringen til `Description` stemmer ikke direkte overens med JSON-eksemplet | Feltets konkrete informationsindhold kan variere. |
| Betinget adgang til fejlkorrelations-ID'er | Sammenhængen med `X-Request-ID` er ikke dokumenteret. |
| Kundekonfidentialitet | FAQ'en dokumenterer ikke, at alle afvisningsårsager er utilgængelige via API'et. Det juridiske grundlag er ikke undersøgt. |
| Sandbox-materiale | Ingen identificerede negative tests eller gemte fejlresponser for det undersøgte betalingsprodukt. |

## 4. Dokumentationsmæssige begrænsninger

Den tekniske kortlægning tager udgangspunkt i Bankdatas API-specifikationer, tekniske webdokumentation og sandbox-materiale, suppleret af interviewbaseret empiri.

### 4.1 API-specifikationer og teknisk webdokumentation

API-specifikationerne dokumenterer de tekniske egenskaber ved Bankdatas API'er, men giver ikke nødvendigvis et fuldstændigt billede af deres anvendelse i praksis.

Der er under kortlægningen identificeret enkelte forskelle mellem API-specifikationerne og den tekniske webdokumentation. Hvor disse har betydning for de identificerede fund, fremgår de af de dokumentationsmæssige forbehold under de enkelte kriterier.

Der skelnes desuden mellem egenskaber, der er defineret i den generelle API-specifikation, og egenskaber, der er dokumenteret for det undersøgte betalingsprodukt.

### 4.2 Sandbox-materiale og integrationstests

Sandbox-materialet anvendes til at understøtte forståelsen af API-operationerne, deres rækkefølge og de tilhørende request- og responsmodeller.

Bankdatas sandboxmiljø anvender ifølge BD03 og BD04 statiske responsdata, og de undersøgte Postman-operationer indeholder ikke gemte responseksempler. De forventede HTTP-statuskoder i Postman-collectionens testscripts dokumenterer derfor ikke faktiske testresultater.

Der er ikke gennemført selvstændige integrationstests. Kortlægningen dokumenterer dermed API'ernes beskrevne egenskaber, men verificerer ikke deres faktiske adfærd i produktionsmiljøet.

### 4.3 Interviewbaseret empiri og analytisk fortolkning

Interviewbaseret empiri anvendes til at supplere den tekniske dokumentation med praktiske integrationserfaringer.

Da casevirksomheden integrerer med bankernes Open Banking-API'er gennem en ekstern integrationsudbyder, kan interviewempirien ikke alene anvendes til at fastslå Bankdatas konkrete API-adfærd.

Hvor et fund ikke fremgår direkte af den tekniske dokumentation, sammenholdes relevante kilder for at vurdere bankintegrationens egenskaber i det undersøgte betalingsscenarie. Disse fund fremgår som analytiske fortolkninger under de enkelte kriterier.

### 4.4 Kortlægningens aktualitet

Kortlægningen tager udgangspunkt i de API-versioner og den tekniske dokumentation, der fremgår af kildeoversigten og litteraturlisten.

Da Bankdatas API'er og tilhørende dokumentation løbende kan ændres, er kortlægningen afgrænset til det dokumentationsgrundlag, der var tilgængeligt på tidspunktet for undersøgelsen.

## Litteraturliste

Bankdata. (u.å.-a). *Account*. Hentet 8. december 2026, fra https://www.bankdata.dk/developers/api/account

Bankdata. (u.å.-b). *Account API (Version 1.3.1)* [OpenAPI-specifikation]. Hentet 14. december 2026, fra https://www.bankdata.dk/developers/api/account

Bankdata. (u.å.-c). *App Switching*. Hentet 8. december 2026, fra https://www.bankdata.dk/developers/api/app-switching

Bankdata. (u.å.-d). *Bankdata Payment sandbox* [Postman-collection og environment]. Hentet 25. november 2026, fra https://www.bankdata.dk/developers/api/payment

Bankdata. (u.å.-e). *Consent API (Version 1.2.1)* [OpenAPI-specifikation]. Hentet 8. december 2026, fra https://www.bankdata.dk/developers/api/account

Bankdata. (u.å.-f). *Error codes*. Hentet 8. december 2026, fra https://www.bankdata.dk/developers/api/error-codes

Bankdata. (u.å.-g). *FAQ*. Hentet 8. december 2026, fra https://www.bankdata.dk/developers/api/faq

Bankdata. (u.å.-h). *Payment*. Hentet 25. november 2026, fra https://www.bankdata.dk/developers/api/payment

Bankdata. (u.å.-i). *Payment API (Version 1.8.0)* [OpenAPI-specifikation]. Hentet 8. december 2026, fra https://www.bankdata.dk/developers/api/payment

Bankdata. (u.å.-j). *Security*. Hentet 25. november 2026, fra https://www.bankdata.dk/developers/api/security
