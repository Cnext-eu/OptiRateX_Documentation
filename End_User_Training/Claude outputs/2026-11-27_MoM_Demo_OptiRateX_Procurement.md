# Minutes of Meeting – Demo OptiRateX for Procurement

| | |
|---|---|
| **Date** | Friday 27 November 2026, 09:01 – 11:34 (approx. 2h30) |
| **Location** | Manuport Logistics, Conf. Room Rooftop 182 – Antwerp (+ Teams) |
| **Purpose** | Demonstrate OptiRateX to Procurement and collect feedback ahead of deployment |
| **Recording** | Teams recording & transcript (Optirate Demo-20261127_100156) |
| **Minutes by** | Patrick Hoornaert (CNEXT) |

---

## 1. Participants

- Wouter Keyzer
- Frederick Vanloon
- Wolf Verhulst
- Patrick Hoornaert
- Daan Borghijs
- Viktor De Witte
- Olivier Verschuren

*Note: Ronnie had already received the demo separately.*

---

## 2. Access & data scope

### Discussion
- Data and functions in OptiRateX are currently locked down per user/role (and per country). The approach is to lock everything first and open up access gradually where needed.
- Rate data has been loaded since March; standardisation of that data started over the summer. Data loaded in March–May is of lower quality.

### Decisions
- Keep the "lock first, open later" approach for data and functions.

---

## 3. Buy Rate Lookup & Search

### Discussion
- Rate Lookup and Shopping Basket still need to be mapped to LQS.
- Tender and Named Account are now combined in the search.
- Road has different drivers than barge and rail.
- The naming "FCL" is not well chosen. Proposal: an extra field *FCL / LCL / Project Cargo*, and restrict the services shown based on that field.
- Drivers determine whether data is found or not. If a value is not present in the rate, the rate is not found.
- Tender-free rates = FAK.
- IMO handling differs per shipping line. Soft IMO is not relevant in the pricing phase. IMO as implemented is a first proposal; not yet relevant for BIG. Essentially it should be a simple Yes/No.
- A direct Yes/No works for FAK but not for the other rate types. When a driver is zero/empty, a warning should be shown, as this is important when comparing rates.
- Wouter noted that the contract number was not found in the result; it should be displayed.
- For BIG: question on when the filing can be received – this should come from the shipping line's quotations.
- The comparison is sorted on total price; mandatory surcharges are included in the total price.
- On-carriage was discussed. The issue seen with Grimaldi was a bug.
- Request for an extra layer above the results to choose the leg: door-to-door / port-to-port (incl. ICD origin/destination), so that e.g. an ocean search to Charleston does not return on-carriage.
- Pre-carriage and on-carriage are available for tenders.

### Actions
- Add a "cargo type" field (FCL / LCL / Project Cargo) and restrict services accordingly.
- Show a warning when a driver is zero/empty.
- Display the contract number in the search results.
- Fix the Grimaldi on-carriage bug.
- Investigate a leg-selection layer (door-to-door / port-to-port) on top of the search.

---

## 4. Shopping Basket & CPQ

### Discussion
- In the Shopping Basket, different surcharges can be selected as options.
- Comparing e.g. Antwerp → Dalton vs. Antwerp → Charleston (with on-carriage) is already possible in the Shopping Basket.
- Once CPQ is in place, the Shopping Basket becomes redundant. Operational users will not get access to CPQ; they will pull the quote (by quote number) and see the underlying buy rates.
- Sales would like a notification when a quote was based on a rate that has since changed/expired, or when a cheaper rate becomes available (CPQ checking for cheaper rates).

### Decisions
- The Shopping Basket will be hidden once CPQ goes live. This is an argument for feature toggles.

### Actions
- Provide feature toggling so the Shopping Basket can be switched off when CPQ goes live.

---

## 5. Disputes & history

### Discussion
- A dispute should notify the person who uploaded the contract/rate sheet, rather than a generic mailbox, so disputes are resolved in the tool and not in long email threads.
- A history button showing the dispute history is needed.
- Buy Rate History shows who uploaded/standardised a rate, and the source file can be downloaded.

### Actions
- Send dispute notifications to the contract uploader.
- Add a history button for disputes.

---

## 6. Spot rates

### Discussion
- Spot rates are cached with a validity of 1 day, per vessel number.
- Many spot results carry identical rates; there is no point in showing them all.
- Spot rates are obtained via API or scraping and then cached. Costs were discussed (AI token usage for imports and API/scraping costs); a token counter is needed to monitor them.

### Actions
- Group/deduplicate identical spot rates in the results.
- Add a token counter to monitor AI usage costs.
- Question for Wouter: should spot rates be hidden, and have they already been shown to Fred?

---

## 7. Services & customs

### Discussion
- For customs, a "country" driver is needed (customs needs are per country).
- Customs and similar services should be split under Value Added Services, with service categories.
- Importing customs services via Fast Customs: customs services must exist, otherwise the import crashes.
- Customer imports are currently set up for Ocean.

### Actions
- Add a country driver for customs services.
- Restructure services into categories under Value Added Services.

---

## 8. Rate ingestion, expiry & surcharge (bunker) updates

### Discussion
- A view is needed of what still has to be approved, and of rates that are about to expire.
- FAK sheets need to be cut into pieces; surcharges need to be adjustable.
- Ingest & update flow: where do sheets arrive for the Pricing Admin?
- Procurement must always approve.
- HAPAG rates come from LQS; include them in the cleanup.
- Rate states were reviewed.
- Shipping lines use different bunker formulas.
- Current workaround: upload a sheet with a €0 / 0% update to change the expiry date (extends validity by 3 months).
- Fred only uploads when a complete list including the bunker surcharge is sent.
- The "most expired" rate is shown: e.g. a Cosco rate valid until 30/11 is shown while the December rates (1/12–31/12) have already been loaded. Existing rates should not be overwritten; new rates are created so history is kept.

### Decisions
- Procurement always approves rates.
- Existing rates are not overwritten; uploads create new rates to preserve history.

### Actions
- Provide a view of rates pending approval and rates about to expire.
- Fix which rate is shown when a newer rate with a later validity is already loaded.
- Find a structural solution for bunker/expiry updates to replace the €0-sheet workaround.
- Include HAPAG (from LQS) in the data cleanup.

---

## 9. Approval & Smart AI Import

### Discussion
- Request for "Select all" when approving rate sheets.
- Ability to choose a template when starting a blank Smart AI Import.
- Dragging a file in starts the import immediately.
- To read only column O, a different knowledge prompt is needed.
- Surcharges: users should be able to adjust drivers themselves, with a review step.
- LQS contains multiple MSC entities. The relevant one is the entity that invoices us (e.g. MSC Geneva), which is not the one in the master catalogue. Finance should handle this with AI.
- Michel would like the surcharges exported to Excel for comparison.
- Validate with both small and large sheets; consistency checks needed on number of lines and totals.

### Actions
- Add "Select all" in rate sheet approval.
- Allow template selection in blank Smart AI Import.
- Export surcharges to Excel for comparison (for Michel).
- Add consistency checks (line count, totals) and test with small and large sheets.

---

## 10. Suppliers, tenders & named accounts

### Discussion
- Named accounts belong with Procurement; named accounts are customers only.
- Tenders belong with Procurement; as Pricing Admin, tenders can be consulted but not modified.
- A database of customers / suppliers is needed. Supplier variants can be captured via the vocabulary.

### Decisions
- Tenders and named accounts are owned by Procurement; Pricing Admin has read-only access to tenders.

---

## 11. Import configuration & audit

### Discussion
- "Use as template" is already available in Import Configuration; request to pin configurations by template name.
- Search buttons are needed in Import Config and Audit.
- The usefulness of Import Config vs. Audit was questioned; Audit Details is not considered useful.
- Searching a person in the rate audit did not work during the demo (Wouter).
- Suggestion to rename the role "Pricing Admin" to "Pricing Loader".

### Actions
- Allow pinning import configurations by template name.
- Add search in Import Config and Audit.
- Fix person search in rate audit.
- Review the role name "Pricing Admin" vs. "Pricing Loader".

---

## 12. Validation & configuration

### Discussion
- Configuration should move to Procurement.
- A search field is needed in the Vocabulary.
- The totals on the validation screen are confusing.
- Validation by spot-checking: click on individual rates.
- Log & publish should be done by Procurement; pricing import sits with Procurement.
- It should be visible who has which role.
- Charge codes work as a kind of vocabulary. Congestion appears three times in the charge codes.
- Bug: preferences for tender BIG / Ocean are not applied.

### Decisions
- Configuration, pricing import and log & publish are owned by Procurement.

### Actions
- Add a search field in the Vocabulary.
- Clarify the totals on the validation screen.
- Show users per role.
- Clean up duplicate "congestion" charge codes.
- Fix bug: preferences not applied for tender BIG / Ocean.

---

## 13. Deployment

### Discussion
- Prompting should be taken over by the business. Previous prompting should be removed; only the last, specialised prompting is kept.
- Extra configuration needed: which configuration is required for the conclusion and the validation process, procurement rules, contract number.
- Tenders are also delayed.
- Users must select specific categories.
- First users: people who receive many prices, e.g. Quinten (Inside Sales), Max Van den Bossche, Peter Wuyts. Charges sit with the teams themselves; once prompted, this can move to Procurement.
- Sarah (Inside Sales) could upload carrier spot rates so they are available to the whole group.
- It must be defined who "absorbs" (loads) the data. The user structure is unclear: there are several sales titles (inside sales, global sales, account manager, sales representative), which need to be mapped to roles.
- The rollout should start small, with a few committed users, before scaling up.

### Decisions
- Start the rollout with a small group of committed users who receive large volumes of rates.

### Actions
- Define which users load data and map sales job titles to OptiRateX roles.
- Perform a fictitious bunker update as a test.
- Clean up prompting: keep only the last specialised prompt.
- Patrick to discuss with Stijn.

---

## 14. Action list

| # | Action | Who | When |
|---|---|---|---|
| 1 | Discuss open points with Stijn | Patrick Hoornaert | TBD |
| 2 | Answer: should spot rates be hidden, and have they already been shown to Fred? | Wouter Keyzer | TBD |
| 3 | Export surcharges to Excel for comparison | CNEXT (for Michel) | TBD |
| 4 | Define who loads data; map sales titles to roles; select first users (e.g. Quinten, Max Van den Bossche, Peter Wuyts) | Manuport (Procurement) | TBD |
| 5 | Perform a fictitious bunker update as a test | TBD | TBD |
| 6 | Clean up prompting (keep only last specialised prompt) | TBD | TBD |
| 7 | Add cargo-type field (FCL / LCL / Project Cargo) and restrict services | CNEXT | TBD |
| 8 | Warning when a driver is zero/empty | CNEXT | TBD |
| 9 | Show contract number in search results | CNEXT | TBD |
| 10 | Fix Grimaldi on-carriage bug | CNEXT | TBD |
| 11 | Investigate leg-selection layer (door-to-door / port-to-port) | CNEXT | TBD |
| 12 | Feature toggle to hide Shopping Basket when CPQ goes live | CNEXT | TBD |
| 13 | Dispute notification to contract uploader + dispute history button | CNEXT | TBD |
| 14 | Group identical spot rates; add AI token counter | CNEXT | TBD |
| 15 | Country driver for customs; service categories under Value Added Services | CNEXT | TBD |
| 16 | View of rates pending approval and about to expire | CNEXT | TBD |
| 17 | Fix display of expired rate when newer rate is loaded; structural solution for bunker/expiry updates | CNEXT | TBD |
| 18 | Include HAPAG (from LQS) in data cleanup | TBD | TBD |
| 19 | "Select all" in approval; template selection in blank Smart AI Import | CNEXT | TBD |
| 20 | Consistency checks (line count, totals); test with small and large sheets | CNEXT | TBD |
| 21 | Pin import configs by template name; search in Import Config and Audit | CNEXT | TBD |
| 22 | Fix person search in rate audit | CNEXT | TBD |
| 23 | Review role name "Pricing Admin" vs. "Pricing Loader" | TBD | TBD |
| 24 | Search field in Vocabulary; clarify validation totals; show users per role | CNEXT | TBD |
| 25 | Clean up duplicate "congestion" charge codes | TBD | TBD |
| 26 | Fix bug: preferences not applied for tender BIG / Ocean | CNEXT | TBD |
