# Bilag 4.2.3: Teknisk kortlægning af BEC's Open Banking-API

## 1. Formål og afgrænsning

Bilaget viser, hvordan en privatkunde kan betale en forhandler med en indenlandsk straksbetaling i danske kroner via BEC's Open Banking-API. Betalingen går fra konto til konto (A2A). Resultaterne indgår i sammenligningsmatrixen i hovedopgavens afsnit 4.2.

Udgangspunktet er, at tredjepartsudbyderen (TPP'en) hverken kender kundens kontonummer eller har kundens samtykke til at hente kontooplysninger. Kunden indtaster ikke selv sit kontonummer. Det er derfor afgørende at undersøge, hvornår kunden kan vælge den konto, pengene skal trækkes fra.

Kortlægningen følger betalingen fra TPP'ens første anmodning til banken, til TPP'en kan hente betalingsstatus og oplysninger om eventuelle fejl. Den omfatter betalingsinitiering (PIS) og stærk kundeautentifikation (SCA). Kontooplysningstjenesten (AIS) og samtykketjenesten (CIS) inddrages for at undersøge, om TPP'en skal hente kundens konti, før betalingen kan sættes i gang.

BEC leverer den tekniske løsning på vegne af de tilknyttede banker (BEC, u.å.-e). Undersøgelsen omfatter den fælles løsning. Individuelle tilpasninger hos bankerne, undtagelser fra SCA og bankens interne behandling, clearing og afvikling ligger uden for afgrænsningen.

## 2. Kildeoversigt

Kilderne er opdelt i BEC's egen dokumentation og supplerende teknisk dokumentation. Hver kilde har et internt kilde-ID, som supplerer APA-henvisningerne og gør det lettere at finde de bagvedliggende oplysninger.

### 2.1 API-specifikationer

| Kilde-ID | Kilde | Kildetype | Version | Relevans | APA-henvisning |
| --- | --- | --- | --- | --- | --- |
| BEC02 | [PSD2 PIS – Payment Initiation Service](sources/api-specifications/PSD2_PIS_-_Payment_Initiation_Service-5.0.2.json) | OpenAPI-specifikation (JSON) | v5.0.2 | API-design, endpoints, datakrav, autorisation, betalingsstatus og fejlhåndtering. | BEC, u.å.-d |
| BEC14 | [PSD2 AIS – Account Information Service](sources/api-specifications/PSD2_AIS_-_Account_Information_Service-1.8.5.json) | OpenAPI-specifikation (JSON) | v1.8.5 | Indhentning af kontooplysninger og krav om AIS-samtykke. | BEC, u.å.-b |
| BEC15 | [PSD2 CIS – Consent Information Service](sources/api-specifications/PSD2_CIS_-_Consent_Information_Service-1.6.3.json) | OpenAPI-specifikation (JSON) | v1.6.3 | Oprettelse, autorisation og håndtering af AIS-samtykker. | BEC, u.å.-c |

### 2.2 Teknisk dokumentation

| Kilde-ID | Kilde | Kildetype | Version | Relevans | APA-henvisning |
| --- | --- | --- | --- | --- | --- |
| BEC03 | [Security Models and Flows](https://apiportal.prod.bec.dk/openbanking/sandbox/security-models-and-flows) | Webdokumentation | - | BEC's rolle som teknisk leverandør for de tilknyttede banker. | BEC, u.å.-e |
| BEC04 | [Payment Flow](https://apiportal.prod.bec.dk/openbanking/sandbox/payment-flow) | Webdokumentation | - | Betalingsforløb, MitID og kundens tilbagevenden til TPP'en. | BEC, u.å.-a |
| BEC07 | [PSD2 API Authentication Flows: Based on Web-based and App-switch Approach with MitID](https://apiportal.prod.bec.dk/openbanking/sandbox/themes/bec_psd2_theme/filelinks/Documentation%20of%20SCA%20authentication%20flows%20for%20PSD2%20API%20v.2022.11.pdf) | Teknisk dokumentation (PDF) | v.2022.11 | Kontovalg, SCA-forløb, autentifikationsmekanismer og app-switching. | BEC, 2022 |

### 2.3 Supplerende teknisk dokumentation

| Kilde-ID | Kilde | Kildetype | Version | Relevans | APA-henvisning |
| --- | --- | --- | --- | --- | --- |
| SK01 | [Open Banking Specifics in Denmark](https://enablebanking.com/docs/markets/dk/#specifics-per-aspsp) | Teknisk webdokumentation | - | Eksempel på omdirigering hos Nykredit Bank. | Enable Banking, u.å. |

## 3. Teknisk kortlægning

De ti kriterier følger samme rækkefølge som i bilagene om Bankdata og Danske Bank. Hver sammenfatning gengiver resultatet for det valgte betalingsscenarie. Tabellerne og de udvalgte kildeuddrag viser, hvordan resultatet er nået. Uddrag af JSON viser i flere tilfælde kun de relevante felter i en større definition.

### 3.1 API-design

#### 3.1.1 API-standard

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| BEC02 | PSD2 PIS – Payment Initiation Service v5.0.2 | BEC, u.å.-d |
| BEC03 | Security models and flows | BEC, u.å.-e |

**Identificerede fund**

| Undersøgt egenskab | Dokumenteret resultat | Kilde-ID | Placering i dokumentationen |
|---|---|---|---|
| API-standard | Berlin Group XS2A version 1.3 | BEC02 | `info.description` |
| API og version | PSD2 PIS – Payment Initiation Service 5.0.2 | BEC02 | `info.title`, `info.version` |
| Specifikationsformat | OpenAPI 3.0.1 | BEC02 | `openapi` |
| Adgang | TPP'en opretter adgang til hver bank og bruger den pågældende banks API-adresse. | BEC02, BEC03 | `info.description`, *Access to API Endpoints* og indledningen til *Security models and flows* |

**Dokumentationsuddrag**

**API-standard og adgang til bankerne** (BEC02, `info.description` og *Access to API Endpoints*)

> The API is implemented against Berlin Group XS2A version 1.3.

> Prior to calling the API the TPP must complete the (one-time) process for Onboarding on a per-bank basis. Separate API URL/host endpoints are required for each bank under the BEC Umbrella.

BEC leverer løsningen på vegne af bankerne (BEC03). De separate adresser viser, at adgangen er adskilt. De siger i sig selv ikke noget om forskelle i betalingsforløbene.

**Sammenfatning**

BEC bygger sit betalings-API på Berlin Group XS2A version 1.3. Den undersøgte udgave af API'et er 5.0.2 og er beskrevet i OpenAPI 3.0.1. TPP'en skal etablere adgang til hver tilknyttet bank (BEC, u.å.-d, u.å.-e).

**Dokumentationsmæssige forbehold**

Kortlægningen bygger på PIS 5.0.2. BEC angiver selv standarden. Undersøgelsen omfatter ikke en kontrol af alle standardens krav.

#### 3.1.2 Endpoints og HTTP-metoder

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| BEC02 | PSD2 PIS – Payment Initiation Service v5.0.2 | BEC, u.å.-d |

**Udvælgelsesprincip**

De seks operationer nedenfor dækker oprettelse af en betaling, kundens godkendelse og TPP'ens mulighed for at følge betalingen. En autorisationsressource er den del af betalingen, hvor banken registrerer oplysninger om godkendelsesforløbet. Listen viser de tilgængelige operationer. TPP'en behøver ikke kalde dem alle for hver betaling.

Periodiske betalinger, samlebetalinger, indbetalingskort, betalingsannullering og samlet autorisation af flere transaktioner (signing baskets) er udeladt.

**Identificerede fund**

| Operation | HTTP-metode | Endpoint | operationId |
|---|---|---|---|
| Betalingsinitiering | POST | `/payments/instant-domestic-credit-transfers` | `postInitiatePaymentUsingPOST` |
| Eksplicit autorisationsinitiering | POST | `/payments/instant-domestic-credit-transfers/{paymentId}/authorisations` | `postAddAuthorisationsForPeriodicPaymentUsingPOST` |
| Betalingsoplysninger | GET | `/payments/instant-domestic-credit-transfers/{paymentId}` | `getPeriodicPaymentInitiationInfoUsingGET` |
| Betalingsstatus | GET | `/payments/instant-domestic-credit-transfers/{paymentId}/status` | `getPaymentInitiationStatusUsingGET` |
| Autorisationsressourcer (ID'er) | GET | `/payments/instant-domestic-credit-transfers/{paymentId}/authorisations` | `getPaymentInitiationAuthorisations` |
| SCA-status | GET | `/payments/instant-domestic-credit-transfers/{paymentId}/authorisations/{authorisationId}` | `getPaymentInitiationAuthorisationUsingGET` |

Tabellen viser stierne for det valgte betalingsprodukt. De føjes til bankens basisadresse, der slutter med `/eidas/5.0/v1`. Hver operation kan findes under `paths` i BEC02 via sit `operationId`.

**Dokumentationsuddrag**

**Uddrag 1 – Endpointstruktur og betalingsprodukt**

BEC02, `paths`, `components.parameters.paymentService` og `components.parameters.paymentProduct`.

BEC angiver stien som `POST /{paymentService}/{paymentProduct}`. For en enkeltstående indenlandsk straksbetaling anvendes `payments` og `instant-domestic-credit-transfers`. Kombinationen fremgår af adresserne i `_links` i de to originale svar, der sammenlignes i uddrag 3.

**Uddrag 2 – Implicit og eksplicit oprettelse af autorisationsressourcen**

BEC02, `components.parameters.tppExplicitAuthorisationPreferred`.

```json
"tppExplicitAuthorisationPreferred": {
  "name": "TPP-Explicit-Authorisation-Preferred",
  "in": "header",
  "description": "If set to 'true', then POST /authorisation must be called additionally to start the authorisation process",
  "required": false,
  "schema": {
    "type": "boolean",
    "default": false
  }
}
```

**Uddrag 3 – Responseksempler ved betalingsinitiering**

BEC02, `paths → /{paymentService}/{paymentProduct} → post → responses → 201 → content → application/json → examples`.

| Egenskab | `authObjectHasBeenCreated` | `authObjectHasntBeenCreated` |
|---|---|---|
| Oprettelse af autorisationsressource | Implicit | Eksplicit tilvalgt |
| HTTP-status | 201 Created | 201 Created |
| `paymentId` | Returneres | Returneres |
| `transactionStatus` | `RCVD` | `RCVD` |
| `_links.self` | Returneres | Returneres |
| `_links.status` | Returneres | Returneres |
| `_links.scaRedirect` | Returneres | Ikke medtaget |
| `_links.scaStatus` | Returneres | Ikke medtaget |

**Uddrag 4 – Eksplicit autorisationsinitiering**

BEC02, `paths → /{paymentService}/{paymentProduct}/{paymentId}/authorisations → post → summary`.

> This endpoint creates an authorisation sub-resource and start the authorisation process. It is for payments which were created with TPP-Explicit-Authorisation-Preferred header.

Operationens HTTP 201-respons refererer til `components.schemas.AuthorisationResponse`, som blandt andet definerer `authorisationId` og `_links`.

**Sammenfatning**

Når TPP'en opretter en betaling, opretter banken som udgangspunkt også autorisationsressourcen. Det kaldes implicit oprettelse. Vælger TPP'en eksplicit oprettelse, skal den efterfølgende sende et særskilt POST-kald med betalingens `paymentId` (BEC, u.å.-d).

Det ekstra kald ændrer, hvordan TPP'en starter godkendelsesforløbet. Ud fra antallet af API-kald kan man ikke afgøre, hvor mange gange kunden skal godkende noget.

**Dokumentationsmæssige forbehold**

| Dokumentationsmæssigt forhold | Betydning for kortlægningen |
|---|---|
| Headerbeskrivelsen til `TPP-Explicit-Authorisation-Preferred` henviser til `/authorisation` i ental, mens endpointet under `paths` anvender `/authorisations` i flertal. | Kortlægningen tager udgangspunkt i den deklarerede endpointstruktur under `paths`. |
| `getPeriodicPaymentInitiationInfoUsingGET` og `postAddAuthorisationsForPeriodicPaymentUsingPOST` indeholder `PeriodicPayment` i deres navngivning. | Operationerne er defineret under generiske endpoints med `paymentService` som path-parameter. Deres anvendelsesområde vurderes derfor ud fra endpointstrukturen, parameterdefinitionerne og de tilhørende beskrivelser og eksempler. |
| Responseksemplerne illustrerer de to autorisationsvarianter. | Eksemplerne dokumenterer ikke i sig selv, at samtlige viste felter er obligatoriske i responsmodellerne. |

### 3.2 Datakrav

#### 3.2.1 Obligatoriske request-parametre

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| BEC02 | PSD2 PIS – Payment Initiation Service v5.0.2 | BEC, u.å.-d |
| BEC07 | PSD2 API Authentication Flows v.2022.11 | BEC, 2022 |

**Udvælgelsesprincip**

Kriteriet omfatter de betalingsoplysninger, TPP'en sender i selve anmodningen (request-body). Oplysninger i adressen og i HTTP-headere behandles særskilt.

Et schema beskriver, hvordan oplysningerne er bygget op. Et felt kaldes her *strukturelt obligatorisk*, når BEC har angivet det i schemaets `required`-liste. Et krav kan også fremgå af en feltbeskrivelse. Eksempler viser, hvad en anmodning kan indeholde.

**Identificerede fund**

| Parameter | Betydning | Datakrav |
|---|---|---|
| `creditorName` | Betalingsmodtagerens navn | Strukturelt obligatorisk. Maksimalt 70 tegn ved straksbetalinger ifølge feltbeskrivelsen. |
| `creditorAccount` | Kreditorkonto | Ikke strukturelt obligatorisk. Indgår i BEC's eksempel. |
| `creditorAccount.iban` eller `creditorAccount.bban` | Kontoidentifikation | Enten IBAN eller BBAN skal angives ifølge feltbeskrivelsen, hvis kontoobjektet medsendes. |
| `creditorAgent` | Identifikation af kreditors pengeinstitut | Betinget obligatorisk ved anvendelse af BBAN ifølge feltbeskrivelsen. |
| `instructedAmount` | Betalingsbeløb | Ikke strukturelt obligatorisk. Indgår i BEC's eksempel. |
| `instructedAmount.amount` | Beløb | Strukturelt obligatorisk, hvis `instructedAmount` angives. |
| `instructedAmount.currency` | Valuta | Strukturelt obligatorisk, hvis `instructedAmount` angives. |
| `debtorAccount` | Debitorkonto | Ikke strukturelt obligatorisk. |
| `requestedExecutionDate` | Ønsket betalingsdato | Ikke understøttet ved straksbetalinger. |

De angivne parametre fremgår af `components.schemas.PaymentInitiation`, `components.schemas.Amount` og `components.schemas.Account` i BEC02.

**Dokumentationsuddrag**

**Uddrag 1 – Obligatoriske betalingsoplysninger**

BEC02, `components.schemas.PaymentInitiation.required`.

```json
"required": [
  "creditorName"
]
```

BEC forklarer i `PaymentInitiation.description`, at modellen bruges til flere betalingsprodukter med forskellige valideringskrav.

**Uddrag 2 – Krav til betalingsbeløb**

BEC02, `components.schemas.PaymentInitiation.properties.instructedAmount` og `components.schemas.Amount`.

`instructedAmount` henviser til `Amount`, hvor følgende felter er obligatoriske.

```json
"required": [
  "amount",
  "currency"
]
```

**Uddrag 3 – Krav til kontoidentifikation**

BEC02, `components.schemas.Account.description`.

> Account representation. Either iban or bban MUST be filled out

> Note: domestic payment types and cross-border support both bban and iban fields, but sepa supports iban only.

Både `debtorAccount` og `creditorAccount` bruger modellen `Account`. Kravet om IBAN eller BBAN står kun i beskrivelsen. Modellen indeholder hverken en `required`-liste eller en `oneOf`-regel.

**Uddrag 4 – Produktspecifikke krav til betalingsmodtagerens navn**

BEC02, `components.schemas.PaymentInitiation.properties.creditorName`.

Den generelle grænse er `maxLength: 140`. Feltbeskrivelsen præciserer grænsen for straksbetalinger.

> Maximum 70 characters for sepa-credit-transfers and instant-domestic-credit-transfers.

**Uddrag 5 – Betinget krav til kreditors pengeinstitut**

BEC02, `components.schemas.PaymentInitiation.properties.creditorAgent.description`.

> This field is optional. If the creditorAccount uses an IBAN, the BICFI can be omitted and will be derived from the IBAN.

> If the creditorAccount uses a BBAN, a valid BICFI must be provided.

Ved IBAN kan banken udlede modtagerbankens identifikationskode (BICFI) af kontonummeret. Ved BBAN kræver feltbeskrivelsen, at TPP'en selv sender koden i `creditorAgent`.

**Uddrag 6 – BEC's eksempel på en straksbetaling**

BEC02, `paths → /{paymentService}/{paymentProduct} → post → requestBody → content → application/json → examples → singlePayment`.

```json
"singlePayment": {
  "summary": "Single Instant Domestic Payment",
  "value": {
    "instructedAmount": {
      "amount": 100,
      "currency": "DKK"
    },
    "creditorName": "Joe Doe",
    "creditorAccount": {
      "bban": "59994444526"
    }
  }
}
```

**Uddrag 7 – Ønsket betalingsdato**

BEC02, `components.schemas.PaymentInitiation.properties.requestedExecutionDate.description`.

`requestedExecutionDate` er obligatorisk ved almindelige indenlandske overførsler, men må ikke anvendes ved indenlandske straksbetalinger.

**Uoverensstemmelse i API-specifikationen**

I BEC's eksempel identificeres forhandlerens konto med BBAN, men anmodningen indeholder ingen `creditorAgent`. Det afviger fra feltbeskrivelsen i uddrag 5. Kravet er derfor registreret som betinget. Det er ikke afprøvet, om banken accepterer eksemplet som vist.

**Sammenfatning**

Modtagerens navn (`creditorName`) er det eneste felt på øverste niveau i `PaymentInitiation.required`. BEC's eksempel indeholder også beløb, valuta og modtagerkonto. Det er ikke afklaret, om banken vil acceptere en betaling uden beløb eller modtagerkonto.

Hvis TPP'en angiver beløbet, skal den også angive valutaen. Ved BBAN er kravet om modtagerbankens kode uklart i praksis. Kunden kan vælge konto senere, og TPP'en må ikke angive en ønsket betalingsdato for en straksbetaling (BEC, u.å.-d, 2022).

#### 3.2.2 Debitoroplysninger

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| BEC02 | PSD2 PIS – Payment Initiation Service v5.0.2 | BEC, u.å.-d |
| BEC07 | PSD2 API Authentication Flows v.2022.11 | BEC, 2022 |

**Identificerede fund**

| Undersøgt egenskab | Dokumenteret resultat | Kilde-ID | Placering i dokumentationen |
|---|---|---|---|
| Krav om debitorkonto | `debtorAccount` er ikke markeret som obligatorisk i schemaet ved betalingsinitiering. | BEC02 | `PaymentInitiation.required` |
| Forudgående kontoidentifikation | Betalingsinitiering kan foretages uden forudgående angivelse af debitorkontoen. | BEC02, BEC07 | Eksemplet på en betalingsanmodning `singlePayment` samt side 4 og 8, trin 4 |
| Kontoidentifikatorer | IBAN eller BBAN. | BEC02 | `Account.description` |
| BBAN-format | Op til 14 cifre. | BEC02 | `Account.properties.bban` |
| IBAN-format | Op til 34 alfanumeriske tegn. | BEC02 | `Account.properties.iban` |

De angivne schemaer findes under `components.schemas` i BEC02.

**Dokumentationsuddrag**

**Kundens konto i betalingsanmodningen**

I BEC02 henviser `PaymentInitiation.properties.debtorAccount` til `Account`. Feltet mangler både i listen over obligatoriske felter og i BEC's eksempel på en straksbetaling (afsnit 3.2.1, uddrag 1 og 6).

**Kontoidentifikatorer og formatkrav**

BEC02, `components.schemas.Account.properties`.

```json
"bban": {
  "maxLength": 14,
  "type": "string",
  "description": "BBAN (Basic Bank Account Number) up to 14 digits forming the account number used to identify an account internationally\n Pattern: [0-9]{1,14}",
  "example": "1234567890123"
},
"iban": {
  "maxLength": 34,
  "type": "string",
  "description": "IBAN (International Bank Account Number) up to 34 alphanumeric characters consisting of a two letter country code, a two digit checksum, and a BBAN\n Pattern: [A-Z]{2}[0-9]{2}[A-Z0-9]{1-30}",
  "example": "DK9520000123456789"
}
```

Feltlængderne er angivet i `maxLength`. Reglerne for tegn og cifre står i beskrivelserne og er ikke defineret som særskilte `pattern`-regler. Der fremgår ingen fast længde eller krav om foranstillede nuller for danske BBAN-numre.

BEC07 beskriver, hvad der sker, når TPP'en udelader kundens konto. Det relevante uddrag er gengivet i afsnit 3.3.1.

**Sammenfatning**

TPP'en kan sætte betalingen i gang, før kunden har valgt sin konto. Det fremgår både af BEC's eksempel og af beskrivelsen af det efterfølgende kontovalg. Hvis TPP'en allerede kender kontoen, kan den angives med IBAN eller BBAN (BEC, u.å.-d, 2022).

### 3.3 Betalingsflow

#### 3.3.1 Kontovalg

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| BEC02 | PSD2 PIS – Payment Initiation Service v5.0.2 | BEC, u.å.-d |
| BEC07 | PSD2 API Authentication Flows v.2022.11 | BEC, 2022 |

**Identificerede fund**

| Undersøgt egenskab | Dokumenteret resultat | Kilde-ID | Placering i dokumentationen |
|---|---|---|---|
| Forudgående kontoidentifikation | Debitorkontoen kan udelades ved betalingsinitiering. | BEC02, BEC07 | Afsnit 3.2.2 |
| Placering af kontovalg | I bankens betalingsmiljø. | BEC07 | Figur 1 og 3 |
| Tidspunkt for kontovalg | Efter identifikation med MitID og inden den endelige betalingsgodkendelse. | BEC07 | Side 3–5 og 8–10, trin 3–6 |
| Betingelse for kontovalg | Kontovalget præsenteres, hvis debitorkontoen ikke er angivet ved betalingsinitiering. | BEC07 | Side 4 og 8, trin 4 |
| Understøttede betalingsforløb | Kontovalget indgår i både webbaserede og app-switch-baserede PIS-autorisationsforløb. | BEC07 | Afsnit 2 og 3 |

**Dokumentationsuddrag**

**Kontovalg hos banken** (BEC07, s. 4 og 8, trin 4)

> If the payment initiation request does not contain a debtor account, the account selection screen is presented for the PSU.

Figur 1 og 3 (BEC07, s. 5 og 10) placerer kontovalget mellem identifikation med MitID i trin 3 og godkendelsen i trin 6. Hele rækkefølgen fremgår af afsnit 3.4.1.

**Analytisk vurdering**

I BEC's generelle beskrivelse afhænger kontovalget af, om TPP'en har angivet en konto. I denne undersøgelse er kontoen ukendt, og kunden skal derfor vælge den hos banken.

**Sammenfatning**

Kunden vælger sin konto hos banken efter at have identificeret sig med MitID og inden den endelige godkendelse af betalingen. Rækkefølgen er den samme i browseren og i mobilbanken (BEC, u.å.-d, 2022).

#### 3.3.2 AIS-afhængighed

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| BEC02 | PSD2 PIS – Payment Initiation Service v5.0.2 | BEC, u.å.-d |
| BEC04 | Payment Flow | BEC, u.å.-a |
| BEC07 | PSD2 API Authentication Flows v.2022.11 | BEC, 2022 |
| BEC14 | PSD2 AIS – Account Information Service v1.8.5 | BEC, u.å.-b |
| BEC15 | PSD2 CIS – Consent Information Service v1.6.3 | BEC, u.å.-c |

**Udvælgelsesprincip**

Der undersøges to spørgsmål. Kræver betalings-API'et en henvisning til et AIS-samtykke? Og er TPP'en i praksis nødt til at hente kontolisten for at kunne starte betalingen? Det første vedrører en teknisk afhængighed og det andet en procesmæssig afhængighed.

**Identificerede fund**

| Undersøgt egenskab | Identificeret fund | Kilde-ID | Placering i dokumentationen |
|---|---|---|---|
| Direkte teknisk AIS-afhængighed | Ingen identificerede krav om et forudgående AIS-samtykke ved betalingsinitiering. | BEC02 | `POST /{paymentService}/{paymentProduct}` |
| Forudgående kontoidentifikation | Debitorkontoen kan udelades ved betalingsinitiering. | BEC02, BEC07 | Afsnit 3.2.2 |
| Kontovalg | Kontovalget kan foretages hos banken under PIS-autorisationsforløbet. | BEC07 | Afsnit 3.3.1 |
| Procesmæssig AIS-afhængighed | Ingen identificeret obligatorisk afhængighed i det undersøgte betalingsscenarie. Analytisk udledt. | BEC02, BEC04, BEC07 | Afsnit 3.2.2, 3.3.1 og Payment Creation Flow Overview |
| Hentning af kontoliste | Indhentning af kontolisten gennem AIS kræver angivelse af `Consent-ID`. | BEC14 | `GET /accounts` |
| Samtykkeoprettelse | AIS-samtykket oprettes som en selvstændig ressource gennem CIS. | BEC15 | `POST /consents` |
| Samtykkets omfang | CIS beskriver globalt samtykke til alle PSD2-konti ved adgang til kontooplysninger. | BEC15 | `info.description` og `POST /consents` |

**Dokumentationsuddrag**

**Uddrag 1 – Direkte teknisk AIS-afhængighed**

BEC02, `paths → /{paymentService}/{paymentProduct} → post → parameters`.

Når TPP'en opretter en betaling, henviser specifikationen til følgende parametre under `components.parameters`:

| Parametertype | Parameterreferencer |
|---|---|
| Betalingstjeneste og betalingsprodukt | `paymentService`, `paymentProduct` |
| Identifikation af forespørgsel | `xRequestId` |
| Omdirigering | `tppRedirectUri`, `tppNokRedirectUri` |
| Signering og integritet | `signature`, `digest`, `tppSignatureCertificate` |
| Autentifikation og autorisation | `tppForceAuth`, `tppExplicitAuthorisationPreferred` |

`Consent-ID` indgår ikke blandt operationens parametre. Der er heller ikke identificeret et krav om reference til et AIS-samtykke i request-modellen `PaymentInitiation`.

**Uddrag 2 – Krav om AIS-samtykke ved hentning af kontolisten**

BEC14, `paths → /accounts → get → parameters`.

`GET /accounts` henviser til `components.parameters.consentId`.

```json
"consentId": {
  "name": "Consent-ID",
  "in": "header",
  "description": "consent identifier for the request",
  "required": true,
  "schema": {
    "type": "string",
    "format": "uuid"
  }
}
```

**Uddrag 3 – Samtykkeoprettelse og anvendelsesområde**

BEC15, `info.description`.

> At present, consent API only applies to Account Information APIs (AIS) and only supports global consent to all PSD2 accounts.

BEC beskriver desuden samtykkeoprettelsen under `paths → /consents → post → description`:

> Called by TPP to request a consent from PSU to access account information services at the ASPSP on behalf of the PSU.

TPP'en kan via CIS bede om kundens samtykke til at hente kontooplysninger. Her undersøges kun samtykke til AIS. Specifikationen indeholder også særskilte stier under `/consents/confirmation-of-funds`, som ligger uden for betalingsscenariet.

| Operation | HTTP-metode | Endpoint |
|---|---|---|
| Oprettelse af AIS-samtykke | POST | `/consents` |
| Indhentning af samtykkeoplysninger | GET | `/consents/{consentId}` |
| Indhentning af samtykkestatus | GET | `/consents/{consentId}/status` |
| Indhentning af autorisationsoplysninger | GET | `/consents/{consentId}/authorisations/{authorisationId}` |

BEC04 viser i *Payment Creation Flow Overview*, at kunden sendes til banken efter betalingsinitieringen. Figuren viser ingen særskilt indhentning af konti. Fraværet af et trin i oversigtsfiguren kan dog ikke alene afgøre, om det er nødvendigt.

**Analytisk vurdering**

Betalings-API'et kræver ingen henvisning til et AIS-samtykke. Det er i sig selv utilstrækkeligt til at afgøre, om TPP'en har brug for at hente kontooplysninger. Det afgørende er, at kunden kan vælge kontoen hos banken, efter at TPP'en har sat betalingen i gang. Kunden skal stadig godkende selve betalingen.

**Sammenfatning**

I det undersøgte forløb kan TPP'en starte betalingen uden først at hente kundens konti. Hvis TPP'en derimod ønsker at hente kontolisten gennem AIS, skal den angive et `Consent-ID`. Samtykket oprettes gennem CIS (BEC, u.å.-a, u.å.-b, u.å.-c, u.å.-d, 2022).

**Dokumentationsmæssige forbehold**

Henvisninger til `consentIds` i BEC02 vedrører `SigningBasket`, hvor flere transaktioner kan godkendes samlet. De er derfor ikke medtaget i vurderingen af en enkelt betaling. Det er ikke undersøgt, om casevirksomhedens integrationsudbyder vælger at bruge AIS, selvom det beskrevne forløb kan gennemføres uden.

### 3.4 Autentifikation

#### 3.4.1 SCA-forløb

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| BEC02 | PSD2 PIS – Payment Initiation Service v5.0.2 | BEC, u.å.-d |
| BEC04 | Payment Flow | BEC, u.å.-a |
| BEC07 | PSD2 API Authentication Flows v.2022.11 | BEC, 2022 |

**Udvælgelsesprincip**

Kortlægningen omfatter antallet af separate SCA-forløb, som kunden forventes at gennemføre i forbindelse med betalingsinitiering og betalingsautorisation under undersøgelsens forudsætninger.

Der skelnes mellem antallet af SCA-forløb, antallet af brugerinteraktioner og oprettelsen af autorisationsressourcer. SCA-undtagelser og autorisation i forbindelse med betalingsannullering indgår ikke i undersøgelsen.

**Identificerede fund**

| Undersøgt egenskab | Identificeret fund | Kilde-ID | Placering i dokumentationen |
|---|---|---|---|
| Antal SCA-forløb | Single SCA understøttes ved betalingsinitiering. | BEC07 | Afsnit 2 og 3, figur 1 og 3 |
| Forudgående AIS-autorisation | Ingen identificeret obligatorisk forudgående AIS-autorisation i det undersøgte betalingsscenarie. | BEC02, BEC04, BEC07 | Afsnit 3.3.2 |
| Kontovalg | Indgår som et betinget trin i PIS-autorisationsforløbet. | BEC07 | Side 4 og 8, trin 4 |
| Supplerende sikkerhedskontrol | Betinget SMS-bekræftelse i forbindelse med forebyggelse af svindel. | BEC07 | Side 4 og 9, trin 5 |
| Betalingsgodkendelse | kunden gennemgår og godkender betalingsanmodningen efter identifikation og eventuelt kontovalg. | BEC07 | Side 4 og 9, trin 6 |
| Antal brugerinteraktioner | Fire til seks brugerinteraktioner i det generelle app-switch-baserede Single SCA-forløb. | BEC07 | Side 8, afsnit 3 |
| Antal brugerinteraktioner i undersøgelsens scenarie | Fem til seks brugerinteraktioner i det app-switch-baserede forløb. Analytisk udledt. | BEC02, BEC07 | Afsnit 3.3.1 og figur 3 |

**Dokumentationsuddrag**

**Uddrag 1 – Webbaseret Single SCA**

BEC07, afsnit 2, side 3 – Web based payment authentication flow based on redirect methodology with Single SCA (PIS).

> The solution is implemented to support Single SCA with the fewest possible screens.

**Uddrag 2 – App-switch-baseret Single SCA**

BEC07, afsnit 3, side 8 – App-switch based payment SCA authentication flow based on redirect methodology (PIS).

> It consists of minimum 4 (see 1,2,3,6 on Figure 3) and maximum 6 (see 1,2,3,4,5,6 on Figure 3) interactions with the PSU if single SCA is part of the process.

**Uddrag 3 – Autentifikation og betalingsgodkendelse**

BEC07, s. 3–5 og 8–10, figur 1 og 3 med tilhørende trinbeskrivelser.

| Trin | Brugerinteraktion | Betingelse |
|---|---|---|
| 1 | Kunden angiver sit bruger-ID eller anvender et gemt bruger-ID. | På web kan kunden også se indledende betalingsoplysninger, afhængigt af skærmstørrelsen. |
| 2 | Henvisning til MitID-appen. | Indgår i begge beskrevne forløb. |
| 3 | Identifikation af kunden gennem MitID-appen. | Indgår i begge beskrevne forløb. |
| 4 | Valg af debitorkonto. | Hvis debitorkontoen ikke er angivet ved betalingsinitiering. |
| 5 | SMS-bekræftelse. | I visse tilfælde som led i forebyggelse af svindel. |
| 6 | Gennemgang og godkendelse af betalingsanmodningen. | Indgår i begge beskrevne forløb. |

**Uddrag 4 – Betinget SMS-bekræftelse**

BEC07, s. 4 og 9, trin 5 – SMS confirmation (conditional step).

> To comply with other self-service channels the SMS confirmation is part of the approval flow in some cases in relation to fraud mitigation.

BEC beskriver SMS som en betinget del af godkendelsen. Der er ikke belæg for at tælle SMS-bekræftelsen som et selvstændigt SCA-forløb.

**Analytisk vurdering**

I modellen opretter banken autorisationsressourcen sammen med betalingen, som beskrevet i afsnit 3.1.2. BEC04 viser herefter omdirigering til banken og tilbage til TPP'en. Disse overgange ligger uden for de nummererede brugerinteraktioner i BEC07.

BEC angiver fire til seks interaktioner i appforløbet. Da kontoen er ukendt i undersøgelsen, skal trin 4 medregnes. Uden SMS indgår trin 1, 2, 3, 4 og 6. Med SMS indgår også trin 5.

**Sammenfatning**

BEC viser ét samlet SCA-forløb for betalingen både på web og i mobilbanken. Kunden identificerer sig, vælger konto og godkender betalingen. Banken kan også bede om en SMS-bekræftelse. Der er ikke identificeret et særskilt krav om forudgående AIS-autorisation. I det valgte appforløb giver det fem eller seks brugerinteraktioner efter BEC's inddeling (BEC, u.å.-a, u.å.-d, 2022).

**Dokumentationsmæssige forbehold**

Optællingen følger figur 3 og kan ikke uden videre overføres til webforløbet. Den siger heller ikke, hvor mange klik eller skærmbilleder kunden oplever. Eksempelvis kan et særskilt sprogvalg undgås med `language=da` (BEC07, s. 13). BEC oplyser ikke, præcis hvornår banken kræver SMS.

#### 3.4.2 SCA-tilgang og autentifikationsmekanisme

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| BEC02 | PSD2 PIS – Payment Initiation Service v5.0.2 | BEC, u.å.-d |
| BEC07 | PSD2 API Authentication Flows v.2022.11 | BEC, 2022 |
| SK01 | Open Banking Specifics in Denmark | Enable Banking, u.å. |

**Identificerede fund**

| Undersøgt egenskab | Dokumenteret resultat | Kilde-ID | Placering i dokumentationen |
|---|---|---|---|
| SCA-tilgang | Redirect-baseret SCA ved betalingsautorisation. | BEC07 | S. 3 og 8 |
| Autentifikationsforløb | Webbaserede og app-switch-baserede autentifikationsforløb understøttes. | BEC07 | S. 3–5 og 8–10 |
| Autentifikationsmekanisme | MitID anvendes til identifikation af kunden i begge dokumenterede PIS-forløb. | BEC07 | S. 3 og 8, trin 3 |
| Redirect-håndtering | TPP'en skal ved betalingsinitiering angive `TPP-Redirect-URI` og `TPP-Nok-Redirect-URI`. | BEC02 | `components.parameters.tppRedirectUri` og `components.parameters.tppNokRedirectUri` |
| App-switching | App-switching mellem TPP'ens app og mobilbanken samt overgang til MitID-appen understøttes. | BEC07 | S. 8–10, figur 3 |
| Webbaseret fallback | Autentifikationsforløbet fortsætter som et webbaseret forløb, hvis mobilbankappen ikke er installeret på kundens enhed. | BEC07 | S. 8, App-switch based authentication |
| TPP'ens valg af autentifikationsforløb | TPP'en kan gennemtvinge webbaseret autentifikation gennem HTTP-headeren `TPP-Force-Auth` med værdien `force-web`. | BEC02, BEC07 | `components.parameters.tppForceAuth`, s. 8 |

**Dokumentationsuddrag**

**Uddrag 1 – Understøttede SCA-forløb**

BEC07, s. 3

> 1. Web-based authentication flow based on redirect methodology
> 2. App-switch based authentication flow based on redirect methodology

På web sendes kunden fra TPP'ens hjemmeside til bankens hjemmeside. I appforløbet skifter kunden fra TPP'ens app til mobilbanken. Begge forløb bruger MitID-appen. Det er derfor overgangen til bankens miljø, der adskiller de to forløb.

**Uddrag 2 – Redirect-håndtering**

BEC02, `components.parameters.tppRedirectUri` og `components.parameters.tppNokRedirectUri`

Ved betalingsinitiering skal TPP'en angive to returadresser i HTTP-headere. Begge er markeret med `required: true` og har formatet `uri`.

| Header | Anvendelse |
|---|---|
| `TPP-Redirect-URI` | Kunden sendes tilbage efter godkendelsen. |
| `TPP-Nok-Redirect-URI` | Kunden sendes tilbage ved negativt udfald. Se afsnit 3.5.2 om fejl og afbrydelse. |

**Uddrag 3 – Webbaseret fallback**

BEC07, s. 8, App-switch based authentication

> If the PSU does not have the mobile bank app installed on the respective device, the SCA authentication flow will continue as web-based SCA authentication flow instead.

Enable Banking beskriver tilsvarende for Nykredit Bank, at omdirigeringen afhænger af, om MitNykredit er installeret (SK01, *Specifics per ASPSP*, *Nykredit Bank*). Eksemplet vedrører én bank og bruges kun som supplement til BEC07 (Enable Banking, u.å.).

**Uddrag 4 – Mulighed for at gennemtvinge webbaseret autentifikation**

BEC02, `components.parameters.tppForceAuth`

```json
"tppForceAuth": {
  "name": "TPP-Force-Auth",
  "in": "header",
  "description": "For TPPs to force the PSU authentication to use the web-based authentication. This can be done by setting the header value to \"force-web\". This will deactivate the app-switch based PSU authentication flow.\n",
  "schema": {
    "type": "string",
    "default": "force-web"
  }
}
```

Parameteren er blandt andet tilknyttet følgende operationer:

- `POST /{paymentService}/{paymentProduct}`
- `POST /{paymentService}/{paymentProduct}/{paymentId}/authorisations`

API-specifikationen angiver `force-web` som parameterens standardværdi. Parameteren er ikke markeret som obligatorisk. Den faktiske håndtering ved udeladelse af headeren er ikke verificeret gennem test.

BEC07 (s. 8, *Ability to force use of web-based authentication flow*) beskriver muligheden som en hjælp til TPP'er, der oplever tekniske problemer med app-skift.

**Sammenfatning**

I begge forløb sender TPP'en kunden videre til banken (redirect), og kunden identificerer sig med MitID. Hvis mobilbankappen mangler, fortsætter kunden i browseren. TPP'en kan også selv vælge webforløbet med `TPP-Force-Auth: force-web`. Valget vedrører, hvordan kunden kommer til banken (BEC, u.å.-d, 2022).

### 3.5 Respons- og statushåndtering

#### 3.5.1 Betalingsstatus

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| BEC02 | PSD2 PIS – Payment Initiation Service v5.0.2 | BEC, u.å.-d |
| BEC04 | Payment Flow | BEC, u.å.-a |

**Identificerede fund**

| Undersøgt egenskab | Dokumenteret resultat | Kilde-ID | Placering i dokumentationen |
|---|---|---|---|
| Respons ved betalingsinitiering | HTTP 201 med `transactionStatus`, `paymentId` og `_links` i responsmodellen. | BEC02 | `PaymentInitiationResponse` |
| Initial betalingsstatus | Begge responseksempler ved betalingsinitiering angiver `RCVD`. | BEC02 | `authObjectHasBeenCreated`, `authObjectHasntBeenCreated` |
| Betalingsstatusmodel | 11 deklarerede betalingsstatusværdier. | BEC02 | `PaymentInitiationStatusResponse.properties.transactionStatus` |
| Indhentning af betalingsstatus | Separat GET-operation med HTTP 200 og `transactionStatus` i responsmodellen. | BEC02 | `getPaymentInitiationStatusUsingGET` |
| SCA-statusmodel | Tre særskilte statusværdier for autorisationsressourcen. | BEC02 | `Authorisation.properties.scaStatus` |
| Indhentning af SCA-status | Separat GET-operation på autorisationsressourcen med HTTP 200 og `scaStatus` i responsmodellen. | BEC02 | `getPaymentInitiationAuthorisationUsingGET` |
| Identifikation af statusressourcer | Links til betalingsstatus og SCA-status fremgår af eksemplet på bankens svar ved implicit oprettelse af autorisationsressourcen. | BEC02 | `PaymentInitiationLinks`, `authObjectHasBeenCreated` |
| Betydning af ACSC | `AcceptedSettlementCompleted`. Afviklingens omfang er ikke nærmere specificeret i statusmodellen. | BEC02 | `PaymentInitiationStatusResponse.properties.transactionStatus.description` |
| Produktspecifik statushåndtering | Det er ikke fastslået, hvilke af de deklarerede statusværdier der kan forekomme ved indenlandske straksbetalinger. | BEC02 | `PaymentInitiationStatusResponse` |
| Statusopfølgning efter SCA | Betalingsillustrationen viser tilbagevenden til TPP'en efter validering af SCA. En efterfølgende statusforespørgsel fremgår ikke eksplicit af illustrationen. | BEC04 | Payment Creation Flow Overview |

De angivne schemaer findes under `components.schemas` i BEC02.

**Dokumentationsuddrag**

**Uddrag 1 – Status ved oprettelse af betalingen**

De to HTTP 201-eksempler i BEC02 er sammenlignet i afsnit 3.1.2, uddrag 3. Begge viser `RCVD` (modtaget), selvom banken kun har oprettet autorisationsressourcen i det ene eksempel. Koden dokumenterer ikke, at beløbet er reserveret. `PaymentInitiationResponse` har ingen `required`-liste for `transactionStatus`, `paymentId` eller `_links`.

**Uddrag 2 – To separate statusforespørgsler**

BEC02, `components.schemas.PaymentInitiationLinks.description`

> status: Link to retrieve the current status of the payment.

> scaStatus: Link to check the Strong Customer Authentication (SCA) status for the payment.

| Oplysning | GET-sti efter `/{paymentService}/{paymentProduct}/{paymentId}` | Respons ved HTTP 200 |
|---|---|---|
| Betalingsstatus | `/status` | `PaymentInitiationStatusResponse` med `transactionStatus` og eventuelt `psuMessage` |
| SCA-status | `/authorisations/{authorisationId}` | `Authorisation` med `scaStatus` |

**Uddrag 3 – Betalingsstatusser**

BEC02, `components.schemas.PaymentInitiationStatusResponse.properties.transactionStatus`, felterne `enum` og `description`.

| Statuskode | Dokumenteret betegnelse |
|---|---|
| `ACCP` | AcceptedCustomerProfile |
| `ACSC` | AcceptedSettlementCompleted |
| `ACSP` | AcceptedSettlementInProcess |
| `ACTC` | AcceptedTechnicalValidation |
| `ACWC` | AcceptedWithChange |
| `ACWP` | AcceptedWithoutPosting |
| `RCVD` | Received |
| `PDNG` | Pending |
| `RJCT` | Rejected |
| `CANC` | Cancelled |
| `PATC` | PartiallyAcceptedTechnical |

De samme 11 statusværdier er deklareret i `PaymentInitiationResponse`, `PaymentInitiationInfoResponse` og `PaymentInitiationStatusResponse`.

**Uddrag 4 – Status for kundens godkendelse**

BEC02, `components.schemas.Authorisation`

```json
{
  "title": "Authorisation",
  "type": "object",
  "properties": {
    "scaStatus": {
      "type": "string",
      "enum": [
        "CREATED",
        "PENDING",
        "APPROVED"
      ]
    }
  }
}
```

**Uddrag 5 – Tilbagevenden til TPP'en**

I *Payment Creation Flow Overview* (BEC04) validerer banken kundens godkendelse og sender kunden tilbage via `TPP-Redirect-URI`. Figuren slutter med `Complete` mellem TPP'en og kunden. Den viser ingen statusforespørgsel og angiver hverken tidspunkt eller interval for eventuelle gentagne forespørgsler.

**Sammenfatning**

TPP'en kan følge kundens godkendelse og selve betalingen hver for sig. En godkendt autorisation (`APPROVED`) er derfor ikke i sig selv en bekræftelse på, at betalingen er gennemført. BEC viser betalingsstatus i svaret ved oprettelsen og giver TPP'en mulighed for at hente den igen via `/status`.

BEC angiver 11 mulige betalingsstatusser i den fælles model. Det er ikke afklaret, om `PDNG` kan forekomme ved en straksbetaling. Betegnelsen for `ACSC` angiver afsluttet afvikling, men præciserer ikke, om forhandlerens konto er krediteret. BEC's illustration fastlægger heller ikke, hvornår TPP'en følger op på status (BEC, u.å.-a, u.å.-d).

#### 3.5.2 Fejlhåndtering

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| BEC02 | PSD2 PIS – Payment Initiation Service v5.0.2 | BEC, u.å.-d |
| BEC04 | Payment Flow | BEC, u.å.-a |
| BEC07 | PSD2 API Authentication Flows v.2022.11 | BEC, 2022 |

**Udvælgelsesprincip**

Kortlægningen omfatter de seks PIS-operationer fra afsnit 3.1.2 samt fejlhåndtering i forbindelse med betalingsautorisation og statusopfølgning. AIS-specifikke fejlmodeller, annulleringsoperationer og signing baskets indgår ikke i kriteriet.

**Identificerede fund**

| Undersøgt egenskab | Dokumenteret resultat | Kilde-ID | Placering i dokumentationen |
|---|---|---|---|
| HTTP-fejlstatuskoder | HTTP 400, 401, 403 og 404 er dokumenteret for samtlige seks undersøgte PIS-operationer. | BEC02 | De seks udvalgte operationers `responses` |
| Fejlresponsformat | Strukturerede JSON-responser gennem en fælles fejlmodel. | BEC02 | `TppMessages`, `TppMessage` |
| Fejlstruktur | Fejlmodellen understøtter en liste af fejlmeddelelser med felterne `category`, `code` og `text`. | BEC02 | `TppMessages.properties.tppMessages`, `TppMessage.properties` |
| Obligatoriske fejlfelter | Ingen af de to fejlschemaer indeholder en `required`-liste. | BEC02 | `TppMessages`, `TppMessage` |
| Fejlkoder | Fejlkoder er defineret som tekststrenge med eksempler. Der er ikke deklareret en udtømmende værdiliste i fejlmodellen. | BEC02 | `TppMessage.properties.code` |
| Anbefalede handlinger | Ingen særskilte maskinlæsbare felter til anbefalede handlinger eller genforsøg er identificeret i fejlmodellen. | BEC02 | `TppMessage.properties` |
| Supplerende fejlinformation | Valgfri fejlbeskrivelse gennem `psuMessage` ved indhentning af betalingsstatus. | BEC02 | `PaymentInitiationStatusResponse.properties.psuMessage` |
| Negativt udfald af SCA | Særskilt redirect-URI angives gennem den obligatoriske HTTP-header `TPP-Nok-Redirect-URI` ved betalingsinitiering. | BEC02 | `components.parameters.tppNokRedirectUri` |
| Afbrudt godkendelse eller fejl | Både kundens afbrydelse og en fejl kan føre til samme returadresse. | BEC02, BEC04, BEC07 | `tppNokRedirectUri`, *MitID – SCA authentication flows*, s. 4 og 9, trin 6 |
| Requestidentifikation | Obligatorisk og unik `X-Request-ID` i UUID-format for hvert API-kald. | BEC02 | `components.parameters.xRequestId` |

De angivne schemaer findes under `components.schemas` i BEC02.

**Dokumentationsuddrag**

**Uddrag 1 – HTTP-fejlstatuskoder**

BEC02, `paths`, de seks udvalgte operationers `responses`

| HTTP-statuskode | Dokumenteret beskrivelse |
|---|---|
| `400` | Incorrect request input / Bad request |
| `401` | Unauthorized |
| `403` | Forbidden |
| `404` | Not Found |

Ved indhentning af betalingsoplysninger, betalingsstatus og SCA-status suppleres beskrivelsen af HTTP 400 med et eksempel, hvor et forkert betalingsprodukt anvendes sammen med en given identifikator.

Alle fire fejlresponser henviser til `TppMessages`.

**Uddrag 2 – Fælles fejlresponsmodel**

BEC02, `components.schemas.TppMessages`

```json
{
  "title": "TppMessages",
  "type": "object",
  "properties": {
    "tppMessages": {
      "type": "array",
      "items": {
        "$ref": "#/components/schemas/TppMessage"
      }
    }
  },
  "description": "Messages to the TPP on operational issues."
}
```

Listen kan indeholde flere fejlmeddelelser. Hver meddelelse følger modellen `TppMessage`.

**Uddrag 3 – Fejlmeddelelsens struktur**

BEC02, `components.schemas.TppMessage.properties`. Eksemplerne er angivet for hvert felt.

| Felt | Datatype | Dokumenteret eksempel | Deklareret som obligatorisk | Deklareret `enum` |
|---|---|---|---|---|
| `category` | String | `ERROR` | Nej | Nej |
| `code` | String | `PAYMENT_FAILED` | Nej | Nej |
| `text` | String | `Invalid currency` | Nej | Nej |

Hverken `TppMessages` eller `TppMessage` har en `required`-liste. Eksemplerne giver ingen udtømmende oversigt over mulige fejlkoder. Der er heller ingen særskilte felter for anbefalede handlinger, midlertidige fejl eller genforsøg.

**Uddrag 4 – Supplerende fejlinformation ved betalingsstatus**

BEC02, `components.schemas.PaymentInitiationStatusResponse.properties.psuMessage`

```json
{
  "maxLength": 300,
  "type": "string",
  "description": "Optional error description. The field is visible only in case of an error. The psuMessage parameter often contains valuable error information in case an error happens in the phase of PSU authorizing a payment or something if went wrong in the payment initiation phase.",
  "example": "Optional error description"
}
```

| Egenskab | `tppMessages` | `psuMessage` |
|---|---|---|
| Responsmodel | `TppMessages` | `PaymentInitiationStatusResponse` |
| HTTP-status i de undersøgte responser | 400, 401, 403 og 404 | 200 |
| Datastruktur | Array af objekter | String |
| Særskilt fejlkodefelt | Ja | Nej |
| Beskrivende tekst | Ja | Ja |
| Strukturelt obligatorisk | Nej | Nej |

HTTP 200 angiver her, at banken har besvaret forespørgslen om betalingsstatus. Om banken har afvist betalingen, fremgår af `transactionStatus` (afsnit 3.5.1).

**Uddrag 5 – Afbrudt godkendelse og fejl**

Returadresserne er beskrevet i afsnit 3.4.2 (BEC02, `components.parameters.tppNokRedirectUri`).

BEC04 beskriver, at kunden ved fejl sendes til `TPP-Nok-Redirect-URI`. BEC07 præciserer på side 4 og 9 i trin 6, at kunden også sendes dertil, hvis vedkommende selv afbryder godkendelsen. TPP'en kan derfor ikke afgøre årsagen alene ud fra returadressen. BEC anbefaler i samme afsnit at bruge `psuMessage` til at få flere oplysninger, når de er tilgængelige (BEC, u.å.-a, 2022).

**Uddrag 6 – Requestidentifikation og sporbarhed**

BEC02, `components.parameters.xRequestId`

TPP'en skal give hvert af de seks undersøgte API-kald sit eget `X-Request-ID`. Headeren er obligatorisk, og identifikatoren skal have UUID-format.

| Identifikator | Identificeret objekt |
|---|---|
| `X-Request-ID` | Det enkelte API-kald |
| `paymentId` | Betalingsressourcen |
| `authorisationId` | Autorisationsressourcen |

`X-Request-ID` understøtter identifikation af det enkelte API-kald. Sammenkædning af flere API-kald i samme betalingsforløb forudsætter yderligere information om relationen mellem de enkelte kald og de tilhørende ressourcer.

**Sammenfatning**

Alle seks operationer har samme fejlmodel for HTTP 400, 401, 403 og 404. TPP'en kan modtage en kategori, en kode og en beskrivelse. Modellen angiver hverken alle mulige fejlkoder eller en fast regel for, hvornår et kald kan gentages.

En statusforespørgsel kan lykkes, selvom betalingen er afvist. TPP'en må derfor læse betalingsstatus og eventuelt `psuMessage`. Hvis kunden vender tilbage via den negative returadresse, kan årsagen være en afbrydelse eller en fejl. `X-Request-ID` identificerer det enkelte kald (BEC, u.å.-a, u.å.-d, 2022).

## 4. Dokumentationsmæssige begrænsninger

Kortlægningen bygger på BEC's API-specifikationer, tekniske webdokumentation og vejledning til kundens godkendelse af en betaling. Enable Banking supplerer beskrivelsen af omdirigering med et eksempel fra én bank.

### 4.1 API-specifikationer og teknisk webdokumentation

BEC bruger samme datamodel til flere betalingsprodukter. Et krav til en straksbetaling kan derfor stå i beskrivelsen af et felt, selvom det ikke fremgår af modellens liste over obligatoriske felter. For eksempel er den generelle grænse for modtagerens navn 140 tegn, mens BEC angiver 70 tegn for straksbetalinger (BEC, u.å.-d).

Der er også tilfælde, hvor et eksempel afviger fra en feltbeskrivelse. Det gælder blandt andet modtagerbankens identifikationskode ved brug af BBAN (afsnit 3.2.1). I disse tilfælde fremgår begge oplysninger af kortlægningen. Den samme sondring mellem den generelle model og det enkelte betalingsprodukt er anvendt ved gennemgangen af betalingsstatus i afsnit 3.5.1.

### 4.2 Autentifikationsforløb, testmiljø og integrationstests

Illustrationerne i BEC07 viser, hvornår kunden identificerer sig, vælger konto og godkender betalingen. De kan bruges til at sammenligne rækkefølgen af trinnene. Antallet af skærmbilleder og klik kan variere med enheden og den valgte løsning (BEC, 2022, s. 3–5, 8–10 og 13).

BEC beskriver i PIS-specifikationen, at testmiljøet (sandbox) simulerer oprettelsen af en betalingsanmodning. Oprettelsen ændrer ikke de data, som efterfølgende kald om betalingsoplysninger og status returnerer. Man kan derfor ikke bruge disse svar til at følge en konkret testbetalings udvikling fra modtagelse til afvikling (BEC02, `info.description`, *Note about this version*).

Der er ikke gennemført selvstændige integrationstests. Eksemplerne i bilaget stammer fra dokumentationen.

### 4.3 Bankspecifikke variationer og analytisk fortolkning

BEC leverer løsningen på vegne af de tilknyttede banker. TPP'en skal etablere adgang til hver bank, men det er ikke undersøgt, om bankerne har forskellige krav til eksempelvis kundens godkendelse eller behandlingen af fejl (BEC, u.å.-d, u.å.-e).

Casevirksomheden anvender en ekstern integrationsudbyder. BEC's dokumentation viser, hvilke muligheder udbyderen har. Den kan ikke alene afgøre, hvilke muligheder udbyderen benytter. Valget af implicit oprettelse i afsnit 3.4.1 er derfor en forudsætning for det beskrevne forløb.

Vurderingen af, om TPP'en kan undvære et forudgående AIS-samtykke, bygger på en sammenholdning af kravene til betalingsanmodningen og bankens mulighed for at lade kunden vælge konto undervejs. Begrundelsen fremgår af afsnit 3.3.2.

### 4.4 Kortlægningens aktualitet

Kortlægningen omfatter PIS 5.0.2, AIS 1.8.5 og CIS 1.6.3. BEC henviser fra *Payment flow* til vejledningen om MitID fra 2022 (version 2022.11). Vejledningen bruges til at beskrive rækkefølgen af kundens handlinger. Det er ikke efterprøvet, om hver enkelt bank fortsat viser de samme skærmbilleder (BEC, u.å.-a, 2022).

## Litteraturliste

BEC. (u.å.-a). *Payment flow*. API Developer Portal. Hentet 2. december 2026 fra <https://apiportal.prod.bec.dk/openbanking/sandbox/payment-flow>

BEC. (u.å.-b). *PSD2 AIS – Account Information Service* (version 1.8.5) [OpenAPI-specifikation]. API Developer Portal. Hentet 2. december 2026 fra <https://apiportal.prod.bec.dk/openbanking/sandbox/product/21/api/11#/PSD2AISAccountInformationService_185/overview>

BEC. (u.å.-c). *PSD2 CIS – Consent Information Service* (version 1.6.3) [OpenAPI-specifikation]. API Developer Portal. Hentet 2. december 2026 fra <https://apiportal.prod.bec.dk/openbanking/sandbox/product/22/api/13#/PSD2CISConsentInformationService_163/overview>

BEC. (u.å.-d). *PSD2 PIS – Payment Initiation Service* (version 5.0.2) [OpenAPI-specifikation]. API Developer Portal. Hentet 2. december 2026 fra <https://apiportal.prod.bec.dk/openbanking/sandbox/product/44/api/43#/PSD2PISPaymentInitiationService_502/overview>

BEC. (u.å.-e). *Security models and flows*. API Developer Portal. Hentet 3. december 2026 fra <https://apiportal.prod.bec.dk/openbanking/sandbox/security-models-and-flows>

BEC. (2022). *PSD2 API authentication flows: Based on web-based and app-switch approach with MitID* (version 2022.11). Hentet 2. december 2026 fra <https://apiportal.prod.bec.dk/openbanking/sandbox/themes/bec_psd2_theme/filelinks/Documentation%20of%20SCA%20authentication%20flows%20for%20PSD2%20API%20v.2022.11.pdf>

Enable Banking. (u.å.). *Open Banking specifics in Denmark*. Hentet 29. oktober 2026 fra <https://enablebanking.com/docs/markets/dk/#specifics-per-aspsp>
