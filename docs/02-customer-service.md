# Customer Service: istruzioni

1. Apri la solution dedicata e verifica l'app Customer Service workspace, tabella Case, ruoli, code, knowledge e gestione SLA/entitlement.
2. Crea/riutilizza account, contatto, asset e un case sintetico; associa Hospital X e WL-12345. Se il lookup asset non è disponibile, valuta un campo dedicato nella solution.
3. Predisponi coda `COPAN Demo - Service Support`; assegna il Case manualmente se il routing automatico richiede troppo tempo.
4. Crea articolo KB `WASPLab - Incubator Alarm Troubleshooting` con procedura sintetica: verificare allarme, connessione, tentativo reset, escalation onsite. Pubblica solo nell'ambito demo.
5. Se già supportato/configurabile: entitlement PLATINUM, SLA First Response 30 minuti (60 minuti eccezione cliente) e resolution KPI. Verifica calendario, condizioni e attivazione; non promettere tutti i KPI Copan come nativi.
6. Mostra timeline, attività, knowledge, copertura e passaggio a Field Service.
7. Per stati Copan usare un campo custom di processo invece di alterare indiscriminatamente statuscode/statecode.

**Checkpoint:** aprire il Case in Customer Service, identificare account, asset, coda, attività e knowledge. Documentare screenshot e record ID in un log locale non committato.
