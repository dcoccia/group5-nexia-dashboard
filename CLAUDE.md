# CLAUDE.md — Istruzioni per Claude Code

## Contesto del progetto

Questo è un MVP di una **dashboard di dynamic pricing per il consumer lending** di Nexia Group, un gruppo bancassicurativo europeo. Il progetto è un prototipo da presentare al board di Nexia per dimostrare le capacità di GFT.

La dashboard è destinata al **team pricing interno di Nexia Banking** e deve mostrare: KPI del portafoglio, distribuzione del pricing, richieste recenti, e capacità di simulazione.

Il progetto parte da una **pagina vuota**. Il team chiederà di costruire la dashboard passo dopo passo. Usa la style guide Nexia configurata in Tailwind e i mock data in `/src/data/`.

## Stack tecnologico

- **React 18** con TypeScript
- **Vite** come bundler
- **Tailwind CSS** per lo styling — i colori e la style guide Nexia sono già configurati in `tailwind.config.js`
- **Recharts** per i grafici
- **Lucide React** per le icone
- **Mock data** in `/src/data/` — nessun backend, nessuna API

## Comandi

- `npm run dev` — avvia il dev server e apre la preview nel browser
- `npm run build` — build di produzione

## Struttura del progetto

```
src/
  data/             # Mock data JSON (già popolati)
    portfolio.json  # KPI aggregati + serie storica 12 mesi
    requests.json   # Ultime 50 richieste di pricing
    segments.json   # Distribuzione per 5 fasce di rischio
    simulation.json # Parametri baseline per simulatore what-if
  App.tsx           # Entry point — pagina vuota, da costruire
  main.tsx          # Bootstrap React + Tailwind
tailwind.config.js  # Style guide Nexia (colori, font, spaziature)
```

Il team costruirà componenti e pagine a partire da `App.tsx`. Claude Code può creare nuovi file e cartelle secondo necessità.

## Mock data disponibili

I file in `/src/data/` contengono dati fittizi realistici:

- **portfolio.json** — Dati aggregati del portafoglio: posizioni attive, valore totale, tasso medio, margine, NPL ratio, conversion rate, con serie storica mensile degli ultimi 12 mesi
- **requests.json** — Ultime 50 richieste di pricing: ID cliente, importo richiesto, durata, risk score (0-100), tasso proposto (TAN), canale (digitale/filiale/agente), stato (approvato/rifiutato/in attesa), timestamp
- **segments.json** — Distribuzione per segmento di rischio (5 fasce): numero clienti, tasso medio, volume, margine, NPL rate per fascia
- **simulation.json** — Parametri base per il simulatore what-if: formule semplificate per calcolare impatto su margine e volume al variare di tasso base e soglia di rischio

## Linee guida di design

### Colori Nexia
- Primary: `#1B3A5C` (blu scuro)
- Accent: `#4A90D9` (blu medio)
- Success: `#27AE60`
- Warning: `#F39C12`
- Danger: `#E74C3C`
- Background: `#F8FAFC`
- Card background: `#FFFFFF`

Questi colori sono già configurati in `tailwind.config.js` come `nexia-primary`, `nexia-accent`, ecc.

### Stile visivo
- **Pulito e professionale** — è una dashboard bancaria, non un'app consumer
- **Densità informativa alta** — i dirigenti vogliono vedere molti dati in poco spazio
- **Tipografia chiara** — testi leggibili, numeri ben formattati con separatori delle migliaia
- **Responsive** — deve funzionare bene su un laptop (1366px) e su un monitor esterno (1920px)
- Bordi arrotondati (rounded-lg), ombre leggere (shadow-sm), spaziatura generosa

### Formattazione numeri
- Importi: `€12.500` con separatore migliaia
- Percentuali: `7,2%` con virgola decimale (formato italiano)
- Tassi: mostrare sempre 2 decimali
- Variazioni: con freccia su/giù e colore (verde positivo, rosso negativo)

## Cosa NON fare

- Non creare un backend o API — usa solo i mock data in `/src/data/`
- Non installare nuove dipendenze senza che il team lo chieda
- Non cambiare lo stack tecnologico
- Non modificare `tailwind.config.js` — la style guide Nexia è già configurata
- Non creare un'applicazione troppo complessa — meglio poche componenti fatte bene che molte incomplete
