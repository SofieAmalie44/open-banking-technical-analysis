# Bilag 4.2.2: Teknisk kortlægning af Danske Banks Open Banking-API

## 1. Formål og afgrænsning

Bilaget dokumenterer grundlaget for kortlægningen af Danske Banks Open Banking-API. Resultaterne anvendes i sammenligningsmatrixen i hovedopgavens afsnit 4.2. For hvert kriterium fremgår de centrale fund, deres kilder og de oplysninger, der gør undersøgelsen efterprøvelig.

Undersøgelsen tager udgangspunkt i en privatkunde, der ønsker at foretage en indenlandsk konto-til-konto-straksbetaling (Account-to-Account, A2A) i DKK til en forhandler gennem en tredjepartsudbyder. Betalerens kontooplysninger er ikke kendt på forhånd, og der er ikke oprettet et samtykke til at indhente kontooplysninger.

Kortlægningen omfatter betalingsinitiering (PIS), herunder godkendelse af betalingen, autentifikation, betalingsstatus og fejlhåndtering. Kontooplysningstjenesten (AIS) og øvrige API'er inddrages, hvor de har direkte betydning for betalingsforløbet. Manuel indtastning af kontooplysninger, undtagelser fra stærk kundeautentifikation (SCA) samt bankens interne betalingsbehandling, clearing og afvikling ligger uden for undersøgelsen.

Alternative betalings- og autorisationsforløb inddrages, når de bidrager til forståelsen af bankens løsninger. Kortlægningen bygger på analyse af API-specifikationer og teknisk dokumentation, suppleret af interviewbaseret empiri (bilag 1).

## 2. Kildeoversigt

Kilderne er opdelt i Danske Banks egen dokumentation, supplerende teknisk dokumentation og interviewbaseret empiri. Hver kilde har et internt kilde-ID, som supplerer APA-henvisningerne og gør det lettere at finde de bagvedliggende oplysninger.

### 2.1 API-specifikationer

| Kilde-ID | Kilde | Kildetype | Version | Relevans | APA-henvisning |
|---|---|---|---|---|---|
| DB02 | [Payment Initiation – PSD2 – API Reference](sources/api-specifications/payment-initiation-psd2-v4-0-1.json) | OpenAPI-specifikation (JSON) | v4.0.1 | API-design, endpoints, datakrav, betalingsstatus og fejlhåndtering. | Danske Bank, u.å.-h |
| DB06 | [Events – PSD2 – API Reference](sources/api-specifications/events-psd2-v4-0-1.json) | OpenAPI-specifikation (JSON) | v4.0.1 | Hændelsesbaseret kommunikation og polling (løbende forespørgsler). | Danske Bank, u.å.-d |

### 2.2 Teknisk dokumentation

| Kilde-ID | Kilde | Kildetype | Version | Relevans | APA-henvisning |
|---|---|---|---|---|---|
| DB01 | [Payment Initiation – PSD2](https://developers.danskebank.com/regulatory-apis/payment-initiation---psd2?environment=PROD) | Webdokumentation | v4.0.1 | Betalingsflow, betalingssamtykke og autorisation. | Danske Bank, u.å.-g |
| DB05 | [Events – PSD2](https://developers.danskebank.com/regulatory-apis/events---psd2?environment=PROD) | Webdokumentation | v4.0.1 | Hændelsesbaseret kommunikation og polling. | Danske Bank, u.å.-c |
| DB07 | [Regulatory APIs](https://developers.danskebank.com/regulatory-apis) | Webdokumentation | Ikke angivet | API-standard og landespecifikke tilpasninger. | Danske Bank, u.å.-i |
| DB09 | [Open Id Configuration](https://developers.danskebank.com/regulatory-apis/open-id-configuration) | Webdokumentation | Ikke angivet | Autorisationskonfiguration, understøttede scopes og landespecifikke autorisationsforhold. | Danske Bank, u.å.-f |
| DB10 | [API Authorization](https://developers.danskebank.com/regulatory-apis/api-authorization) | Webdokumentation | Ikke angivet | Autorisationsflow, autentifikation, tokenhåndtering og app-to-app-omdirigering. | Danske Bank, u.å.-a |
| DB11 | [Payment Initiation Details](https://developers.danskebank.com/regulatory-apis/instruction-details#denmark) | Webdokumentation | Opdateret 25.11.2026 | Landespecifikke betalingsinstrumenter, kundekanaler og betalingsspecifikke datakrav. | Danske Bank, 2026 |
| DB12 | [Known issues](https://developers.danskebank.com/regulatory-apis/known-issues) | Webdokumentation | Ikke angivet | Kendte integrationsproblemer, autorisationsrespons og fejlhåndtering. | Danske Bank, u.å.-e |
| DB14 | [Consent Journey – Error Codes](https://developers.danskebank.com/content/files/Consent_Journey_-_Error_Codes.xlsx) | Excel-dokumentation | Ikke angivet | Konkrete fejlårsager ved samtykkeoperationer og PSU-autentifikation. | Danske Bank, u.å.-b |

### 2.3 Supplerende teknisk dokumentation

| Kilde-ID | Kilde | Kildetype | Version | Relevans | APA-henvisning |
|---|---|---|---|---|---|
| SK01 | [Open Banking Specifics in Denmark](https://enablebanking.com/docs/markets/dk/#specifics-per-aspsp) | Teknisk webdokumentation | Ikke angivet | Supplerende dokumentation af SCA og autentifikationsmekanismer. | Enable Banking, u.å. |
| SK06 | [Payment Initiation API Profile](https://openbankinguk.github.io/read-write-api-site3/v4.0.1/profiles/payment-initiation-api-profile.html) | Teknisk standarddokumentation | v4.0.1 | Betalingsflows, kontovalg, statusmodeller og statuskommunikation. | Open Banking Limited, u.å. |
| SK07 | [External Code Sets](https://github.com/OpenBankingUK/External_Internal_CodeSets/blob/main/3Q2025_externalcodesets_v2.json) | JSON-baseret kodekatalog | 3Q2025, v2 | Betydningen af betalingsstatuskoder i `ExternalPaymentTransactionStatus1Code`. | Open Banking Limited, 2025 |

### 2.4 Interviewbaseret empiri

| Kilde-ID | Kilde | Kildetype | Relevans | Henvisning |
|---|---|---|---|---|
| IE01 | CTO-interview | Semistruktureret interview | Praktiske erfaringer med Open Banking-integrationer og betalingsforløb. | Bilag 1 |

Interviewbaseret empiri anvendes i anonymiseret form i den tekniske kortlægning. Af hensyn til fortrolighed offentliggøres hverken interviewmaterialet, interviewpersonernes identitet eller casevirksomhedens navn i GitHub-repositoriet. Henvisninger til IE01 refererer til interviewbilaget i hovedopgaven.

## 3. Teknisk kortlægning

Kortlægningen følger de fem kategorier og ti kriterier i sammenligningsmatrixen i afsnit 4.2. For hvert kriterium skelnes der mellem direkte dokumenterede egenskaber og resultater, der er udledt ved at sammenholde kilderne. Uddrag gengives med kilde-ID og placering, så de kan genfindes i dokumentationen.

### 3.1 API-design

#### 3.1.1 API-standard

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| DB02 | Payment Initiation – PSD2 v4.0.1 | Danske Bank, u.å.-h |
| DB07 | Regulatory APIs | Danske Bank, u.å.-i |

**Identificerede fund**

| Undersøgt egenskab | Resultat | Kilde-ID | Placering |
|---|---|---|---|
| API-standard | Open Banking UK med landespecifikke udvidelser. | DB07 | Introduction |
| Bankspecifikke tilpasninger | Eksempelvis kontoidentifikationsformatet `DK.DanskeBank.AccountNumber`. | DB02 | `components.schemas.OBInternalAccountIdentification47Code` |
| API-version | 4.0.1 | DB02 | `info.version` |
| Specifikationsversion | OpenAPI 3.0.1 | DB02 | `openapi` |

**Dokumentationsuddrag**

Uddrag 1 – API-standard og landespecifikke tilpasninger (DB07, Introduction):

> All APIs are based on Open Banking UK standards described here: [link]. Where necessary the APIs were enhanced to support other EU countries.

Dokumentationen skelner mellem Open Banking API'er til Storbritannien og PSD2-API'er til blandt andet Danmark. Begge bygger på den britiske Open Banking-standard, som Danske Bank har tilpasset til andre markeder.

Uddrag 2 – API- og specifikationsversion (DB02, `openapi` og `info.version`):

```json
"openapi": "3.0.1"
```

```json
"version": "4.0.1"
```

Uddrag 3 – Kontoidentifikationsformater (DB02, `components.schemas.OBInternalAccountIdentification47Code`):

```json
"x-namespaced-enum": [
  "UK.OBIE.IBAN",
  "UK.OBIE.SortCodeAccountNumber",
  "DK.DanskeBank.AccountNumber"
]
```

Det sidste format er Danske Banks eget format for kontonumre, som ikke angives som IBAN eller SortCodeAccountNumber.

**Sammenfatning**

Danske Banks PSD2-API'er bygger på Open Banking UK med bank- og landespecifikke tilpasninger. Betalings-API'et har version 4.0.1 og er beskrevet i OpenAPI 3.0.1. Sidstnævnte er versionen af det format, som anvendes til at beskrive API'et, og ikke versionen af selve betalings-API'et. Den præcise version af den bagvedliggende Open Banking UK-standard fremgår ikke af dokumentationen (Danske Bank, u.å.-h, u.å.-i).

#### 3.1.2 Endpoints og HTTP-metoder

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| DB02 | Payment Initiation – PSD2 v4.0.1 | Danske Bank, u.å.-h |
| DB11 | Payment Initiation Details | Danske Bank, 2026 |

**Identificerede fund**

De relevante API-operationer findes under Domestic Payments (indenlandske betalinger). POST bruges her til at oprette en ressource, mens GET bruges til at hente oplysninger om en eksisterende ressource.

| Operation | HTTP-metode | Endpoint | operationId |
|---|---|---|---|
| Opret betalingssamtykke | POST | `/{CountryCode}/domestic-payment-consents` | `CreateDomesticPaymentConsents` |
| Hent betalingssamtykke | GET | `/domestic-payment-consents/{ConsentId}` | `GetDomesticPaymentConsentsConsentId` |
| Kontroller tilgængelige midler | GET | `/domestic-payment-consents/{ConsentId}/funds-confirmation` | `GetDomesticPaymentConsentsConsentIdFundsConfirmation` |
| Opret betaling | POST | `/domestic-payments` | `CreateDomesticPayments` |
| Hent betaling og status | GET | `/domestic-payments/{DomesticPaymentId}` | `GetDomesticPaymentsDomesticPaymentId` |

Operationerne findes under `paths` i DB02 og kan genfindes ved hjælp af deres `operationId`. Kontrol af tilgængelige midler er en understøttende operation; dokumentationen viser ikke, at den er obligatorisk i alle betalingsforløb. Internationale og planlagte betalinger, filbetalinger og stående betalingsordrer er ikke medtaget.

**Dokumentationsuddrag**

Uddrag 1 – Sammenhæng mellem betalingssamtykke og betaling (DB02, `components.schemas.OBWriteDomestic2.properties.Data`):

```json
"required": [
  "ConsentId",
  "Initiation"
]
```

Ved oprettelse af betalingen skal TPP'en angive `ConsentId`, som er bankens identifikator for det tidligere oprettede betalingssamtykke. Samtykke og betaling er dermed to forskellige ressourcer med en teknisk kobling.

Uddrag 2 – Valg af betalingsinstrument (DB02, `components.schemas.OBInternalLocalInstrument13Code`):

> User community specific instrument.
> Mandatory for PSD2 payments. Different for each country and channel.

Uddrag 3 – Det relevante danske betalingsprodukt (DB11, Denmark):

| LocalInstrument | Description | Channel |
|---|---|---|
| `DK.DanskeBank.DK.TransferFunds.URGP` | Danish account transfer – depending on beneficiary's bank will reach beneficiary's account immediately. | Private |

Danske Bank beskriver således et betalingsprodukt til privatkunder, hvor den umiddelbare kreditering afhænger af modtagerens bank. Betalingstypen angives i feltet `LocalInstrument`, ikke gennem et selvstændigt endpoint for straksbetalinger.

**Sammenfatning**

Danske Bank anvender separate POST-operationer til betalingssamtykke og betaling. Betalingen henviser til samtykket gennem `ConsentId`. De tilhørende GET-operationer gør det muligt at indhente oplysninger og status. Det undersøgte betalingsprodukt benytter de fælles indenlandske betalingsendpoints og instrumentet `DK.DanskeBank.DK.TransferFunds.URGP` (Danske Bank, u.å.-h, 2026).

### 3.2 Datakrav

#### 3.2.1 Obligatoriske request-parametre

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| DB02 | Payment Initiation – PSD2 v4.0.1 | Danske Bank, u.å.-h |
| DB11 | Payment Initiation Details | Danske Bank, 2026 |

**Udvælgelsesprincip**

Kriteriet omfatter de obligatoriske betalingsoplysninger i forespørgslens indhold (request-body) ved oprettelse af betalingssamtykke og betaling. HTTP-headers, path- og query-parametre indgår ikke. Der skelnes mellem felter, der er obligatoriske ifølge API'ets datastruktur, og yderligere krav i feltbeskrivelserne eller dokumentationen af det konkrete betalingsprodukt.

**Identificerede fund**

| Parameter | Betydning | Datakrav |
|---|---|---|
| `Data.Initiation` | Betalingsinstruktion. | Obligatorisk objekt |
| `InstructionIdentification` og `EndToEndIdentification` | Identifikation af instruktion og transaktion. | Obligatoriske |
| `InstructedAmount` | Beløb og valuta. | Obligatorisk |
| `CreditorAccount` | Modtagerens konto. | Obligatorisk |
| `DebtorAccount` | Betalerens konto. | Strukturelt valgfri |
| `Risk` | Oplysninger til risikovurdering. | Obligatorisk objekt |
| `ConsentId` | Reference til betalingssamtykke. | Obligatorisk ved oprettelse af betaling |
| `LocalInstrument` | Betalingstype. | Obligatorisk ifølge feltbeskrivelsen |
| `RemittanceInformation` | Betalingsreference eller betalingstekst. | Alternativt produktspecifikt krav, analytisk fortolket |
| `SupplementaryData` | Supplerende betalingsoplysninger. | Ingen identificerede obligatoriske krav i scenariet |

**Dokumentationsuddrag**

Uddrag 1 – Obligatoriske objekter og felter (DB02, `components.schemas.OBWriteDomesticConsent4` og `OBWriteDomestic2`):

Begge request-modeller kræver objekterne `Data` og `Risk`. Under `Data` kræves `Initiation` i begge modeller, mens `ConsentId` kun kræves ved oprettelse af betaling. `OBRisk1` har ingen `required`-liste på objektniveau; det er derfor selve objektet og ikke dets direkte underfelter, der er strukturelt obligatorisk.

Placering: `properties.Data.properties.Initiation` i begge modeller.

```json
"required": [
  "InstructionIdentification",
  "EndToEndIdentification",
  "InstructedAmount",
  "CreditorAccount"
]
```

Beløbsobjektet kræver `Amount` og `Currency`, og kreditorkontoen kræver `SchemeName`, `Identification` og `Name`. Det centrale fund er, at `DebtorAccount` ikke findes i nogen af modellernes `required`-lister. Kravene til debitoroplysninger behandles i afsnit 3.2.2.

Uddrag 2 – Betalingsproduktspecifikke krav (DB02, `components.schemas.OBInternalLocalInstrument13Code`; DB11, Denmark):

Selvom `LocalInstrument` ikke står i `required`-listen, angiver feltbeskrivelsen, at feltet er obligatorisk for PSD2-betalinger (jf. afsnit 3.1.2).

| Reference | Unstructured |
|---|---|
| Either of, reference must start with 'RF', 25 chars | Either of, 140 chars |

Denne beskrivelse af `DK.DanskeBank.DK.TransferFunds.URGP` fortolkes som et krav om enten en struktureret RF-reference eller en ustruktureret betalingstekst.

Uddrag 3 – Supplerende betalingsdata (DB11, Supplementary Data Usage):

> PSD2 PI Supplementary Data Usage: Data/Initiation/SupplementaryData – Usage depends on LocalInstrument value.

Feltet `DebtorEntryText` er valgfrit for alle betalingsinstrumenter. Der er ikke identificeret yderligere obligatoriske krav til `SupplementaryData` for det valgte betalingsprodukt.

**Sammenfatning**

De obligatoriske oplysninger vedrører primært betalingsinstruktionen, modtagerens konto, betalingstypen og et risikoobjekt. Ved oprettelse af betaling skal samtykke-ID'et desuden angives. Betalerens konto er ikke strukturelt obligatorisk. Den produktspecifikke dokumentation fortolkes som et krav om enten en struktureret eller ustruktureret betalingsreference (Danske Bank, u.å.-h, 2026).

#### 3.2.2 Debitoroplysninger

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| DB02 | Payment Initiation – PSD2 v4.0.1 | Danske Bank, u.å.-h |

**Identificerede fund**

| Undersøgt egenskab | Resultat | Placering i DB02 |
|---|---|---|
| Krav om debitorkonto | Valgfri ved oprettelse af betalingssamtykke og betaling. | `OBWriteDomesticConsent4`, `OBWriteDomestic2` |
| Krævede oplysninger, hvis kontoen angives | `SchemeName` (kontoformat) og `Identification` (kontoidentifikation). | `Data.Initiation.DebtorAccount` |
| Valgfrie oplysninger | `Name`, `SecondaryIdentification` og `Proxy`. | Samme objekt |
| Kontoidentifikationsformater | IBAN, SortCodeAccountNumber og Danske Banks eget kontoformat. | `OBInternalAccountIdentification47Code` |

**Dokumentationsuddrag**

Uddrag 1 – Krav til debitorkonto (DB02, `components.schemas.OBWriteDomesticConsent4` og `OBWriteDomestic2`, under `properties.Data.properties.Initiation.properties.DebtorAccount`):

```json
"required": [
  "SchemeName",
  "Identification"
]
```

Disse to felter er obligatoriske, hvis objektet angives. Selve `DebtorAccount`-objektet er valgfrit, som dokumenteret i afsnit 3.2.1.

Uddrag 2 – Kontoidentifikationsformater (DB02, `components.schemas.OBInternalAccountIdentification47Code`):

```json
"x-namespaced-enum": [
  "UK.OBIE.IBAN",
  "UK.OBIE.SortCodeAccountNumber",
  "DK.DanskeBank.AccountNumber"
]
```

Feltbeskrivelsen angiver:

> DK.DanskeBank.AccountNumber - Account number which is not IBAN or SortCodeAccountNumber.
> Available for all countries and brands in Danske Bank Group.

IBAN og `DK.DanskeBank.AccountNumber` vurderes at være de relevante formater for scenariet. Anvendelsen af `UK.OBIE.SortCodeAccountNumber` til danske straksbetalinger er ikke specifikt dokumenteret.

**Sammenfatning**

API-specifikationen stiller ikke et strukturelt krav om at angive betalerens konto ved oprettelse af betalingssamtykke eller betaling. Hvis kontoen angives, kræves kontoformat og kontoidentifikation. Dette viser, hvilke oplysninger API'et kræver, men ikke i sig selv, hvor eller hvornår kunden vælger sin konto (Danske Bank, u.å.-h). Kontovalget behandles i afsnit 3.3.1.

### 3.3 Betalingsflow

#### 3.3.1 Kontovalg

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| DB02 | Payment Initiation – PSD2 v4.0.1 | Danske Bank, u.å.-h |
| DB10 | API Authorization | Danske Bank, u.å.-a |
| SK06 | Payment Initiation API Profile v4.0.1 | Open Banking Limited, u.å. |
| IE01 | CTO-interview | Bilag 1 |

**Identificerede fund**

| Undersøgt egenskab | Resultat | Dokumentationsgrundlag |
|---|---|---|
| Forudgående identifikation af debitorkonto | Ikke strukturelt påkrævet. | DB02, jf. afsnit 3.2.2 |
| Placering af kundens autorisation | Kunden omdirigeres til banken for at autentificere sig og godkende samtykket. | DB10, trin 4 og 5 |
| Placering og tidspunkt for kontovalg | Vurderes at finde sted hos banken under autorisationen af betalingssamtykket, hvis kontoen ikke er angivet på forhånd. | DB02, DB10, SK06, IE01 |

**Dokumentationsuddrag**

Uddrag 1 – Forudgående kontoidentifikation (DB02):

Som dokumenteret i afsnit 3.2.2 er `DebtorAccount` valgfri i begge request-modeller. Der er derfor ikke et strukturelt krav om at kende kontoen, før betalingssamtykket oprettes.

Uddrag 2 – Kundens autorisation (DB10, [5] PSU performs authorization):

> After PSU successfully authenticates he is redirected to the consent screen where he can review the authorizations requested by TPP and agree or decline them.

Kunden godkender eller afviser således samtykket i bankens brugergrænseflade. Det viste sekvensdiagram tager udgangspunkt i AIS, men autorisationsdokumentationen omfatter også PIS og CFS (kontrol af tilgængelige midler). Kontovalget fremgår ikke eksplicit af Danske Banks beskrivelse.

Uddrag 3 – Kontovalg i Open Banking UK-standarden (SK06, Basics → Steps → Step 3: Authorise Consent):

> The PSU selects the debtor account at this stage (if it has not been previously specified in Step 1).

Standarden beskriver, at kunden vælger kontoen under autorisationen, hvis den ikke allerede er angivet. Dette understøtter vurderingen af kontovalget, men dokumenterer ikke i sig selv Danske Banks implementering.

Uddrag 4 – Interviewbaseret empiri (IE01):

CTO-interviewet beskriver, hvordan kunder ved bankintegrationer uden krav om forudgående debitoroplysninger kan vælge konto og godkende betalingen i bankens brugergrænseflade. Interviewet knytter dog ikke dette forløb eksplicit til Danske Bank (bilag 1).

**Sammenfatning**

På baggrund af API-specifikationen, bankens autorisationsdokumentation, Open Banking UK-standarden og interviewet vurderes kunden at kunne vælge sin konto hos Danske Bank under PIS-autorisationsforløbet. Kontovalgets konkrete placering og tidspunkt er analytisk udledt og ikke direkte dokumenteret af Danske Bank eller verificeret gennem praktiske tests (Danske Bank, u.å.-a, u.å.-h; Open Banking Limited, u.å.; bilag 1).

#### 3.3.2 AIS-afhængighed

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| DB01 | Payment Initiation – PSD2 | Danske Bank, u.å.-g |
| DB02 | Payment Initiation – PSD2 v4.0.1 | Danske Bank, u.å.-h |
| DB09 | Open Id Configuration | Danske Bank, u.å.-f |
| DB10 | API Authorization | Danske Bank, u.å.-a |

**Udvælgelsesprincip**

Der skelnes mellem direkte teknisk AIS-afhængighed (AIS er et eksplicit krav i betalings-API'et) og procesmæssig AIS-afhængighed (AIS er nødvendigt for at fremskaffe kontooplysninger før betalingen). Der undersøges desuden, om AIS og PIS kan kombineres i samme samtykke.

**Identificerede fund**

| Undersøgt egenskab | Resultat | Dokumentationsgrundlag |
|---|---|---|
| Direkte teknisk AIS-afhængighed | Ingen identificeret; PIS anvender et selvstændigt betalingssamtykke. | DB02, DB10 |
| Procesmæssig AIS-afhængighed | Ingen identificeret obligatorisk afhængighed i scenariet. Analytisk udledt. | DB01, DB02, afsnit 3.3.1 |
| Kombineret AIS/PIS-samtykke | Samtykker med begge tjenesters adgangsomfang understøttes ikke. | DB09 |
| Adskillelse mellem tjenester | AIS og PIS anvender særskilte scopes (`accounts` og `payments`). | DB10 |

Et scope angiver, hvilken type adgang der anmodes om i autorisationsforløbet.

**Dokumentationsuddrag**

Uddrag 1 – Selvstændigt PIS-forløb (DB01, API Overview):

> When a TPP wants to initiate a payment (with PSU being the payer) it acquires a temporary access token and creates a payment consent.

> Payment consent needs to be confirmed by the PSU (OpenID Connect Hybrid Flow). If PSU approves it then TPP will receive an access token that will allow him to create a payment request and thus submit the payment for processing.

Banken beskriver et selvstændigt betalingsforløb med oprettelse af samtykke, kundens godkendelse og efterfølgende oprettelse af betaling. Der indgår ikke forudgående indhentning af kontooplysninger. Sammenholdt med den valgfrie angivelse af debitorkonto (afsnit 3.2.2) og vurderingen af kontovalget (afsnit 3.3.1) er der ikke identificeret et obligatorisk AIS-trin.

Uddrag 2 – Adskilte scopes (DB10, [2] TPP retrieves a Client Credentials Grant token og [4] TPP initiates PSU authorization):

| Tjeneste | Scope |
|---|---|
| AIS | `accounts` |
| PIS | `payments` |
| CFS | `fundsconfirmations` |

Uddrag 3 – Kombinerede samtykker (DB09, Parameter description – scopes_supported):

> Danske Bank does not support multi scope consents, so "openid accounts payments" should not be used.

Dette udelukker ikke anvendelsen af AIS og PIS som separate tjenester i samme overordnede betalingsproces.

**Sammenfatning**

Der er ikke identificeret en direkte teknisk AIS-afhængighed i PIS-implementeringen. På baggrund af det dokumenterede betalingsforløb og vurderingen af kontovalget identificeres heller ingen obligatorisk procesmæssig AIS-afhængighed i scenariet. AIS og PIS har separate samtykker og scopes; et kombineret samtykke understøttes ikke (Danske Bank, u.å.-a, u.å.-f, u.å.-g, u.å.-h).

### 3.4 Autentifikation

#### 3.4.1 SCA-forløb

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| DB01 | Payment Initiation – PSD2 | Danske Bank, u.å.-g |
| DB02 | Payment Initiation – PSD2 v4.0.1 | Danske Bank, u.å.-h |
| DB10 | API Authorization | Danske Bank, u.å.-a |
| SK01 | Open Banking Specifics in Denmark | Enable Banking, u.å. |

**Udvælgelsesprincip**

Kriteriet undersøger antallet og placeringen af separate SCA-forløb. Der skelnes mellem et samlet autorisationsforløb og de enkelte handlinger, som kunden udfører inden for dette, f.eks. login, kontovalg og godkendelse.

**Identificerede fund**

| Undersøgt egenskab | Resultat | Dokumentationsgrundlag |
|---|---|---|
| Antal SCA-forløb | Ét samlet SCA-forløb, analytisk udledt. | DB01, DB02, DB10, SK01 |
| Forudgående AIS-autorisation | Ingen identificeret obligatorisk AIS-autorisation. | Afsnit 3.3.2 |
| Placering af PIS-autorisation | Efter oprettelse af betalingssamtykke og før oprettelse af betaling. | DB01 |
| Autentifikation og samtykkegodkendelse | Indgår i samme overordnede autorisationsforløb. | DB10 |
| Genbrug af PIS-access token | Understøttes ikke ifølge dokumentationen. | DB01 |

**Dokumentationsuddrag**

Uddrag 1 – Godkendelse af betalingssamtykke (DB01, API Overview):

> Payment consent needs to be confirmed by the PSU (OpenID Connect Hybrid Flow).

> The access tokens for Payment Initiation api cannot be refreshed or reused. The Authorization steps need to be repeated for each payment (unless special conditions apply).

Et access token fungerer som adgangsbevis til API'et. Efter kundens godkendelse modtager TPP'en et token, der gør det muligt at oprette betalingen. Dokumentationen beskriver ikke et yderligere kundeautorisationsforløb ved denne oprettelse.

Uddrag 2 – Autentifikation og godkendelse (DB10, [5] PSU performs authorization):

Som beskrevet i afsnit 3.3.1 autentificeres kunden og godkender samtykket inden for samme overordnede autorisationsforløb. Enable Banking beskriver desuden, at Danske Bank anvender SCA i sit omdirigeringsbaserede autentifikationsforløb (SK01).

**Analytisk vurdering**

På baggrund af afsnit 3.2.2, 3.3.1 og 3.3.2 opstilles følgende betalingsforløb:

1. TPP indhenter et midlertidigt access token gennem Client Credentials Grant (TPP'ens egen autentifikation).
2. TPP opretter betalingssamtykket uden angivelse af debitorkonto.
3. Kunden omdirigeres til bankens autorisationsmiljø.
4. Kunden autentificeres, vælger konto og godkender samtykket inden for samme overordnede autorisationsforløb.
5. Kunden omdirigeres tilbage til TPP'en, som modtager en autorisationskode og et ID-token.
6. TPP udveksler autorisationskoden til et access token (Authorization Code Grant).
7. TPP opretter betalingen.

Kontovalgets placering er analytisk udledt. Den konkrete rækkefølge og antallet af kundeinteraktioner inden for autorisationsforløbet er ikke fuldt dokumenteret.

**Sammenfatning**

Da der ikke er identificeret en obligatorisk forudgående AIS-autorisation, vurderes betalingsinitieringen at kunne gennemføres med ét samlet SCA-forløb knyttet til PIS. Det er en analytisk vurdering af antallet af separate forløb og ikke en empirisk verificering af antallet af autentifikations- eller godkendelsestrin, kunden oplever (Danske Bank, u.å.-a, u.å.-g, u.å.-h; Enable Banking, u.å.).

#### 3.4.2 SCA-tilgang og autentifikationsmekanisme

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| DB01 | Payment Initiation – PSD2 | Danske Bank, u.å.-g |
| DB09 | Open Id Configuration | Danske Bank, u.å.-f |
| DB10 | API Authorization | Danske Bank, u.å.-a |
| DB12 | Known issues | Danske Bank, u.å.-e |
| SK01 | Open Banking Specifics in Denmark | Enable Banking, u.å. |

**Udvælgelsesprincip**

Der skelnes mellem, hvordan kunden føres til bankens autorisationsmiljø (SCA-tilgang), og hvordan kundens identitet bekræftes (autentifikationsmekanisme). Omdirigering fra én app til en anden er ikke i sig selv en metode til autentifikation.

**Identificerede fund**

| Undersøgt egenskab | Resultat | Dokumentationsgrundlag |
|---|---|---|
| SCA-tilgang | Redirect-baseret (kunden omdirigeres til banken). | DB10, SK01 |
| Autorisationsprotokol | OpenID Connect Hybrid Flow baseret på OAuth 2.0 Authorization Code Flow. | DB01, DB09, DB10, DB12 |
| Autentifikationsmekanisme ved browserbaseret redirect | MitID. | SK01 |
| App-to-app-omdirigering | Mobilbanken (Mobile Bank 3.0), når appen er installeret på den enhed, hvor autentifikationen initieres. | DB10, SK01 |
| Autentifikation i mobilbanken | Ikke eksplicit specificeret. | DB10, SK01 |
| Direkte app-switching fra TPP til MitID-appen | Ikke eksplicit dokumenteret. | – |
| Embedded og decoupled SCA | Autentifikation i TPP'ens grænseflade eller via en særskilt kanal uden direkte omdirigering er ikke identificeret. | – |

**Dokumentationsuddrag**

Uddrag 1 – Redirect-baseret autorisation (DB10, [4] TPP initiates PSU authorization):

> TPP sends a redirect response to PSU (Http 302). The redirect initialises the customer authorization procedure as described in OpenID Connect Hybrid Flow.

OpenID Connect Hybrid Flow bygger på OAuth 2.0's autorisationskodeforløb. Ved PIS anvendes blandt andet `scope=openid payments` og `response_type=code id_token` (DB09, DB10). Protokollen gør det muligt at returnere en autorisationskode og et ID-token til TPP'en efter kundens autorisation. DB12 præciserer, at responsparametrene returneres i URL'ens fragment frem for query-delen.

Uddrag 2 – Omdirigering til mobilbank (DB10, [4.1] App-to-App redirection):

> Private PSUs - to open Mobile Bank 3.0 use psd2-mb3.danskebank.com

Dokumentationen beskriver et særskilt domæne til åbning af Danske Banks mobilbank. Det fremgår også, at de tilgængelige autentifikationsmetoder afhænger af land, kundetype og miljø (DB10, [5] PSU performs authorization).

Uddrag 3 – MitID og app-to-app-omdirigering (SK01, Authentication flows and SCA – Danske Bank):

> In its open banking interface, Danske Bank uses a redirect-based authentication flow with SCA via MitID if the Danske Mobile Banking app is not installed on the device initiating authentication. If the app is installed, app-to-app redirection is used instead.

| Scenarie | Omdirigering | Autentifikation |
|---|---|---|
| Mobilbanken er ikke installeret | Browserbaseret redirect. | MitID |
| Mobilbanken er installeret | App-to-app-omdirigering til mobilbanken. | Ikke specificeret |

**Sammenfatning**

Danske Bank anvender en redirect-baseret SCA-tilgang med OpenID Connect Hybrid Flow. Ifølge Enable Banking anvendes MitID ved browserbaseret omdirigering, mens kunden omdirigeres til mobilbanken, når den er installeret på den enhed, hvor autentifikationen initieres. Den konkrete autentifikationsmekanisme i mobilbanken og direkte app-switching fra TPP til MitID-appen er ikke eksplicit dokumenteret (Danske Bank, u.å.-a, u.å.-e, u.å.-f, u.å.-g; Enable Banking, u.å.).

### 3.5 Respons- og statushåndtering

#### 3.5.1 Betalingsstatus

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| DB01 | Payment Initiation – PSD2 | Danske Bank, u.å.-g |
| DB02 | Payment Initiation – PSD2 v4.0.1 | Danske Bank, u.å.-h |
| DB05 | Events – PSD2 | Danske Bank, u.å.-c |
| DB06 | Events – PSD2 v4.0.1 | Danske Bank, u.å.-d |
| SK06 | Payment Initiation API Profile v4.0.1 | Open Banking Limited, u.å. |
| SK07 | External Code Sets (3Q2025, version 2) | Open Banking Limited, 2025 |

**Identificerede fund**

| Undersøgt egenskab | Resultat | Dokumentationsgrundlag |
|---|---|---|
| Statuskommunikation | Status returneres ved oprettelse (HTTP 201) og kan indhentes via en separat GET-operation (HTTP 200). | DB01, DB02, jf. afsnit 3.1.2 |
| Betalingsstatus | RCVD, ACSP, ACSC, ACCC og RJCT er deklareret. | DB02, `OBWriteDomesticResponse5` |
| Bankspecifik statusbetydning | ACSC bekræfter accepteret betalingsinitiering, men garanterer ikke betalingens udførelse. | DB02, `OBWriteDomesticResponse5` |
| Produktspecifik begrænsning | ACCC er kun tilgængelig ved SEPA Instant i Finland og Irland. | DB02, `OBWriteDomesticResponse5` |
| Samtykkestatus | AWAU, RJCT, AUTH og COND i en separat statusmodel. | DB02, `OBWriteDomesticConsentResponse5` |
| Hændelsesbaseret kommunikation | Event polling understøttes generelt, men konkrete eventtyper for ændringer i betalingsstatus er ikke identificeret. | DB05, DB06 |

**Dokumentationsuddrag**

Uddrag 1 – Betalingsstatus og kodernes betydning (DB02, `components.schemas.OBWriteDomesticResponse5.properties.Data.properties.Status`):

```json
"enum": [
  "RCVD",
  "ACSP",
  "ACSC",
  "ACCC",
  "RJCT"
]
```

| Statuskode | Betydning ifølge det eksterne kodesæt (SK07) |
|---|---|
| RCVD | Betalingsinstruktionen er modtaget. |
| ACSP | Betalingsinstruktionen er accepteret til udførelse. |
| ACSC | Afviklingen er gennemført. |
| ACCC | Afviklingen på modtagerens konto er gennemført. |
| RJCT | Betalingsinstruktionen er afvist. |

De generelle definitioner er baseret på `ExternalPaymentTransactionStatus1Code`. De dokumenterer ikke automatisk Danske Banks egen anvendelse af koderne, og versionen af kodesættet, som banken anvender, er ikke fastslået (Open Banking Limited, 2025).

Uddrag 2 – Bankspecifik betydning af ACSC og ACCC (DB02, samme felts `description`):

> Danske Bank: Status ACSC (AcceptedSettlementCompleted) means the payment initiation is completed and that Danske Bank has accepted the payment initiation request.

> It does not necessarily mean that the payment order has or will be executed, nor that the funds will be received by the beneficiary.

Danske Bank præciserer altså, at ACSC bekræfter gennemført og accepteret betalingsinitiering – ikke, at pengene er overført eller modtaget. Dette afviger fra kodesættets generelle definition af ACSC som gennemført afvikling.

> Status ACCC (AcceptedCreditSettlementCompleted) is available only for payments initiated via SEPA Instant (FI and IE).

ACCC indgår derfor ikke i det undersøgte danske betalingsscenarie. De øvrige fire statuskoders konkrete anvendelse ved danske straksbetalinger er ikke verificeret.

Uddrag 3 – Status for betalingssamtykke (DB02, `components.schemas.OBWriteDomesticConsentResponse5.properties.Data.properties.Status`; SK06, Payment Initiation API Profile):

| Statuskode | Betydning |
|---|---|
| AWAU | Samtykket afventer godkendelse. |
| RJCT | Samtykket er afvist. |
| AUTH | Samtykket er godkendt. |
| COND | Samtykket er anvendt. |

Ifølge feltbeskrivelsen i DB02 udløber AWAU efter ca. 24 timer fra samtykkets oprettelse. AUTH udløber ca. 15 minutter efter godkendelsen, dog senest 24 timer efter oprettelsen. Status opdateres ikke ved udløb, og statusværdien kan derfor ikke alene bruges til at afgøre, om samtykket stadig er gyldigt.

Uddrag 4 – Statuskommunikation (DB01, DB02, DB05, DB06):

Betalingsstatus returneres ved `POST /domestic-payments` og kan efterfølgende indhentes gennem `GET /domestic-payments/{DomesticPaymentId}`. Status for samtykket indhentes tilsvarende gennem `GET /domestic-payment-consents/{ConsentId}` (jf. afsnit 3.1.2).

Begge responsmodeller indeholder de obligatoriske felter `Status` og `StatusUpdateDateTime` samt valgfrie felter som `StatusReason`, `ExpectedExecutionDateTime` og `ExpectedSettlementDateTime`. De forventede tidspunkter er ikke en bekræftelse af, at betalingen er gennemført.

DB05 (API Overview) og DB06 (`paths./events.post`, `components.schemas.OBEventPolling1` og `OBEventPollingResponse1`) beskriver desuden indhentning af hændelsesnotifikationer gennem polling, dvs. at TPP'en spørger efter nye hændelser. API'et nævner konto- og betalingsaktiviteter generelt, men de konkrete eventtyper ved ændringer i betalingsstatus fremgår ikke. Autorisationseksemplet i DB05 anvender scopet `accounts`. Derfor kan hændelsesbaseret betalingsstatus ikke fastslås for scenariet.

SK06 beskriver standardens statusovergange. En fuldstændig beskrivelse af Danske Banks egne statusovergange er ikke identificeret.

**Sammenfatning**

Danske Bank returnerer betalingsstatus ved oprettelse af betaling og understøtter efterfølgende statusforespørgsler via GET. RCVD, ACSP, ACSC og RJCT indgår i den generelle model uden den landespecifikke begrænsning, der gælder for ACCC. Der er desuden en separat statusmodel for betalingssamtykker.

Det vigtigste fund er, at ACSC ikke garanterer, at pengene er overført til modtageren. Konkret anvendelse af hændelsesnotifikationer til betalingsstatus er ikke dokumenteret for scenariet (Danske Bank, u.å.-c, u.å.-d, u.å.-g, u.å.-h).

#### 3.5.2 Fejlhåndtering

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| DB02 | Payment Initiation – PSD2 v4.0.1 | Danske Bank, u.å.-h |
| DB10 | API Authorization | Danske Bank, u.å.-a |
| DB12 | Known issues | Danske Bank, u.å.-e |
| DB14 | Consent Journey – Error Codes | Danske Bank, u.å.-b |

**Identificerede fund**

Der skelnes mellem fejl ved API-forespørgsler, fejl under kundens autorisation og årsager til, at en betaling afvises.

| Undersøgt egenskab | Resultat | Dokumentationsgrundlag |
|---|---|---|
| HTTP-fejl | Standardiserede HTTP-statuskoder og strukturerede fejlresponser ved udvalgte fejl. | DB02 |
| Maskinlæsbare fejlkoder | Obligatorisk firetegns-fejlkode, når den strukturerede fejlmodel anvendes. | DB02, `OBError1` |
| Supplerende fejlinformation | Valgfri fejlbeskrivelse, feltreference og link til yderligere information. | DB02, `OBError1` |
| Fejlkorrelation | Korrelations-ID og valgfri fejlreference til sporing. | DB02 |
| Særlige HTTP-fejl | 422 ved duplikat af idempotency key; 429 med `Retry-After` ved for mange forespørgsler. | DB02 |
| Autorisationsfejl | OAuth-fejl med `error` og `error_description`; flere forskellige årsager deler samme fejlkode. | DB14 |
| Årsag til betalingsafvisning | Valgfri statusårsagskode og beskrivelse. | DB02, `OBStatusReason` |
| Anbefalet handling | Maskinlæsbar ventetid ved 429; ingen identificeret generel maskinlæsbar klassifikation af anbefalede handlinger. | DB02, DB12, DB14 |

**Dokumentationsuddrag**

Uddrag 1 – HTTP-fejl og fejlstruktur (DB02, `paths`, Domestic Payments; `components.responses`; `components.schemas.OBErrorResponse1`, `OBError1` og `OBExternalStatusReason1Code`):

| Struktureret fejlmodel deklareret | Ingen responsmodel deklareret |
|---|---|
| 400, 403, 409, 422, 500, 503 | 401, 405, 406, 415, 429 |

Oversigten omfatter de fire centrale POST- og GET-operationer for samtykke og betaling samlet; ikke alle koder er deklareret for alle operationer. HTTP 409 er kun deklareret for POST af betaling, mens 415 og 422 er deklareret for begge POST-operationer. At en responsmodel ikke er deklareret, betyder ikke nødvendigvis, at banken ikke returnerer fejlinformation.

`OBErrorResponse1` kræver en liste med mindst ét fejlobjekt af typen `OBError1` og kan indeholde en særskilt fejlreference (`Id`).

| Felt i `OBError1` | Obligatorisk | Funktion |
|---|---|---|
| `ErrorCode` | Ja | Maskinlæsbar fejlkode på fire tegn. |
| `Message` | Nej | Fejlbeskrivelse. |
| `Path` | Nej | Reference til det relevante felt i forespørgslen. |
| `Url` | Nej | Link til yderligere information eller hjælp. |

Fejlkoderne henviser til `OBExternalStatusReason1Code` i Open Banking UK's eksterne kodesæt. De konkrete fejlkoder, som Danske Bank anvender, fremgår ikke af en enum i API-specifikationen. Indholdet af den valgfrie tekstbaserede fejlbeskrivelse er heller ikke standardiseret.

Uddrag 2 – Fejlkorrelation, gentagelser og afvisningsårsager (DB02, `components.responses`; `components.schemas.OBStatusReason`):

- `x-fapi-interaction-id` er obligatorisk i de deklarerede HTTP-fejlresponser og gør det muligt at spore API-interaktioner.
- HTTP 422 beskrives som en fejl ved duplikat af en idempotency key (en nøgle, der anvendes til at undgå gentagen behandling af samme forespørgsel).
- Ved HTTP 429 returneres den obligatoriske header `Retry-After`, der angiver ventetid i sekunder inden en ny forespørgsel (`components.responses.429Error.headers.Retry-After`).

Samtykke- og betalingsresponser indeholder desuden det valgfrie array `StatusReason`. Dets objekter kan indeholde `StatusReasonCode` (1–4 tegn), `StatusReasonDescription` og `Path`, som alle er valgfrie. Dette er statusinformation om ressourcen og ikke nødvendigvis en fejl ved API-forespørgslen. En konkret afvisningsårsag er dermed ikke garanteret.

Uddrag 3 – Kundeautorisationsfejl (DB14, fanebladet PSU authentication):

| `error` | Eksempler på `error_description` |
|---|---|
| `access_denied` | Account or Mandate is not valid for requested service |
| `access_denied` | Authorization failed |
| `access_denied` | PSU cancelled |
| `access_denied` | PSU cancelled. Invalid logon credentials. |
| `access_denied` | PSU cancelled. Request timed out. |
| `temporarily_unavailable` | PSU cancelled. Internal technical error. |

DB14 beskriver seks situationer med `access_denied`, hvoraf én vedrører erhvervskunders brug af forkert autorisationskanal og derfor er udeladt fra tabellen. De øvrige er ikke afgrænset til en bestemt kundetype i dokumentationen.

Flere forskellige fejlårsager har dermed samme maskinlæsbare OAuth-fejlkode og adskilles ved en tekstbeskrivelse. Det fremgår ikke, om tekstbeskrivelserne udgør et stabilt værdisæt til automatiseret fejlhåndtering. Der er heller ikke identificeret et særskilt felt, der angiver, om fejlmeddelelsen allerede er vist for kunden. Kolonnen `Situations in which used` i DB14 er dokumentation af fejlårsagen, ikke et felt i selve fejlresponsen.

Uddrag 4 – Konkrete samtykke- og integrationsfejl (DB14, fanebladet Consent Journey; DB12, Known issues; DB10, tokenhåndtering):

DB14 beskriver bl.a. ugyldige betalingsoplysninger og manglende signatur (HTTP 400), at samtykket ikke tilhører TPP'en (403) og for hyppige forespørgsler (429). Det er eksempler på dokumenterede fejlårsager, ikke en liste over stabile maskinlæsbare fejlkoder.

DB12 beskriver desuden, at forkert HTTP-metode ved token-endpointet kan give 400 frem for 405, at `Forbidden AC` betyder, at et forkert access token anvendes i forløbet, samt at `Intent ID is present` skyldes brug af et Authorization Code-token, hvor et Client Credentials-token forventes. DB10 viser en særskilt 401-fejlstruktur ved tokenhåndtering (`httpCode`, `httpMessage` og `moreInformation`), men dokumenterer ikke, at den samme struktur anvendes ved PIS-autorisation.

**Uoverensstemmelse mellem dokumentationskilder**

DB14 beskriver HTTP 404 med fejlårsagen:

> No resources match requested URI.

Dette er dokumenteret for `GET /domestic-payment-consents/{ConsentId}` og `GET /domestic-payment-consents/{ConsentId}/funds-confirmation`, selvom HTTP 404 ikke er deklareret for nogen af operationerne i DB02. DB14 angiver ikke en API-version, så årsagen til forskellen kan ikke fastslås.

**Sammenfatning**

Danske Bank understøtter strukturerede HTTP-fejlresponser med maskinlæsbare fejlkoder, supplerende fejlinformation og korrelations-ID. Ved kundeautorisation kan forskellige fejlårsager dele samme OAuth-fejlkode og kun adskilles gennem tekstbeskrivelser. En afvisningsårsag kan returneres i `StatusReason`, men er ikke garanteret.

Der er identificeret maskinlæsbar ventetid ved HTTP 429, men ingen generel maskinlæsbar klassifikation af anbefalede handlinger. Fejlhåndteringen er dokumenteret gennem specifikationer og teknisk dokumentation, ikke praktiske tests (Danske Bank, u.å.-a, u.å.-b, u.å.-e, u.å.-h).

## 4. Dokumentationsmæssige begrænsninger

Kortlægningen bygger på Danske Banks API-specifikationer og tekniske dokumentation, suppleret af ekstern dokumentation og interviewbaseret empiri.

### 4.1 API-specifikationer og teknisk webdokumentation

API-specifikationerne beskriver de tekniske egenskaber og krav, men giver ikke nødvendigvis et fuldstændigt billede af API'ernes adfærd i praksis. Der skelnes derfor mellem generelle egenskaber i specifikationen og egenskaber, der er dokumenteret for det konkrete betalingsprodukt.

Uoverensstemmelser mellem kilderne er beskrevet under de relevante kriterier.

### 4.2 Supplerende teknisk dokumentation og integrationstests

Open Banking UK-standardens dokumentation og eksterne kodesæt bruges til at forstå Danske Banks API-design og betalingsforløb. Da den bagvedliggende standardversion ikke er fastslået, kan standardens beskrevne egenskaber ikke uden videre overføres til bankens konkrete implementering.

Enable Bankings dokumentation supplerer beskrivelsen af autentifikationsforløbet. Der er ikke gennemført selvstændige integrationstests, og kortlægningen verificerer derfor ikke den faktiske adfærd i produktionsmiljøet.

### 4.3 Interviewbaseret empiri og analytisk fortolkning

Interviewet bidrager med praktiske integrationserfaringer. Da casevirksomheden integrerer gennem en ekstern integrationsudbyder, kan interviewet ikke alene anvendes til at fastslå Danske Banks konkrete API-adfærd.

Hvor en egenskab ikke er direkte dokumenteret, sammenholdes relevante kilder, og fundet markeres som analytisk udledt, eksempelvis kontovalgets placering og antallet af SCA-forløb.

### 4.4 Kortlægningens aktualitet

Kortlægningen er afgrænset til de versioner og den dokumentation, der var tilgængelig på undersøgelsestidspunktet, som angivet i kildeoversigten og litteraturlisten. API'er og tilhørende dokumentation kan ændres efterfølgende.

## Litteraturliste

Danske Bank. (u.å.-a). *API Authorization*. Hentet 1. december 2026, fra https://developers.danskebank.com/regulatory-apis/api-authorization

Danske Bank. (u.å.-b). *Consent Journey – Error Codes* [Excel-dokumentation]. Hentet 15. december 2026, fra https://developers.danskebank.com/content/files/Consent_Journey_-_Error_Codes.xlsx

Danske Bank. (u.å.-c). *Events – PSD2*. Hentet 27. november 2026, fra https://developers.danskebank.com/regulatory-apis/events---psd2?environment=PROD

Danske Bank. (u.å.-d). *Events – PSD2 – API Reference (Version 4.0.1)* [OpenAPI-specifikation]. Hentet 27. november 2026, fra https://developers.danskebank.com/regulatory-apis/events---psd2/reference?environment=PROD

Danske Bank. (u.å.-e). *Known issues*. Hentet 15. december 2026, fra https://developers.danskebank.com/regulatory-apis/known-issues

Danske Bank. (u.å.-f). *Open Id Configuration*. Hentet 15. december 2026, fra https://developers.danskebank.com/regulatory-apis/open-id-configuration

Danske Bank. (u.å.-g). *Payment Initiation – PSD2*. Hentet 27. november 2026, fra https://developers.danskebank.com/regulatory-apis/payment-initiation---psd2?environment=PROD

Danske Bank. (u.å.-h). *Payment Initiation – PSD2 – API Reference (Version 4.0.1)* [OpenAPI-specifikation]. Hentet 28. november 2026, fra https://developers.danskebank.com/regulatory-apis/payment-initiation---psd2/reference?environment=PROD

Danske Bank. (u.å.-i). *Regulatory APIs*. Hentet 25. november 2026, fra https://developers.danskebank.com/regulatory-apis

Danske Bank. (2026, 25. november). *Payment Initiation Details*. Hentet 15. december 2026, fra https://developers.danskebank.com/regulatory-apis/instruction-details#denmark

Enable Banking. (u.å.). *Open Banking Specifics in Denmark*. Hentet 29. oktober 2026, fra https://enablebanking.com/docs/markets/dk/#specifics-per-aspsp

Open Banking Limited. (u.å.). *Payment Initiation API Profile (Version 4.0.1)*. Hentet 15. december 2026, fra https://openbankinguk.github.io/read-write-api-site3/v4.0.1/profiles/payment-initiation-api-profile.html

Open Banking Limited. (2025). *External Code Sets* (3Q2025, version 2) [JSON-datafil]. GitHub. https://github.com/OpenBankingUK/External_Internal_CodeSets/blob/main/3Q2025_externalcodesets_v2.json
