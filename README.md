# COPAN Post-Sales Demo

**Obiettivo:** demo di lunedì: prima Customer Service e Field Service, poi Power Pages solo se resta tempo. F&O è esclusivamente simulato. Dati sintetici.

## Ordine di esecuzione
1. Leggi `docs/00-scope-and-guardrails.md` e `.github/copilot-instructions.md`.
2. Esegui `prompts/01-discovery.md`, senza modificare l'ambiente.
3. Dopo approvazione del piano, `prompts/02-dataverse-seed.md`.
4. `prompts/03-customer-service.md`, quindi `prompts/04-field-service.md`.
5. `prompts/05-e2e-validation.md` e `docs/05-demo-script.md`.
6. Solo se tutto funziona: `prompts/06-power-pages-optional.md`.

**Definition of Done minima:** Case su Hospital X e WL-12345; SLA/entitlement visibili se configurabili; Work Order collegato al Case; booking tecnico; intervento completabile; ricambio e riferimento ERP simulato visibili; percorso dimostrabile senza portale.

## Tempi indicativi
Discovery 1-2h; dati 2-4h; Customer Service 3-5h; Field Service 4-6h; test e prova 3-5h: **13-22 ore**, con margine 4-6h. Portale opzionale 5-8h ulteriori. Stime condizionate alle funzionalità già installate.
