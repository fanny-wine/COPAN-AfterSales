# Fase 2 COPAN - Piano Customer Asset

## Stato e perimetro

- Data verifica: 16 dicembre 2026.
- Ambiente PACX e PAC: HPSItalyHealth, `https://hpsitaly-health.crm4.dynamics.com`.
- Solution di riferimento: COPAN. I record operativi non sono componenti
  della solution; non e prevista alcuna modifica alla solution.
- Sono presenti 7 Account e 3 Product. Non saranno modificati o ricreati.
- Restano da creare esclusivamente 8 Customer Asset, dopo nuova autorizzazione.
  Nessuna scrittura Dataverse e stata eseguita durante questa preparazione.
- Questo piano sostituisce, per gli asset, le indicazioni precedenti in
  [03-phase2-seed-plan.md](03-phase2-seed-plan.md): Colibri e indipendente e
  le risorse Generic non fanno parte di questa esecuzione.

## Verifiche eseguite

- `pacx auth list`, `pacx auth ping` e `pac org who` confermano l'ambiente
  indicato sopra.
- Una query FetchXML sui nomi degli otto Customer Asset e sul tag `WL-12345`
  non ha restituito risultati. Ripetere i controlli immediatamente prima di
  ogni creazione: la verifica attuale non impedisce creazioni concorrenti.
- I seguenti Account e Product sono stati verificati tramite query sui GUID.

| Tabella | Nome | GUID |
|---|---|---|
| Account | Copan WASP | `6d0146c9-55f9-f111-a2d0-6045bd9fd9c5` |
| Account | Copan Diagnostics | `ee1c3ddb-55f9-f111-a2d0-6045bd9fd9c5` |
| Account | Distributore A | `3ee226de-55f9-f111-a2d0-6045bd9fc39a` |
| Account | Distributore B | `3cd24ce0-55f9-f111-a2d0-000d3aaa80b7` |
| Account | Hospital X | `0f358805-56f9-f111-a2d0-70a8a535f16e` |
| Account | Cliente Y | `39c0e1e3-55f9-f111-a2d0-7ced8d5abbd1` |
| Account | Cliente Z | `195a81eb-55f9-f111-a2d0-6045bd9fd832` |
| Product | WASPLab | `c3488422-56f9-f111-a2ce-000d3a22ff32` |
| Product | WASP | `7d261924-56f9-f111-a2d0-70a8a535f16e` |
| Product | Incubator Replacement Kit | `6029c026-56f9-f111-a2d0-7ced8d5abbd1` |

- I dry-run PACX sono riusciti per tutti e otto i payload. I sei figli sono
  stati provati con il GUID fittizio `00000000-0000-0000-0000-000000000001`
  per la radice: il risultato non prova che il riferimento esista o che la
  creazione effettiva riesca. Tale GUID non deve essere usato per la scrittura.

## Errore precedente e correzione proposta

L'errore era `Asset root GUID missing; stopped.` Il ramo destinato ai figli
escludeva Colibri ma non la radice: richiedeva quindi il GUID della radice
prima della sua creazione. L'arresto e avvenuto prima della chiamata create.

La correzione circoscritta, testata in memoria senza modificare script o dati,
esclude sia la radice sia Colibri dal ramo dei figli:

```powershell
if (-not $asset.colibri -and $name -ne 'WASPLab WL-12345') {
    if (-not $rootId) { throw 'Asset root GUID missing; stopped.' }
    $record.msdyn_parentasset = "msdyn_customerasset($rootId)"
    $record.msdyn_masterasset = "msdyn_customerasset($rootId)"
}
```

Il test locale ha distinto radice, figlio e Colibri e ha verificato la
condizione di arresto per un figlio senza GUID radice.

## Payload previsti

Ogni riga e un payload separato per `msdyn_customerasset`. Sostituire
`<GUID_RADICE>` solo con il GUID effettivamente restituito e verificato per
WASPLab WL-12345. La forma dei lookup e quella accettata da PACX.

```json
{"msdyn_name":"WASPLab WL-12345","msdyn_assettag":"WL-12345","msdyn_account":"account(0f358805-56f9-f111-a2d0-70a8a535f16e)","msdyn_product":"product(c3488422-56f9-f111-a2ce-000d3a22ff32)"}
{"msdyn_name":"WASP","msdyn_account":"account(0f358805-56f9-f111-a2d0-70a8a535f16e)","msdyn_product":"product(7d261924-56f9-f111-a2d0-70a8a535f16e)","msdyn_parentasset":"msdyn_customerasset(<GUID_RADICE>)","msdyn_masterasset":"msdyn_customerasset(<GUID_RADICE>)"}
{"msdyn_name":"Incubatore 1","msdyn_account":"account(0f358805-56f9-f111-a2d0-70a8a535f16e)","msdyn_parentasset":"msdyn_customerasset(<GUID_RADICE>)","msdyn_masterasset":"msdyn_customerasset(<GUID_RADICE>)"}
{"msdyn_name":"Incubatore 2","msdyn_account":"account(0f358805-56f9-f111-a2d0-70a8a535f16e)","msdyn_parentasset":"msdyn_customerasset(<GUID_RADICE>)","msdyn_masterasset":"msdyn_customerasset(<GUID_RADICE>)"}
{"msdyn_name":"Conveyor","msdyn_account":"account(0f358805-56f9-f111-a2d0-70a8a535f16e)","msdyn_parentasset":"msdyn_customerasset(<GUID_RADICE>)","msdyn_masterasset":"msdyn_customerasset(<GUID_RADICE>)"}
{"msdyn_name":"Server WCU","msdyn_account":"account(0f358805-56f9-f111-a2d0-70a8a535f16e)","msdyn_parentasset":"msdyn_customerasset(<GUID_RADICE>)","msdyn_masterasset":"msdyn_customerasset(<GUID_RADICE>)"}
{"msdyn_name":"PhenoMATRIX","msdyn_account":"account(0f358805-56f9-f111-a2d0-70a8a535f16e)","msdyn_parentasset":"msdyn_customerasset(<GUID_RADICE>)","msdyn_masterasset":"msdyn_customerasset(<GUID_RADICE>)"}
{"msdyn_name":"Colibrì","msdyn_account":"account(0f358805-56f9-f111-a2d0-70a8a535f16e)"}
```

La radice usa Product WASPLab e il figlio WASP usa Product WASP. Colibri
non ha parent o master. Non si aggiungono seriali, campi o prodotti non previsti.

## Piano di esecuzione dopo approvazione

1. Verificare nuovamente profilo PACX e ambiente. Interrompere se diversi.
2. Controllare il nome esatto prima di ogni creazione; per la radice controllare
   anche il tag `WL-12345`. Interrompere in presenza di duplicati o errori.
3. Creare la radice, registrare il GUID restituito e verificarne con query
   nome, tag, account e prodotto. Interrompere se la verifica fallisce.
4. Usare il GUID verificato della radice nei payload di WASP, Incubatore 1,
   Incubatore 2, Conveyor, Server WCU e PhenoMATRIX. Per ogni record:
   controllo duplicati, creazione, registrazione del GUID e query di verifica
   dei singoli lookup account, parent e master, oltre al prodotto per WASP.
5. Creare Colibri indipendente con lo stesso controllo e verificare account
   e assenza di parent e master.
6. Fermarsi al primo errore: nessuna correzione invasiva, nessuna cancellazione
   o rollback automatico. Redigere il registro con nome, tabella e GUID.

Non creare Case, Work Order, Booking o risorse; non cambiare metadata,
configurazioni, form, viste, SLA o processi e non pubblicare.

## Comandi disponibili

Sintassi verificata nella versione PACX installata; i comandi mutativi seguenti
sono indicati solo per la successiva approvazione, non sono stati eseguiti.
Le query FetchXML PACX non devono includere `top`.

```powershell
pacx auth list
pacx auth ping
pacx data query --query '<FetchXML>' --format JSON
pacx data create --table msdyn_customerasset --json '<payload>' --dry-run
pacx data create --table msdyn_customerasset --json '<payload>' --return msdyn_customerassetid
pacx data delete --table msdyn_customerasset --id <GUID> --dry-run
pacx data delete --table msdyn_customerasset --id <GUID>
```

## Rollback

Solo con autorizzazione separata: identificare esclusivamente gli asset creati
dal registro, verificare dipendenze ed effetti di eventuali eliminazioni e
usare prima il dry-run per ciascun GUID. Se il rollback e approvato ed e sicuro,
eliminare singolarmente prima i figli e Colibri, poi la radice. Non toccare
Account, Product o altri record. In caso di dipendenze o effetti non chiari,
fermarsi e richiedere istruzioni.

**Checkpoint:** piano in attesa di autorizzazione finale alla creazione.
