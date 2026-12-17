# Power Pages: SOLO dopo il percorso interno funzionante

1. Verifica disponibilità sito, autenticazione esterna, licenze e permessi.
2. Crea/riutilizza sito `COPAN Post-Sales Demo` con pagine Home, My Assets, New Support Request, My Cases, Case Details.
3. Configura web role `Copan Customer` e `Copan Distributor` e table permissions su Contact/Account e relazioni. Non basare la segregazione su filtri UI.
4. Cliente Hospital X: può creare/vedere i propri case e asset; Distributore A: solo record dei clienti autorizzati; Distributore B: test negativo.
5. Selezione asset: deve essere validata server-side rispetto al contatto/account, non soltanto filtrata nel form.
6. Form Case o tabella di richiesta intermedia, a seconda delle limitazioni di permessi e lookup riscontrate.
7. Testa creazione reale del Case e aggiornamento stato visibile dal portale.

**Stop rule:** se il portale compromette i test del percorso Customer Service → Field Service, interrompere e mostrare solo il percorso interno.
