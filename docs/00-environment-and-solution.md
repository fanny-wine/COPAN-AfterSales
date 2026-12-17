# Ambiente e solution di lavoro

## Target confermato

- **Ambiente Dataverse:** `https://hpsitaly-health.crm4.dynamics.com`
- **Profilo PACX:** `HPSItalyHealth`
- **Solution (Unique Name):** `COPAN`
- **Nome visualizzato:** `COPAN`
- **Versione rilevata:** `1.0.0.0`
- **Solution ID:** `0d431f91-3ff9-f111-a2d0-000d3a4692af`
- **Conferma utente e verifica:** 16 dicembre 2026

## Verifica del contesto

Prima di operazioni Dataverse, verificare che il profilo PACX attivo sia quello corretto:

```powershell
pacx auth list
pacx auth select --name HPSItalyHealth
pacx solution component list --solution COPAN --format Json
```

Il profilo PAC attivo rilevato in precedenza puntava a un altro ambiente e non aveva accesso a questo target. Non usare quel profilo per operazioni su `COPAN`; riallineare prima l'autenticazione PAC e verificarne l'accesso.

## Guardrail

- Operare esclusivamente nell'ambiente e nella solution indicati sopra.
- Le verifiche di esistenza eseguite finora sono read-only; non sono state modificate solution o componenti Dataverse.
- Prima di qualsiasi modifica, presentare comandi, componenti coinvolti, dipendenze e rollback e ottenere approvazione esplicita.
- Non creare una solution, installare applicazioni o alterare componenti esistenti senza approvazione.
- Non inserire credenziali o segreti in questo documento.
