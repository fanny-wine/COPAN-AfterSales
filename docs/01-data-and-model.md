# Dati sintetici e modello

## Anagrafiche
- Account: Copan WASP (HQ), Copan Diagnostics (USA), Distributore A, Distributore B, Hospital X, Cliente Y, Cliente Z.
- Hospital X servito da Distributore A. Contratto B2B GOLD (Copan → Distributore A); B2C PLATINUM (Distributore A → Hospital X).
- Asset principale: WASPLab `WL-12345`, stato `Routine`, presso Hospital X, servito da Distributore A.
- Gerarchia: WASPLab → WASP, Incubatore 1, Incubatore 2, Conveyor, Server WCU, PhenoMATRIX; Colibrì collegato. Seriali figli inventati, etichettati sintetici.
- Risorse complete previste: 6 FSE e 2 LAS, 2 territori, certificazioni WASP/WASPLab/Colibrì, un'assenza e booking preesistente. Minimo per lunedì: 2 FSE e 1 LAS.
- Ricambi mock: `INC-MOCK-01` Incubator replacement kit; magazzini HQ, locale e furgone, quantità dimostrative.

## Oggetti da riutilizzare
Account, Contact, Product, Customer Asset, Functional Location, Case (incident), Work Order, Bookable Resource, Bookable Resource Booking, SLA, Entitlement, Knowledge Article. **Verificare nomi logici e attributi nell'ambiente**.

## Estensioni solo se necessarie
- Case: riferimento Customer Asset, Alarm Code, Issue Area, Issue Type, Copan Process Status, Distributor, ERP Mock Reference.
- Customer Asset: Distributor, Copan Lifecycle Status (solo se assenti).
- Work Order: ERP Mock Status / Reference (solo se utili).
- Tabella `copandemo_erpmockevent`: Event Type, Related Case, Related WO, Product, Quantity, Status, Mock Document Number, Timestamp. Non rappresenta F&O reale.

## Record dimostrativo
Case: `Incubator alarm on WASPLab WL-12345`; categoria Technical; priorità High; descrizione `Incubator 2 not responding; remote reset unsuccessful`; cliente Hospital X; asset WL-12345; escalation Copan; intervento onsite richiesto. Non creare date SLA retroattive per simulare successi.
