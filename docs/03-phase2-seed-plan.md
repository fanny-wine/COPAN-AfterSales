# Fase 2 — Piano dati COPAN (sola lettura)

## Stato e guardrail

- **Ambiente:** HPSItalyHealth — `https://hpsitaly-health.crm4.dynamics.com`
- **Solution di riferimento:** `COPAN`; publisher prefix approvato `ava`
- **Verifica connessione:** PACX `1.2026.8.244`, `pacx auth ping` riuscito sull'ambiente HPSItalyHealth.
- Questo documento propone esclusivamente dati sintetici su tabelle e relazioni standard già esistenti. Non propone modifiche a metadata, form, viste, SLA, processi o configurazioni; non prevede pubblicazioni.
- **Non sono stati creati record.** I comandi `pacx data create --dry-run` citati sotto hanno validato i payload senza scrivere.
- Il piano deve essere approvato prima dell'esecuzione. L'approvazione del piano non sostituisce una conferma finale separata prima delle scritture.

## A. Elenco dei record proposti

| Tabella | Quantità | Record |
|---|---:|---|
| Account (`account`) | 7 | Copan WASP; Copan Diagnostics; Distributore A; Distributore B; Hospital X; Cliente Y; Cliente Z |
| Product (`product`) | 3 | WASPLab; WASP; Incubator Replacement Kit |
| Customer Asset (`msdyn_customerasset`) | 8 | WASPLab WL-12345; WASP; Incubatore 1; Incubatore 2; Conveyor; Server WCU; PhenoMATRIX; Colibrì |
| Bookable Resource (`bookableresource`) | 3 | COPAN Demo FSE 01; COPAN Demo FSE 02; COPAN Demo LAS 01 |
| **Totale** | **21** | Nessun Case, Work Order o Booking |

I nomi delle tre risorse sono etichette sintetiche proposte; non identificano persone, utenti o Contact.

### Controllo duplicati

Le query PACX FetchXML erano filtrate sui nomi/tag esplicitamente richiesti, non su intere tabelle:

- Account: nessun risultato per i sette nomi proposti.
- Product: nessun risultato per i nomi WASPLab, WASP, Incubator Replacement Kit e per i product number proposti `COPAN-WASPLAB`, `COPAN-WASP`, `INC-MOCK-01`.
- Customer Asset: nessun risultato per i nomi proposti o per asset tag `WL-12345`.
- Bookable Resource: nessun risultato per i tre nomi sintetici proposti.

`INC-MOCK-01` proviene dal modello dati del progetto. Gli altri due product number sono proposte sintetiche; non risultano duplicati.

## B. Schema e mapping Dataverse

Gli attributi sono stati letti con `pacx table exportMetadata` sulle tabelle `account`, `product`, `msdyn_customerasset` e `bookableresource`.

| Tabella | Obbligatori o necessari | Facoltativi / gestiti dal sistema |
|---|---|---|
| Account | `name` | `ownerid` è gestito dal sistema. `parentaccountid` è facoltativo e punta ad `account`. |
| Product | `name`, `productnumber`, `defaultuomid`, `defaultuomscheduleid`, `msdyn_taxable`, `quantitydecimal` | `productstructure` ha default `1` (Product). `ownerid` è gestito dal sistema. Il payload proposto usa `statecode=0`, `statuscode=1` (Active), verificati con dry-run. |
| Customer Asset | `msdyn_name` | `msdyn_assettag`, `msdyn_account`, `msdyn_product`, `msdyn_parentasset`, `msdyn_masterasset` sono facoltativi a metadata. `ownerid` è gestito dal sistema. |
| Bookable Resource | `name`, `resourcetype`, `timezone`, `msdyn_displayonscheduleboard` | `userid`, `contactid` e `calendarid` sono lookup facoltativi a metadata. `ownerid` è gestito dal sistema. `statecode` non è impostabile in create; si propone `statuscode=1` (Active). |

### Relazioni standard utilizzate

- Account `parentaccountid` → Account.
- Customer Asset `msdyn_account` → Account.
- Customer Asset `msdyn_product` → Product.
- Customer Asset `msdyn_parentasset` e `msdyn_masterasset` → Customer Asset.
- Product `defaultuomid` → UoM e `defaultuomscheduleid` → UoM Schedule.
- Bookable Resource `userid` → System User e `contactid` → Contact; nessuno dei due viene impostato per una risorsa Generic.

Per i Product sono già presenti i riferimenti standard:

- UoM **Primary Unit**, ID `041e2fc2-2339-4ed6-8d2e-22aa9628a30f`.
- UoM Schedule **Default Unit**, ID `194fb1a8-995b-4041-8fcd-7efa321fe8cc`.

### Relazioni proposte per i dati demo

- Impostare `Hospital X.parentaccountid` a Distributore A come rappresentazione standard della relazione di servizio. Questo è solo un parent/child account; non rappresenta il contratto B2B/B2C né crea record contrattuali.
- Customer Asset **WASPLab WL-12345** è la radice, assegnata a Hospital X, con Product WASPLab e asset tag `WL-12345`.
- **WASP** è figlio della radice, assegnato a Hospital X, con Product WASP.
- Incubatore 1, Incubatore 2, Conveyor, Server WCU, PhenoMATRIX e Colibrì sono proposti come figli diretti della radice; `msdyn_masterasset` punta alla radice.
- Colibrì come figlio diretto è un'assunzione da approvare. Nessun seriale/tag viene inventato per gli asset figli.
- Incubator Replacement Kit è un ricambio e non viene associato come modello installato a un Customer Asset. Non sono necessari altri Product per creare la gerarchia, perché questa usa le relazioni standard fra Customer Asset.

## Payload JSON proposti

I blocchi riportano payload individuali. PACX crea un record per comando. Sostituire i segnaposto GUID con gli ID restituiti dai record creati in precedenza. Per i lookup PACX accetta la forma `logicalname(GUID)`, non `@odata.bind`.

### Account

Gli altri Account non hanno relazioni parent esplicitate. Per Hospital X il parent lookup a Distributore A è una rappresentazione proposta della relazione di servizio.

```json
{"name":"Copan WASP"}
{"name":"Copan Diagnostics"}
{"name":"Distributore A"}
{"name":"Distributore B"}
{"name":"Hospital X","parentaccountid":"account(<GUID_Distributore_A>)"}
{"name":"Cliente Y"}
{"name":"Cliente Z"}
```

### Product

Ogni prodotto usa la UoM e lo schedule già presenti, `productstructure=1`, `msdyn_taxable=false`, `quantitydecimal=0`, Active. Nessun record UoM/UoM Schedule viene creato.

```json
{"name":"WASPLab","productnumber":"COPAN-WASPLAB","productstructure":1,"defaultuomscheduleid":"uomschedule(194fb1a8-995b-4041-8fcd-7efa321fe8cc)","defaultuomid":"uom(041e2fc2-2339-4ed6-8d2e-22aa9628a30f)","msdyn_taxable":false,"quantitydecimal":0,"statecode":0,"statuscode":1}
{"name":"WASP","productnumber":"COPAN-WASP","productstructure":1,"defaultuomscheduleid":"uomschedule(194fb1a8-995b-4041-8fcd-7efa321fe8cc)","defaultuomid":"uom(041e2fc2-2339-4ed6-8d2e-22aa9628a30f)","msdyn_taxable":false,"quantitydecimal":0,"statecode":0,"statuscode":1}
{"name":"Incubator Replacement Kit","productnumber":"INC-MOCK-01","productstructure":1,"defaultuomscheduleid":"uomschedule(194fb1a8-995b-4041-8fcd-7efa321fe8cc)","defaultuomid":"uom(041e2fc2-2339-4ed6-8d2e-22aa9628a30f)","msdyn_taxable":false,"quantitydecimal":0,"statecode":0,"statuscode":1}
```

### Customer Asset

`msdyn_parentasset` indica il parent immediato; `msdyn_masterasset` indica la radice. Il Customer Asset root e il Product WASPLab devono esistere prima dei figli.

```json
{"msdyn_name":"WASPLab WL-12345","msdyn_assettag":"WL-12345","msdyn_account":"account(<GUID_Hospital_X>)","msdyn_product":"product(<GUID_WASPLab>)"}
{"msdyn_name":"WASP","msdyn_parentasset":"msdyn_customerasset(<GUID_WASPLab_Root>)","msdyn_masterasset":"msdyn_customerasset(<GUID_WASPLab_Root>)","msdyn_account":"account(<GUID_Hospital_X>)","msdyn_product":"product(<GUID_WASP>)"}
{"msdyn_name":"Incubatore 1","msdyn_parentasset":"msdyn_customerasset(<GUID_WASPLab_Root>)","msdyn_masterasset":"msdyn_customerasset(<GUID_WASPLab_Root>)","msdyn_account":"account(<GUID_Hospital_X>)"}
{"msdyn_name":"Incubatore 2","msdyn_parentasset":"msdyn_customerasset(<GUID_WASPLab_Root>)","msdyn_masterasset":"msdyn_customerasset(<GUID_WASPLab_Root>)","msdyn_account":"account(<GUID_Hospital_X>)"}
{"msdyn_name":"Conveyor","msdyn_parentasset":"msdyn_customerasset(<GUID_WASPLab_Root>)","msdyn_masterasset":"msdyn_customerasset(<GUID_WASPLab_Root>)","msdyn_account":"account(<GUID_Hospital_X>)"}
{"msdyn_name":"Server WCU","msdyn_parentasset":"msdyn_customerasset(<GUID_WASPLab_Root>)","msdyn_masterasset":"msdyn_customerasset(<GUID_WASPLab_Root>)","msdyn_account":"account(<GUID_Hospital_X>)"}
{"msdyn_name":"PhenoMATRIX","msdyn_parentasset":"msdyn_customerasset(<GUID_WASPLab_Root>)","msdyn_masterasset":"msdyn_customerasset(<GUID_WASPLab_Root>)","msdyn_account":"account(<GUID_Hospital_X>)"}
{"msdyn_name":"Colibrì","msdyn_parentasset":"msdyn_customerasset(<GUID_WASPLab_Root>)","msdyn_masterasset":"msdyn_customerasset(<GUID_WASPLab_Root>)","msdyn_account":"account(<GUID_Hospital_X>)"}
```

### Bookable Resource

La scelta proposta è `resourcetype=1` (Generic), senza User o Contact. Il codice `timezone=110` corrisponde a W. Europe Standard Time; `msdyn_displayonscheduleboard=true` è esplicito perché il campo è richiesto e non ha default.

```json
{"name":"COPAN Demo FSE 01","resourcetype":1,"timezone":110,"msdyn_displayonscheduleboard":true,"statuscode":1}
{"name":"COPAN Demo FSE 02","resourcetype":1,"timezone":110,"msdyn_displayonscheduleboard":true,"statuscode":1}
{"name":"COPAN Demo LAS 01","resourcetype":1,"timezone":110,"msdyn_displayonscheduleboard":true,"statuscode":1}
```

## C. Comandi PACX verificati

Connessione, query, metadata e opzioni di create/dry-run sono state verificate localmente e contro l'ambiente:

```powershell
pacx auth list
pacx auth ping
pacx table exportMetadata --table <logicalname> --what All --output <cartella> --format Json
pacx data query --query "<fetch><entity ...>...</entity></fetch>" --format JSON
pacx data create --table <logicalname> --json '<payload-json>' --dry-run
pacx data create --table <logicalname> --json '<payload-json>' --return <primaryid>
pacx data delete --table <logicalname> --id <GUID> --dry-run
pacx data delete --table <logicalname> --id <GUID>
```

Dry-run conclusi con successo per payload rappresentativi di Account, relazione parent Account, Product con UoM, Customer Asset root/child con lookup e Bookable Resource Generic. Non sono stati eseguiti comandi `pacx data create` senza `--dry-run`. PACX aggiunge il paging alle query FetchXML; non aggiungere l'attributo `top`.

## D. Dipendenze e ordine di esecuzione

1. **Account:** creare prima Distributore A e gli altri Account indipendenti; creare Hospital X dopo Distributore A per risolvere `parentaccountid`. Salvare ogni GUID restituito.
2. **Product:** creare WASPLab, WASP e Incubator Replacement Kit usando UoM/UoM Schedule esistenti. Sono indipendenti dagli Account.
3. **Customer Asset root:** creare WASPLab WL-12345 con riferimenti a Hospital X e Product WASPLab.
4. **Customer Asset figli:** creare WASP e gli altri componenti usando gli ID della radice; WASP usa anche Product WASP.
5. **Bookable Resource:** creare i tre Generic senza User/Contact. Dopo ogni record verificare l'eventuale `calendarid` e visibilità board prima di continuare.

## E. Problemi e rischi residui

- Le risorse Generic non corrispondono a persone con login e non offrono identità Field Service Mobile. I nomi FSE/LAS sono etichette dimostrative.
- `resourcetype=1` e `msdyn_displayonscheduleboard=true` sono accettati dal dry-run, ma il dry-run non prova disponibilità, calendario o booking live sullo Schedule Board.
- Tutte le 19 risorse già presenti hanno `calendarid`; nessuna è Generic. Il campo `calendarid` è opzionale nei metadata, quindi non si può dedurre dal solo schema che il create generi automaticamente il calendario. Se non appare un calendario individuale per la nuova risorsa, fermarsi: non creare o alterare configurazioni/calendari condivisi.
- `parentaccountid` su Hospital X è un proxy della relazione di servizio, non un modello di contratto. Nessun contratto B2B/B2C viene creato.
- La relazione gerarchica di Colibrì verso WASPLab root è proposta e richiede conferma.
- La presenza di un record e il dry-run non sostituiscono il test end-to-end di assegnazione/booking, che appartiene alle fasi successive.

## F. Rollback limitato ai nuovi record

1. Registrare, per ogni create approvato, tabella e GUID restituiti; non aggiornare o cancellare record che non compaiono in questo registro.
2. Per ogni GUID, usare prima il controllo:

```powershell
pacx data delete --table <logicalname> --id <GUID> --dry-run
```

3. Se il rollback è autorizzato, cancellare individualmente e in ordine inverso: risorse create; asset figli; asset radice; Product creati; Hospital X; gli altri Account creati. Eliminare i figli prima dei parent.
4. Non usare bulk delete, filtri di cancellazione o cancellazione di calendari/UoM condivisi. Se una relazione accessoria non è identificabile con certezza come creata dall'operazione, fermarsi.

## Approvazioni

- **Stato:** piano in attesa di approvazione.
- Nessun record è stato creato, nessun metadata/configurazione è stato modificato e nessuna solution è stata pubblicata.
- Anche dopo l'approvazione del piano, attendere una conferma finale separata prima di eseguire qualsiasi create.
