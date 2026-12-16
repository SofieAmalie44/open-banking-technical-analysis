# Bilag 4.2.4: Teknisk kortlægning af Nordeas Open Banking-API

## 1. Formål og afgrænsning

Bilaget viser, hvordan en privatkunde kan betale en forhandler med en indenlandsk straksbetaling i danske kroner via Nordeas Open Banking-API. Betalingen går fra konto til konto (A2A). Resultaterne indgår i sammenligningsmatrixen i hovedopgavens afsnit 4.2.

Udgangspunktet er, at tredjepartsudbyderen (TPP'en) hverken kender kundens kontonummer eller har kundens samtykke til at hente kontooplysninger. Kunden indtaster ikke selv sit kontonummer. Det er derfor afgørende at undersøge, hvornår kunden kan vælge den konto, pengene skal trækkes fra.

Kortlægningen følger betalingen fra TPP'ens første anmodning til banken, til TPP'en kan hente betalingsstatus og oplysninger om eventuelle fejl. Den omfatter betalingsinitiering (PIS) og stærk kundeautentifikation (SCA). Kontooplysningstjenesten (AIS) og øvrige API'er inddrages, hvor de har direkte betydning for betalingsforløbet.

Undersøgelsen tager udgangspunkt i Nordeas Personal Compliance API'er. Både Single SCA og 2SCA inddrages med henblik på at undersøge, hvordan de to betalingsforløb håndterer debitoroplysninger, kontovalg og betalingsgodkendelse under undersøgelsens forudsætninger.

Business-, Corporate- og Premium-API'er, undtagelser fra SCA samt bankens interne betalingsbehandling, clearing og afvikling ligger uden for undersøgelsens primære afgrænsning.

Kortlægningen bygger på analyse af API-specifikationer, teknisk dokumentation og supplerende kildemateriale.

## 2. Kildeoversigt

Kildeoversigten følger de ti kriterier i sammenligningsmatrixen. Hver kilde har et fast ID, så læseren kan finde den specifikation eller vejledning, som et fund bygger på. Betaleren er privatkunde. Derfor tager kortlægningen udgangspunkt i Nordeas *Personal Compliance*, selvom modtageren er en forhandler.

### 2.1 API-specifikationer

Nordeas to betalingsforløb undersøges hver for sig. Single SCA tager udgangspunkt i ND18 og 2SCA i ND28. ND19 bruges til at afklare forskelle mellem version 5 og 6. Krav fra de to versioner holdes adskilt.

| Kilde-ID | Kilde | API-version | Format | Anvendelse | APA-henvisning |
|---|---|---|---|---|---|
| ND18 | [Single SCA Payments API](sources/api-specifications/psd2_compliance_personal_payments_single-sca-payment-service-v4-swagger.yaml) | 4.0 | OpenAPI 3.0.1 | Betalingsanmodning, godkendelse, status og fejl ved Single SCA. | Nordea, u.å.-p |
| ND28 | [Payments API](sources/api-specifications/psd2_compliance_personal_payments_payments-api-personal-v6-swagger.yaml) | 6.0 | OpenAPI 3.0.1 | Betalingsanmodning, godkendelse, status og fejl i 2SCA-forløbet. | Nordea, u.å.-l |
| ND19 | [Payments API](sources/api-specifications/psd2_compliance_personal_payments_payments-api-common-v5-swagger.yaml) | 5.0 | OpenAPI 3.0.1 | Sammenligning med den tidligere betalingsmodel og dens generelle endpoint. | Nordea, u.å.-k |
| ND20 | [Payments Account API](sources/api-specifications/psd2_compliance_personal_payments_pis-accounts-v5-swagger.yaml) | 5.0 | OpenAPI 3.0.1 | Hentning af konti, der kan bruges til en betaling, via `GET /v5/payments/accounts`. | Nordea, u.å.-i |
| ND21 | [Authorization API](sources/api-specifications/psd2_compliance_personal_authorization_auth-v5-swagger.yaml) | 5.0 | OpenAPI 3.0.1 | Autorisation af adgang, valg af konti og udstedelse af adgangstokens. | Nordea, u.å.-d |
| ND22 | [Accounts API](sources/api-specifications/psd2_compliance_personal_accounts_ais-v5-swagger.yaml) | 5.0 | OpenAPI 3.0.1 | Hentning af konti via AIS. | Nordea, u.å.-b |
| ND23 | [Dynamic Sandbox Accounts API](sources/api-specifications/psd2_compliance_personal_dynamic-sandbox_dynamic-ais-v5-swagger.yaml) | 5.0 | Swagger 2.0 | Supplerende eksempler fra testmiljøet. | Nordea, u.å.-g |

Versionsnumrene følger feltet `info.version` i de downloadede YAML-filer. Formatet fremgår af `openapi` eller `swagger`. ND23 beskriver et testmiljø og kan ikke alene dokumentere, hvordan banken behandler en betaling i drift.

### 2.2 Teknisk webdokumentation

Vejledningerne bruges til at undersøge, hvordan kunden og tredjepartsudbyderen (TPP'en) gennemfører betalingen. De kan være opdateret siden udgivelsen af de undersøgte API-specifikationer. Eventuelle forskelle beskrives under det relevante kriterium.

| Kilde-ID | Kilde | Anvendelse | APA-henvisning |
|---|---|---|---|
| ND02 | [Personal – Overview](https://documentation.nordeaopenbanking.com/compliance/personal/overview) | Afgrænsning til privatkunders konti under Compliance. | Nordea, u.å.-o |
| ND04 | [Payments API Single SCA](https://documentation.nordeaopenbanking.com/compliance/personal/payments/pis-sca-v2) | Danske eksempler på betalingsinitiering og status ved Single SCA. | Nordea, u.å.-n |
| ND05 | [Payments API 2SCA](https://documentation.nordeaopenbanking.com/compliance/personal/payments/pis-common) | Godkendelse og statusopfølgning ved 2SCA. | Nordea, u.å.-m |
| ND06 | [Domestic transfer](https://documentation.nordeaopenbanking.com/compliance/personal/payments/pis-common/pis-domestic) | Danske kontooverførsler i DKK og vilkår for Express. | Nordea, u.å.-e |
| ND07 | [Payments Account API](https://documentation.nordeaopenbanking.com/compliance/personal/payments/pis-accounts) | Adgang til betalingskonti med rettigheden `PAYMENTS_MULTIPLE`. | Nordea, u.å.-j |
| ND08 | [Access Authorization API v5](https://documentation.nordeaopenbanking.com/compliance/personal/authorization/authorization-v5) | Adgang til betalingstjenesten og kundens valg af konti. | Nordea, u.å.-a |
| ND09 | [Accounts API v5](https://documentation.nordeaopenbanking.com/compliance/personal/accounts/accounts-v5) | Adgang til kontooplysninger gennem AIS. | Nordea, u.å.-c |
| ND10 | [Dynamic Accounts API v5](https://documentation.nordeaopenbanking.com/compliance/personal/accounts/dynamic-accounts-v5) | Oprettelse og brug af testkonti i Nordeas sandbox. | Nordea, u.å.-f |
| ND31 | [How to handle confirming/signing multiple payments using redirect?](https://helpcentre.nordeaopenbanking.com/hc/en-us/articles/360014725519-How-to-handle-confirming-signing-multiple-payments-using-redirect) | Supplerende beskrivelse af omdirigering ved samlet signering. | Nordea, u.å.-h |

ND31 omhandler samlet godkendelse af flere betalinger. Oplysninger herfra anvendes kun til den enkeltstående betaling, hvor dokumentationen for det undersøgte forløb også understøtter dem.

### 2.3 Supplerende dokumentation

| Kilde-ID | Kilde | Anvendelse | APA-henvisning |
|---|---|---|---|
| SK05 | [A study on the application and impact of Directive (EU) 2015/2366 on Payment Services (PSD2)](https://doi.org/10.2874/996945) | Undersøgelsens klassificering af Nordeas API-standard i Danmark, s. 151. | Bosch Chen et al., 2023, s. 151 |
| SK06 | [What are the recent updates to the PIS authentication flow for Nordea banks?](https://support.token.io/hc/en-us/articles/31681212273817-What-are-the-recent-updates-to-the-PIS-authentication-flow-for-Nordea-banks) | Eksempel på, hvordan en ekstern udbyder håndterer kontovalg i sin Nordea-integration. | Token.io, 2024 |

SK05 er udarbejdet for Europa-Kommissionen. SK06 beskriver én udbyders løsning og anvendes ikke til at fastslå generelle krav i Nordeas API'er.

| Kilde-ID | Kilde | Kildetype | Version | Relevans for undersøgelsen | APA-henvisning |
| --- | --- | --- | --- | --- | --- |
| IE01 | CTO-interview | Kvalitativt interview | - | Praktiske integrationserfaringer og variationer i betalingsforløb. | Bilag 1 |

Interviewbaseret empiri anvendes i anonymiseret form i den tekniske kortlægning. Af hensyn til fortrolighed offentliggøres hverken interviewmaterialet, interviewpersonernes identitet eller casevirksomhedens navn i GitHub-repositoriet. Henvisninger til IE01 refererer til interviewbilaget i hovedopgaven.


## 3. Teknisk kortlægning

Den tekniske kortlægning følger de fem kategorier og ti kriterier i sammenligningsmatrixen i hovedopgavens afsnit 4.2.

Nordeas to betalingsforløb, Single SCA og 2SCA, undersøges særskilt, hvor forskelle i deres tekniske implementering har betydning for det undersøgte betalingsscenarie. For hvert kriterium fremgår de identificerede fund, deres dokumentationsgrundlag og eventuelle analytiske fortolkninger.

### 3.1 API-design

#### 3.1.1 API-standard

**Dokumentationsgrundlag**

| Kilde-ID | Kilde | APA-henvisning |
|---|---|---|
| ND18 | Single SCA Payments API v4.0 | Nordea, u.å.-p |
| ND28 | Payments API v6.0 | Nordea, u.å.-l |
| SK05 | A study on the application and impact of Directive (EU) 2015/2366 on Payment Services (PSD2) | Bosch Chen et al., 2023, s. 151 |

**Identificerede fund**

| Undersøgt egenskab | Single SCA | 2SCA | Kilde-ID |
|---|---|---|---|
| API-standard | Proprietær ifølge SK05 | Proprietær ifølge SK05 | SK05 |
| API-navn | Single SCA Payments API | Payments API | ND18, ND28 |
| API-version | 4.0 | 6.0 | ND18, ND28 |
| Specifikationsformat | OpenAPI 3.0.1 | OpenAPI 3.0.1 | ND18, ND28 |
| Filformat | YAML | YAML | ND18, ND28 |

**Dokumentationsuddrag**

**Uddrag 1 – Klassificering af API-standard**

SK05, s. 151.

> In Denmark, Danske Bank uses the UK Open Banking API standards, Nordea use their proprietary API standard, and most other Danish banks rely on the Berlin Group’s NextGenPSD2 API standards.

Undersøgelsen, der er udarbejdet for Europa-Kommissionen, klassificerer Nordea som anvender af en bankspecifik (proprietær) API-standard på det danske marked.

**Uddrag 2 – API-versioner og specifikationsformat**

ND18 og ND28, `openapi`, `info.title` og `info.version`.

| Felt | ND18 | ND28 |
|---|---|---|
| `openapi` | `3.0.1` | `3.0.1` |
| `info.title` | `Single SCA Payments API` | `Payments API` |
| `info.version` | `4.0` | `6.0` |

OpenAPI angiver det format, som Nordea anvender til at beskrive sine API'er. Den bagvedliggende API-standard fremgår ikke eksplicit af de to undersøgte specifikationer.

**Sammenfatning**

Nordea klassificeres som anvender af en proprietær API-standard i en undersøgelse udarbejdet for Europa-Kommissionen i 2023. De undersøgte betalings-API'er, Single SCA Payments API v4.0 og Payments API v6.0, er begge beskrevet i OpenAPI 3.0.1 (Bosch Chen et al., 2023, s. 151; Nordea, u.å.-l, u.å.-p).

**Dokumentationsmæssige forbehold**

Klassificeringen i SK05 vedrører Nordea på bankniveau og er fra 2023. Det kan derfor ikke på baggrund af undersøgelsen alene fastslås, om klassificeringen fortsat er gældende for de konkrete API-versioner, der undersøges i 2026.

Fraværet af en eksplicit standardangivelse i ND18 og ND28 er heller ikke i sig selv tilstrækkeligt til at fastslå, hvilken API-standard implementeringerne bygger på.