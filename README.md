# pagine-agent (copia per Anna Cibotti)

Pubblica post programmati sulla pagina Facebook di Anna Cibotti. Gira su GitHub Actions ogni 10 minuti.

## Come funziona

- Il registro (`reg2026.csv`) e i media (`Images`, `Video`, `Text`) stanno su Google Drive, in una cartella per pagina.
- Un post esce solo se nel registro la colonna `APPROVATO` vale `sì`, e l'orario `ORA` è passato.
- Lo stato di ogni post sta in `state/<TAG>.json`, committato dopo ogni ciclo: nessun post esce due volte.
- Se un post è in ritardo di più di 30 minuti rispetto all'orario, viene saltato.
- Se un post fallisce, si ritenta dopo 30 minuti, solo nello stesso giorno.

## Configurazione da completare

Prima del primo avvio vanno sostituiti i valori `DA_IMPOSTARE` in `config/pages.json`: ID della pagina e ID della cartella Drive.

Segreti (Settings → Secrets and variables → Actions):
- `FB_TOKEN_AC`: token di Pagina
- `GDRIVE_SA_JSON`: chiave JSON del service account Google
- `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`: avvisi (opzionali)

## Prove in locale

```
pip install -r requirements.txt pytest
python -m pytest -q
python -m pagine_agent --local-root <cartella> --only A-C --dry-run --now 2026-11-26T19:30:00+01:00
```

`<cartella>` deve contenere una sottocartella `A-C/` con `reg2026.csv`, `Images/`, `Video/`, `Text/`. Le prove con `--dry-run` non pubblicano e non scrivono lo stato.
