# Test e criteri go/no-go

- [ ] Ambiente e solution corretti, nessun componente preesistente modificato senza approvazione.
- [ ] Account Hospital X e Distributore A coerenti.
- [ ] Customer Asset WL-12345 presente e collegato al Case.
- [ ] Case apribile in Customer Service, coda e knowledge consultabili.
- [ ] Entitlement e SLA funzionano se dichiarati live.
- [ ] Work Order collegato a Case e Asset.
- [ ] Booking presente su Schedule Board e risorsa corretta.
- [ ] Work Order completabile con task e ore; ricambio se previsto.
- [ ] Eventuale report accessibile.
- [ ] F&O mock marcato chiaramente, nessun connettore reale.
- [ ] Test percorso live dall'inizio alla fine senza interventi manuali nascosti.
- [ ] Screenshot/record di backup per ciascun passaggio critico.
- [ ] Se portale: cliente vede solo i propri dati, Distributore B non vede quelli di A.

**Go:** percorso Case → WO → Booking → Completion affidabile. **No-go:** record non collegati, permessi errati, rischio modifica dati non demo.
