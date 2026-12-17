# Piano di implementazione — Demo COPAN Post-Sales

## Scopo e limiti

Questo piano segue la Discovery read-only dell'ambiente HPSItalyHealth. È una proposta da esaminare prima di iniziare le fasi operative: non autorizza modifiche a Dataverse, app, solution o configurazioni.

- **Ambiente rilevato:** `https://hpsitaly-health.crm4.dynamics.com`
- **Solution dedicata:** `COPAN`, unmanaged, versione `1.0.0.0`, rilevata vuota
- **Publisher/prefisso disponibile:** Avanade, `ava`; il prefisso `copandemo` non è disponibile. L'utente ha indicato di mantenere `ava`.
- **Regola di esecuzione:** prima di ogni fase mutativa presentare componenti e record coinvolti, dipendenze, comandi effettivamente verificati, conflitti e rollback; attendere approvazione esplicita per quella fase.
- Nessuna modifica o pubblicazione Dataverse è stata eseguita durante la Discovery.

## Discovery: risultati verificati

### Strumenti e accesso

- PAC CLI `2.4.1` e PACX `1.2026.8.244` sono disponibili; entrambi risultavano collegati a HPSItalyHealth al momento della Discovery.
- Non erano disponibili strumenti MCP Dataverse né strumenti P.R.I.S.M.A. utilizzabili per questa Discovery.
- Comandi read-only effettivamente usati/verificati:

```powershell
pac auth list
pac org who
pac model list --environment https://hpsitaly-health.crm4.dynamics.com
pac solution list --environment https://hpsitaly-health.crm4.dynamics.com
pac pages list --environment https://hpsitaly-health.crm4.dynamics.com
pacx data query --query "<FetchXML>"
pacx solution component list --solution COPAN --format Json
pacx table exportMetadata
```

Le autenticazioni PAC e PACX sono profili distinti: ricontrollare entrambi con `pac auth list`/`pac org who` e `pacx auth list` prima di ogni fase. Per eventuali comandi di scrittura, verificare la sintassi effettiva con `pac help` e l'help PACX installato prima di presentarli per approvazione.

### Applicazioni, solution e componenti

- Sono presenti app Customer Service workspace, Field Service, Field Service Mobile, Connected Field Service e Resource Scheduling; PAC ha mostrato 32 app complessive.
- Alcune app Field Service risultavano **Saved - Not Published**. Avvio, pubblicazione effettiva e accessibilità agli utenti demo vanno verificati manualmente; non è stata eseguita alcuna pubblicazione.
- La solution `COPAN` è unmanaged e vuota. Sono presenti le solution managed Field Service e Connected Field Service; `HPSItalyHealth` è un'altra solution unmanaged.
- L'app `Customerservicehub` è visualizzata come “Convenzioni Invalidità Civile - Telecommissione”: verificare con il proprietario che sia l'app Customer Service prevista per la demo.
- La disponibilità dell'app non dimostra che gli utenti demo abbiano licenze, accesso o ruoli adeguati.

### Tabelle, dati e funzionalità

Conteggi rilevati: Account 4; Contact 714; Product 2; Customer Asset 1; Case 2.146; Work Order 3; Bookable Resource 19; Booking 27; Functional Location 0; Territory 0; Entitlement 0; SLA 2; Knowledge Article 146.

- Non sono stati trovati gli Account COPAN attesi, l'asset `WL-12345`, il prodotto `INC-MOCK-01`, un prodotto WASPLab/WASP o contenuti Knowledge Article COPAN/WASP/Incubator. L'unico asset presente, “COPAN WASP - Milano”, non è l'asset demo richiesto.
- Le tabelle standard e le relazioni necessarie Case–Customer Asset, Work Order–Case e Work Order–Asset sono presenti. Il campo standard di identificazione asset rilevato è `msdyn_assettag`; non usare `msdyn_serialnumber` su Customer Asset.
- È presente il BPF “Case to Work Order Business Process” nei componenti Field Service. La sua presenza non prova che la conversione Case → Work Order funzioni end-to-end.
- Sono presenti 19 risorse: 11 Contact, 3 User, 1 Crew, 3 Facility e 1 Pool; nessuna Generic. Il sistema ha 27 booking con stati Committed, Canceled, Reserved, In Progress e Scheduled.
- È presente la caratteristica “Tecnico WASP” con 3 assegnazioni; non sono state trovate caratteristiche WASPLab/Colibrì né territori. La gestione delle assenze non è stata verificata.
- Sono presenti 2 SLA non COPAN; non risultano Entitlement. Non è stato trovato un nome di coda COPAN/Support.
- Sono stati rilevati 9 siti Power Pages, ma nessuno è stato verificato come sito COPAN.
- I dati Contact non sono stati esaminati riga per riga. I ruoli verificati riguardano l'utente PAC corrente (System Administrator e ruoli Customer Service/Omnichannel); i ruoli degli utenti demo non sono verificati.

## Piano per fasi

Le stime sono quelle indicative del progetto e dipendono da accessi, licenze, stato di pubblicazione delle app e fattibilità tecnica. I comandi elencati sono supportati da quanto verificato; le operazioni mutative saranno definite e approvate separatamente prima dell'esecuzione.

### Fase 2 — Modello dati e caricamento dati COPAN

**Stima:** 2–4 ore.

- **Riutilizzare:** Account, Contact, Product, Customer Asset, Functional Location, Bookable Resource e le relazioni standard già presenti. Riutilizzare le tabelle standard, senza duplicare Case, Work Order, Asset o Bookable Resource.
- **Preparare/caricare dopo approvazione:** Account sintetici Copan, Distributore A e Hospital X; asset WASPLab `WL-12345` con gerarchia di componenti; prodotti/ricambi mock; risorse Field Service minime (2 FSE e 1 LAS). Usare solo dati sintetici e contrassegnare come MOCK i riferimenti ERP.
- **Gap da risolvere prima di creare metadata:** verificare schema e relazioni reali dei campi Account/Asset/Product/Resource richiesti; verificare come modellare stato `Routine`, distributore, certificazioni e riferimenti ERP. Creare campi o tabelle solo se davvero mancanti. Se servono componenti custom, inserirli nella solution `COPAN` con prefisso approvato `ava`.
- **Esclusioni:** non creare Case, Work Order o Booking in questa fase.
- **Strumenti/comandi:** `pac auth list`, `pac org who`, `pacx auth list`, `pacx data query --query "<FetchXML>"`, `pacx table exportMetadata`, `pacx solution component list --solution COPAN --format Json`. Le scritture via interfaccia o CLI saranno determinate dopo aver verificato gli help disponibili.
- **Attività manuali:** controllare schema/relazioni e app; approvare dati sintetici e gerarchia asset; verificare l'app di destinazione per Field Service.
- **Dipendenze e rischi:** target e solution devono essere confermati; solution vuota; publisher `copandemo` assente; possibile impatto di scelte di schema non reversibili o difficili da rinominare.
- **Checkpoint 2:** approvare l'elenco puntuale di record e componenti, i comandi, il backup/export e il rollback prima di qualsiasi scrittura.

### Fase 3 — Customer Service

**Stima:** 3–5 ore.

- **Riutilizzare:** Case standard, Customer Asset, code, SLA, Entitlement e Knowledge Article disponibili nell'ambiente; verificare quali viste, moduli e processi standard siano già adatti.
- **Configurare/creare dopo approvazione:** Case sintetico per Hospital X e `WL-12345`, coda di supporto COPAN, articolo Knowledge sintetico; SLA First Response ed eventuale Entitlement PLATINUM solo se la configurazione standard esistente e la licenza lo consentono. Aggiungere campi custom solo dopo verifica schema.
- **Strumenti/comandi:** query read-only PACX per inventario e verifica; interfaccia Customer Service per configurazione e prova funzionale. I comandi per scritture o pubblicazione non sono autorizzati dal presente piano e dovranno essere verificati e approvati separatamente.
- **Attività manuali:** verificare app corretta, utenti/ruoli, code, instradamento, permessi, funzionamento di SLA e Knowledge.
- **Dipendenze e rischi:** Fase 2; nessun account/asset demo esistente; SLA e articoli correnti non sono COPAN; la presenza dei componenti non garantisce comportamento configurato.
- **Checkpoint 3:** approvare Case, coda, contenuti e configurazioni prima di crearli; verificare con un utente demo senza ruolo amministrativo.

### Fase 4 — Field Service

**Stima:** 4–6 ore.

- **Riutilizzare:** Work Order, Bookable Resource, Booking, Schedule Board, BPF Case-to-Work-Order e relazioni standard già presenti.
- **Configurare/creare dopo approvazione:** processo Case → Work Order; risorsa/e e skill strettamente necessarie; booking dimostrativo; prodotto ricambio MOCK e passaggi di completamento. Verificare prima se occorrono Functional Location, territori o componenti custom.
- **Strumenti/comandi:** query read-only PACX e inventario componenti per confermare stato; UI Field Service/Schedule Board per prove e configurazioni. Verificare con `pac help`/help PACX qualsiasi comando di scrittura proposto. Nessun test Case → Work Order è ancora stato eseguito.
- **Attività manuali:** aprire le app Field Service; verificare lo Schedule Board, filtri, visibilità della risorsa, skill, assenze e assegnazione; verificare manualmente che il BPF crei e colleghi il Work Order corretto.
- **Dipendenze e rischi:** Fasi 2 e 3; app in stato “Saved - Not Published”; nessun territorio; skill WASPLab/Colibrì assenti; gestione assenze non verificata; 27 booking preesistenti possono confondere la demo.
- **Checkpoint 4:** approvare configurazioni e record; provare la conversione e il booking in un percorso controllato senza modificare record preesistenti.

### Fase 5 — Test end-to-end

**Stima:** 3–5 ore.

- **Riutilizzare:** percorso standard Customer Service → Field Service e Schedule Board.
- **Configurare/creare dopo approvazione:** soltanto dati dimostrativi necessari per il test; eseguire il flusso Case su Hospital X/asset → Work Order collegato → booking tecnico → completamento intervento → ricambio e riferimento ERP MOCK visibili.
- **Strumenti/comandi:** verifica tramite app UI e controlli read-only PACX prima/dopo; usare utenti demo con ruoli approvati. Nessuna pubblicazione generalizzata o modifica di dati preesistenti.
- **Attività manuali:** prova completa e registrazione dell'esito di ogni passaggio; controllare isolamento dei dati, relazione Case/Work Order/Asset, stato booking e completamento.
- **Dipendenze e rischi:** Fasi 2–4; autorizzazioni e licenze; esito BPF e Schedule Board ancora sconosciuto; F&O resta simulato, senza integrazioni o invio di email esterne.
- **Checkpoint 5:** approvare il dataset di test e il percorso prima della prova; la Fase 6 è consentita solo dopo esito E2E positivo.

### Fase 6 — Power Pages (opzionale)

**Stima:** 5–8 ore ulteriori.

- **Riutilizzare:** sito Power Pages esistente soltanto se il proprietario conferma che è quello destinato alla demo; al momento nessuno dei 9 siti rilevati è stato verificato come sito COPAN.
- **Configurare/creare dopo approvazione:** pagine e integrazione strettamente limitate allo scenario; web role, table permissions e impostazioni Web API minime. Non esporre record o dati di altri clienti al distributore.
- **Strumenti/comandi:** inventario read-only già verificato con `pac pages list --environment https://hpsitaly-health.crm4.dynamics.com`; completamento principalmente tramite strumenti Power Pages/UI dopo avere identificato il sito e verificato i permessi.
- **Attività manuali:** identificare il sito corretto; provare con utenti distinti Hospital X/Distributore A; verificare table permissions e isolamento; eseguire un test end-to-end del portale.
- **Dipendenze e rischi:** Fase 5 conclusa con successo; sito corretto, ruoli e permessi non verificati; rischio elevato di esposizione cross-customer se la sicurezza non è validata.
- **Checkpoint 6:** approvazione separata prima di qualsiasi modifica al sito; saltare la fase se non è possibile verificare l'isolamento.

## Sequenza dei checkpoint di approvazione

1. **CP0 — Approvazione del piano:** confermare target e solution prima di attività operative.
2. **CP2 — Fase 2:** approvare dati sintetici, eventuali metadata, comandi e rollback.
3. **CP3 — Fase 3:** approvare Case, coda, Knowledge e configurazioni Customer Service.
4. **CP4 — Fase 4:** approvare processo e configurazione Field Service, risorse e booking.
5. **CP5 — Fase 5:** approvare dataset e percorso end-to-end; procedere solo se i prerequisiti sono soddisfatti.
6. **CP6 — Fase 6 opzionale:** considerare Power Pages solo dopo test E2E positivo e approvazione separata dei controlli di sicurezza.

## Stima complessiva

- **Core (Fasi 2–5):** 12–20 ore secondo le stime per fase; il README indica 13–22 ore complessive con margine di 4–6 ore.
- **Power Pages opzionale:** ulteriori 5–8 ore.
- Le stime non includono attese per licenze, accessi, pubblicazione o risoluzione di problemi ambientali.

