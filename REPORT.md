# Report accuratezza — aggiornato al 2026-12-23T10:44:56.235247+00:00

**Previsioni valutate: 295 — accuratezza complessiva: 35.3%**

## Per asset / orizzonte

| Asset | Orizzonte | N | Accuratezza |
|---|---|---|---|
| AAPL | 1d | 48 | 41.7% |
| AAPL | 1m | 30 | 33.3% |
| AAPL | 7d | 26 | 57.7% |
| AMD | 1d | 29 | 20.7% |
| AMD | 1m | 11 | 9.1% |
| AMD | 7d | 7 | 28.6% |
| MU | 1d | 24 | 41.7% |
| MU | 1m | 9 | 11.1% |
| MU | 7d | 6 | 0.0% |
| NVDA | 1d | 49 | 38.8% |
| NVDA | 1m | 30 | 40.0% |
| NVDA | 7d | 26 | 30.8% |

## Matrice di confusione (predetto vs reale, tutti gli asset/orizzonti)

| Predetto \ Reale | UP | DOWN | FLAT |
|---|---|---|---|
| UP | 19 | 30 | 42 |
| DOWN | 10 | 8 | 8 |
| FLAT | 48 | 53 | 77 |

## Calibrazione (confidence dichiarata vs accuratezza reale)

| Fascia confidence | N | Accuratezza |
|---|---|---|
| bassa (0-49) | 219 | 31.1% |
| media (50-74) | 65 | 46.2% |
| alta (75-100) | 11 | 54.5% |

## Probabilità (Brier Score, Log Loss)

- Brier Score: **0.6775** (n=223; range 0-2, più basso è meglio)
- Log Loss: **1.1169** (n=223; più basso è meglio)
- Riferimento "non informativo" (probabilità sempre 33.3%/33.3%/33.3%): Brier 0.667, Log Loss 1.099 — l'agente deve fare meglio di questo per aggiungere valore.
- 72 previsioni valutate sono precedenti all'introduzione delle probabilità (2026-09-18) ed escluse da queste due metriche.

## Accuratezza per versione del prompt

Cambiare il prompt cambia l'esperimento: un unico numero di accuratezza
sopra versioni diverse nasconderebbe l'effetto del cambio. Le versioni sono
descritte in `src/config.py` (`PROMPT_VERSION`).

| Versione | N | Accuratezza |
|---|---|---|
| v1 | 66 | 48.5% |
| v2 | 138 | 36.2% |
| v3 | 91 | 24.2% |

## Confronto con baseline naive

- Random (3 classi equiprobabili): 33.3%
- Persistenza (ripete l'ultimo esito reale osservato): 50.2% (n=283)
- Classe più frequente (frequenza storica su decenni di prezzi, pesata sullo stesso mix asset/orizzonte): 44.2% (n=295)
- Chronos-Bolt-tiny (Amazon, open-source — previsione numerica pura su serie storiche, zero news/macro/fondamentali): 34.7% (n=121)
- **Agente AI: 35.3%**

> La baseline "classe più frequente" è la più dura delle tre: è
> l'accuratezza di chi prevede sempre la stessa classe senza
> guardare né prezzi né notizie. Batterla è il minimo perché
> l'agente stia aggiungendo qualcosa. Dettaglio per asset e
> orizzonte in `data/baseline.json` (rigenerabile con
> `python -m src.baseline_run`).

