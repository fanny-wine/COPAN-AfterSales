# Field Service: istruzioni

1. Verifica app Field Service, Customer Asset, Work Order, Incident Type, Schedule Board, Bookable Resources e funzionalità Case-to-Work-Order disponibili.
2. Configura Incident Type `Incubator Failure` con task diagnostica e sostituzione; aggiungi prodotto ricambio demo solo se utile.
3. Dal Case `Incubator alarm on WASPLab WL-12345`, usa il processo standard di conversione in Work Order, **se presente**. Se assente, crea manualmente WO e collega esplicitamente Case e Customer Asset; dichiara la differenza in demo.
4. Verifica Customer Asset, Service Account, Incident Type, priorità e durata sul WO.
5. Configura 2 FSE + 1 LAS, competenze WASPLab e territorio; calendario lavorativo, una risorsa occupata e un'assenza dimostrativa.
6. Genera Resource Requirement, apri Schedule Board, usa Schedule Assistant se configurato, prenota FSE idoneo. In alternativa booking manuale.
7. Esegui WO: aggiorna booking status, registra task, ore e prodotto consumato; completa il WO. Mobile solo se installata e testata.
8. Service report/firma solo se soluzione di reporting disponibile; altrimenti mostra un allegato dimostrativo chiaramente etichettato.
9. Crea evento F&O mock con riferimento al WO, ricambio, quantità e documento `DEMO-ERP-001` senza connessioni ERP.

**Checkpoint:** Case e WO collegati, booking visibile, completamento e consumi dimostrabili; nessun dato F&O reale.
