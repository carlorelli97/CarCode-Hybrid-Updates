# CarCode-Hybrid-Updates

Canale di aggiornamento dedicato alla linea **CarCode Hybrid** (icone con base rossa), separato dalla linea Classic.

## Regole del canale

- Repository **pubblico**: chiunque può vedere le release e scaricare i pacchetti di installazione e aggiornamento della linea Hybrid. Per usare le applicazioni serve comunque la licenza aziendale CarCode e l’attivazione prevista: scaricare un pacchetto non attiva il programma.
- Lo sviluppo resta **in locale**; qui arrivano solo i pacchetti Hybrid pronti e verificati, quando Carlo lo decide.
- Nessuna GitHub Action per Hybrid.
- Ogni versione ha nome file unico e numero di versione univoco.
- Le installazioni Hybrid sono indipendenti da quelle Classic: cartelle, dati e aggiornamenti separati.
- L Attivatore resta unico e blu per entrambe le linee; qui non viene distribuito.

## Struttura

- `canale/manifest.json` — elenco delle app Hybrid e delle versioni correnti del canale.
- `windows/` — aggiornamenti CarCode Windows Hybrid.
- `scanner/` — aggiornamenti CarCode Scanner Hybrid.
- `pack/` — aggiornamenti CarCode Pack Hybrid.
- `supervisor/` — aggiornamenti CarCode Supervisor Hybrid (Windows e Android).

Base creata il 2026-12-17 su decisione di Carlo Relli.
