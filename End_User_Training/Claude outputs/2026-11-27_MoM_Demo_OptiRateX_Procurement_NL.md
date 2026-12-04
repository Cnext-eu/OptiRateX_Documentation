# Verslag – Demo OptiRateX voor Procurement

| | |
|---|---|
| **Datum** | Vrijdag 27 november 2026, 09:01 – 11:34 (ca. 2u30) |
| **Locatie** | Manuport Logistics, Conf. Room Rooftop 182 – Antwerpen (+ Teams) |
| **Doel** | OptiRateX demonstreren aan Procurement en feedback verzamelen voor de uitrol |
| **Opname** | Teams-opname & transcript (Optirate Demo-20261127_100156) |
| **Verslag** | Patrick Hoornaert (CNEXT) |

---

## 1. Deelnemers

- Wouter Keyzer
- Frederick Vanloon
- Wolf Verhulst
- Patrick Hoornaert
- Daan Borghijs
- Viktor De Witte
- Olivier Verschuren

*Opmerking: Ronnie kreeg de demo al eerder apart.*

---

## 2. Toegang & datascope

### Bespreking
- Data en functies in OptiRateX zijn momenteel afgeschermd per gebruiker/rol (en per land). De aanpak is eerst alles afschermen en daarna waar nodig stapsgewijs openzetten.
- Er wordt sinds maart rate-data opgeladen; de standaardisatie van die data is tijdens de zomer gestart. De data van maart–mei is van mindere kwaliteit.

### Beslissingen
- De aanpak "eerst afschermen, dan openzetten" wordt behouden voor data en functies.

---

## 3. Buy Rate Lookup & zoeken

### Bespreking
- Rate Lookup en Shopping Basket moeten nog gemapt worden naar LQS.
- Tender en Named Account zitten nu samen in de zoekfunctie.
- Road heeft andere drivers dan barge en rail.
- De benaming "FCL" is niet goed gekozen. Voorstel: een extra veld *FCL / LCL / Project Cargo*, en de getoonde services op basis van dat veld beperken.
- De drivers bepalen of data gevonden wordt of niet. Als een waarde niet in de rate staat, wordt de rate niet gevonden.
- Tender-vrije tarieven = FAK.
- IMO wordt per rederij anders behandeld. Soft IMO is niet relevant in de pricingfase. IMO zoals nu geïmplementeerd is een eerste voorstel; voor BIG nog niet relevant. Eigenlijk zou het een eenvoudige Ja/Nee moeten zijn.
- Een directe Ja/Nee werkt voor FAK, maar niet voor de andere ratetypes. Als een driver nul/leeg is, moet er een waarschuwing getoond worden; dat is belangrijk om tarieven te kunnen vergelijken.
- Wouter merkte op dat het contractnummer niet in het resultaat staat; dat zou erbij moeten staan.
- Voor BIG: vraag op welk moment de filing binnenkomt – die zou uit de offertes van de rederij moeten komen.
- De vergelijking is gesorteerd op totaalprijs; verplichte surcharges zitten in de totaalprijs.
- On-carriage werd besproken. Het probleem bij Grimaldi was een bug.
- Vraag naar een extra laag boven de resultaten om de leg te kiezen: door-to-door / port-to-port (incl. ICD origin/destination), zodat bv. een ocean-zoekopdracht naar Charleston geen on-carriage teruggeeft.
- Pre-carriage en on-carriage zijn beschikbaar voor tenders.

### Acties
- Veld "cargotype" (FCL / LCL / Project Cargo) toevoegen en services daarop beperken.
- Waarschuwing tonen wanneer een driver nul/leeg is.
- Contractnummer tonen in de zoekresultaten.
- Grimaldi on-carriage bug oplossen.
- Een laag voor leg-selectie (door-to-door / port-to-port) bovenop de zoekfunctie onderzoeken.

---

## 4. Shopping Basket & CPQ

### Bespreking
- In de Shopping Basket kunnen verschillende surcharges als opties geselecteerd worden.
- Een vergelijking van bv. Antwerpen → Dalton met Antwerpen → Charleston (met on-carriage) is nu al mogelijk in de Shopping Basket.
- Zodra CPQ er is, wordt de Shopping Basket overbodig. Operationele gebruikers krijgen geen toegang tot CPQ; zij halen de offerte op (via offertenummer) en zien de onderliggende aankooptarieven.
- Sales wil een melding wanneer een offerte gebaseerd is op een tarief dat intussen gewijzigd of vervallen is, of wanneer er een goedkoper tarief beschikbaar is (CPQ dat naar goedkopere tarieven kijkt).

### Beslissingen
- De Shopping Basket wordt verborgen zodra CPQ live gaat. Dat is een argument om features te kunnen togglen.

### Acties
- Feature toggling voorzien zodat de Shopping Basket uitgeschakeld kan worden wanneer CPQ live gaat.

---

## 5. Disputen & historiek

### Bespreking
- Een dispuut moet een melding sturen naar degene die het contract/de rate sheet heeft opgeladen, in plaats van naar een algemene mailbox, zodat disputen in de tool opgelost worden en niet in lange mailthreads.
- Er is een historiekknop nodig die de historiek van het dispuut toont.
- Buy Rate History toont wie een tarief heeft opgeladen/gestandaardiseerd, en het bronbestand kan gedownload worden.

### Acties
- Dispuutmeldingen naar de contract-uploader sturen.
- Historiekknop voor disputen toevoegen.

---

## 6. Spot rates

### Bespreking
- Spot rates worden gecached met een geldigheid van 1 dag, per vesselnummer.
- Veel spot-resultaten hebben identieke tarieven; het heeft geen nut die allemaal te tonen.
- Spot rates worden via API of scraping opgehaald en daarna gecached. De kosten werden besproken (AI-tokenverbruik voor imports en kosten van API/scraping); er is een tokenteller nodig om dit op te volgen.

### Acties
- Identieke spot rates groeperen in de resultaten.
- Tokenteller toevoegen om de AI-kosten op te volgen.
- Vraag aan Wouter: moeten spot rates verborgen worden, en zijn ze al aan Fred getoond?

---

## 7. Services & douane

### Bespreking
- Voor douane is een driver "land" nodig (douanebehoeften zijn per land).
- Douane en gelijkaardige services moeten opgesplitst worden onder Value Added Services, met servicecategorieën.
- Douaneservices importeren via Fast Customs: de douaneservices moeten bestaan, anders crasht de import.
- Het inlezen van klanten is momenteel opgezet voor Ocean.

### Acties
- Driver "land" toevoegen voor douaneservices.
- Services herstructureren in categorieën onder Value Added Services.

---

## 8. Inlezen van tarieven, vervaldata & surcharge-updates (bunker)

### Bespreking
- Er is een overzicht nodig van wat nog goedgekeurd moet worden en van tarieven die binnenkort vervallen.
- FAK-sheets moeten in stukken geknipt worden; surcharges moeten aangepast kunnen worden.
- Ingest- & updateflow: waar komen de sheets binnen voor de Pricing Admin?
- Procurement moet altijd goedkeuren.
- HAPAG-tarieven komen uit LQS; die mee opnemen in de cleanup.
- De rate states werden overlopen.
- Rederijen gebruiken verschillende bunkerformules.
- Huidige workaround: een sheet met een update van €0 / 0% opladen om de vervaldatum aan te passen (verlengt de geldigheid met 3 maanden).
- Fred laadt enkel op wanneer een volledige lijst inclusief bunker wordt doorgestuurd.
- Het "meest vervallen" tarief wordt getoond: bv. een Cosco-tarief geldig tot 30/11 wordt getoond terwijl de tarieven voor december (1/12–31/12) al opgeladen zijn. Bestaande tarieven worden niet overschreven; er worden nieuwe tarieven aangemaakt zodat de historiek bewaard blijft.

### Beslissingen
- Procurement keurt tarieven altijd goed.
- Bestaande tarieven worden niet overschreven; bij het opladen worden nieuwe tarieven aangemaakt om de historiek te bewaren.

### Acties
- Overzicht voorzien van tarieven die op goedkeuring wachten en tarieven die binnenkort vervallen.
- Oplossen welk tarief getoond wordt wanneer er al een nieuwer tarief met een latere geldigheid is opgeladen.
- Een structurele oplossing zoeken voor bunker-/vervaldatum-updates ter vervanging van de workaround met de €0-sheet.
- HAPAG (uit LQS) mee opnemen in de data-cleanup.

---

## 9. Goedkeuring & Smart AI Import

### Bespreking
- Vraag naar "Alles selecteren" bij het goedkeuren van rate sheets.
- Mogelijkheid om een template te kiezen bij het starten van een lege Smart AI Import.
- Een bestand inslepen start de import onmiddellijk.
- Om enkel kolom O in te lezen, is een andere knowledge prompt nodig.
- Surcharges: gebruikers moeten de drivers zelf kunnen aanpassen, met een reviewstap.
- In LQS staan meerdere MSC-entiteiten. De relevante is de entiteit die ons factureert (bv. MSC Geneva); dat is niet degene uit de master catalog. Finance moet dit met AI opvangen.
- Michel wil de surcharges naar Excel kunnen exporteren om te vergelijken.
- Valideren met zowel kleine als grote sheets; er zijn consistentiechecks nodig op aantal lijnen en totalen.

### Acties
- "Alles selecteren" toevoegen bij goedkeuring van rate sheets.
- Templatekeuze toelaten bij een lege Smart AI Import.
- Surcharges exporteren naar Excel om te vergelijken (voor Michel).
- Consistentiechecks toevoegen (aantal lijnen, totalen) en testen met kleine en grote sheets.

---

## 10. Suppliers, tenders & named accounts

### Bespreking
- Named accounts horen bij Procurement; named accounts zijn enkel klanten.
- Tenders horen bij Procurement; als Pricing Admin kan je tenders raadplegen maar niet aanpassen.
- Er is een database van klanten / leveranciers nodig. Varianten van leveranciersnamen kunnen via de vocabulary opgevangen worden.

### Beslissingen
- Tenders en named accounts zijn eigendom van Procurement; Pricing Admin heeft enkel leestoegang tot tenders.

---

## 11. Importconfiguratie & audit

### Bespreking
- "Gebruik als template" is al beschikbaar in Import Configuration; vraag om configuraties te kunnen pinnen met de templatenaam.
- Er zijn zoekknoppen nodig in Import Config en Audit.
- Het nut van Import Config t.o.v. Audit werd in vraag gesteld; Audit Details wordt als niet nuttig beschouwd.
- Een persoon opzoeken in de rate audit werkte niet tijdens de demo (Wouter).
- Suggestie om de rol "Pricing Admin" te hernoemen naar "Pricing Loader".

### Acties
- Importconfiguraties laten pinnen met de templatenaam.
- Zoekfunctie toevoegen in Import Config en Audit.
- Zoeken op persoon in de rate audit oplossen.
- Rolnaam "Pricing Admin" vs. "Pricing Loader" herbekijken.

---

## 12. Validatie & configuratie

### Bespreking
- De configuratie moet naar Procurement.
- Er is een zoekveld nodig in de Vocabulary.
- De totalen op het validatiescherm zijn verwarrend.
- Validatie via steekproeven: op individuele tarieven klikken.
- Log & publish moet door Procurement gebeuren; de pricing import zit bij Procurement.
- Het moet zichtbaar zijn wie welke rol heeft.
- Charge codes werken als een soort vocabulary. Congestion komt drie keer voor in de charge codes.
- Bug: preferences voor tender BIG / Ocean worden niet meegenomen.

### Beslissingen
- Configuratie, pricing import en log & publish zijn eigendom van Procurement.

### Acties
- Zoekveld toevoegen in de Vocabulary.
- De totalen op het validatiescherm verduidelijken.
- Gebruikers per rol tonen.
- Dubbele "congestion" charge codes opkuisen.
- Bug oplossen: preferences niet meegenomen voor tender BIG / Ocean.

---

## 13. Uitrol

### Bespreking
- De prompting moet door de business overgenomen worden. Vorige prompting moet verwijderd worden; enkel de laatste, gespecialiseerde prompting blijft behouden.
- Extra configuratie nodig: welke configuratie nodig is voor de conclusie en het validatieproces, de regels van Procurement, het contractnummer.
- Ook tenders zijn vertraagd.
- Gebruikers moeten bepaalde categorieën kiezen.
- Eerste gebruikers: mensen die veel prijzen binnenkrijgen, bv. Quinten (Inside Sales), Max Van den Bossche, Peter Wuyts. Charges zitten momenteel bij de teams zelf; zodra dit geprompt is, kan dat naar Procurement.
- Sarah (Inside Sales) zou spot rates van carriers kunnen opladen, zodat die voor de hele groep beschikbaar zijn.
- Er moet gedefinieerd worden wie de data "opslorpt" (oplaadt). De gebruikersstructuur is onduidelijk: er zijn verschillende sales-functietitels (inside sales, global sales, accountmanager, sales representative), die naar rollen vertaald moeten worden.
- De uitrol start best klein, met enkele geëngageerde gebruikers, voordat er opgeschaald wordt.

### Beslissingen
- De uitrol start met een kleine groep geëngageerde gebruikers die grote hoeveelheden tarieven ontvangen.

### Acties
- Definiëren welke gebruikers data opladen en de sales-functietitels naar OptiRateX-rollen vertalen.
- Een fictieve bunker-update uitvoeren als test.
- Prompting opkuisen: enkel de laatste gespecialiseerde prompt behouden.
- Patrick bespreekt dit met Stijn.

---

## 14. Actielijst

| # | Actie | Wie | Wanneer |
|---|---|---|---|
| 1 | Openstaande punten bespreken met Stijn | Patrick Hoornaert | TBD |
| 2 | Antwoord: moeten spot rates verborgen worden, en zijn ze al aan Fred getoond? | Wouter Keyzer | TBD |
| 3 | Surcharges exporteren naar Excel om te vergelijken | CNEXT (voor Michel) | TBD |
| 4 | Definiëren wie data oplaadt; sales-functietitels naar rollen vertalen; eerste gebruikers kiezen (bv. Quinten, Max Van den Bossche, Peter Wuyts) | Manuport (Procurement) | TBD |
| 5 | Een fictieve bunker-update uitvoeren als test | TBD | TBD |
| 6 | Prompting opkuisen (enkel laatste gespecialiseerde prompt behouden) | TBD | TBD |
| 7 | Veld cargotype (FCL / LCL / Project Cargo) toevoegen en services beperken | CNEXT | TBD |
| 8 | Waarschuwing wanneer een driver nul/leeg is | CNEXT | TBD |
| 9 | Contractnummer tonen in zoekresultaten | CNEXT | TBD |
| 10 | Grimaldi on-carriage bug oplossen | CNEXT | TBD |
| 11 | Laag voor leg-selectie (door-to-door / port-to-port) onderzoeken | CNEXT | TBD |
| 12 | Feature toggle om de Shopping Basket te verbergen wanneer CPQ live gaat | CNEXT | TBD |
| 13 | Dispuutmelding naar contract-uploader + historiekknop voor disputen | CNEXT | TBD |
| 14 | Identieke spot rates groeperen; AI-tokenteller toevoegen | CNEXT | TBD |
| 15 | Driver "land" voor douane; servicecategorieën onder Value Added Services | CNEXT | TBD |
| 16 | Overzicht van tarieven die op goedkeuring wachten en binnenkort vervallen | CNEXT | TBD |
| 17 | Tonen van vervallen tarief oplossen wanneer een nieuwer tarief is opgeladen; structurele oplossing voor bunker-/vervaldatum-updates | CNEXT | TBD |
| 18 | HAPAG (uit LQS) mee opnemen in de data-cleanup | TBD | TBD |
| 19 | "Alles selecteren" bij goedkeuring; templatekeuze bij lege Smart AI Import | CNEXT | TBD |
| 20 | Consistentiechecks (aantal lijnen, totalen); testen met kleine en grote sheets | CNEXT | TBD |
| 21 | Importconfiguraties pinnen met templatenaam; zoekfunctie in Import Config en Audit | CNEXT | TBD |
| 22 | Zoeken op persoon in de rate audit oplossen | CNEXT | TBD |
| 23 | Rolnaam "Pricing Admin" vs. "Pricing Loader" herbekijken | TBD | TBD |
| 24 | Zoekveld in Vocabulary; totalen bij validatie verduidelijken; gebruikers per rol tonen | CNEXT | TBD |
| 25 | Dubbele "congestion" charge codes opkuisen | TBD | TBD |
| 26 | Bug oplossen: preferences niet meegenomen voor tender BIG / Ocean | CNEXT | TBD |
