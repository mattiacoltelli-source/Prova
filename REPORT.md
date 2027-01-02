# Report accuratezza — aggiornato al 2027-01-02T01:12:01.708588+00:00

**Previsioni valutate: 331 — accuratezza complessiva: 38.1%**

## Per asset / orizzonte

| Asset | Orizzonte | N | Accuratezza |
|---|---|---|---|
| AAPL | 1d | 55 | 43.6% |
| AAPL | 1m | 30 | 33.3% |
| AAPL | 7d | 28 | 53.6% |
| AMD | 1d | 36 | 33.3% |
| AMD | 1m | 11 | 9.1% |
| AMD | 7d | 9 | 33.3% |
| MU | 1d | 31 | 45.2% |
| MU | 1m | 9 | 11.1% |
| MU | 7d | 8 | 12.5% |
| NVDA | 1d | 56 | 42.9% |
| NVDA | 1m | 30 | 40.0% |
| NVDA | 7d | 28 | 32.1% |

## Matrice di confusione (predetto vs reale, tutti gli asset/orizzonti)

| Predetto \ Reale | UP | DOWN | FLAT |
|---|---|---|---|
| UP | 19 | 31 | 44 |
| DOWN | 10 | 9 | 9 |
| FLAT | 52 | 59 | 98 |

## Calibrazione (confidence dichiarata vs accuratezza reale)

| Fascia confidence | N | Accuratezza |
|---|---|---|
| bassa (0-49) | 255 | 35.3% |
| media (50-74) | 65 | 46.2% |
| alta (75-100) | 11 | 54.5% |

## Probabilità (Brier Score, Log Loss)

- Brier Score: **0.6677** (n=259; range 0-2, più basso è meglio)
- Log Loss: **1.1026** (n=259; più basso è meglio)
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
| v3 | 127 | 34.6% |

## Confronto con baseline naive

- Random (3 classi equiprobabili): 33.3%
- Persistenza (ripete l'ultimo esito reale osservato): 50.8% (n=319)
- Classe più frequente (frequenza storica su decenni di prezzi, pesata sullo stesso mix asset/orizzonte): 44.4% (n=331)
- Chronos-Bolt-tiny (Amazon, open-source — previsione numerica pura su serie storiche, zero news/macro/fondamentali): 39.9% (n=153)
- **Agente AI: 38.1%**

> La baseline "classe più frequente" è la più dura delle tre: è
> l'accuratezza di chi prevede sempre la stessa classe senza
> guardare né prezzi né notizie. Batterla è il minimo perché
> l'agente stia aggiungendo qualcosa. Dettaglio per asset e
> orizzonte in `data/baseline.json` (rigenerabile con
> `python -m src.baseline_run`).

