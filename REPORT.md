# Report accuratezza — aggiornato al 2026-12-25T10:59:04.207867+00:00

**Previsioni valutate: 307 — accuratezza complessiva: 36.5%**

## Per asset / orizzonte

| Asset | Orizzonte | N | Accuratezza |
|---|---|---|---|
| AAPL | 1d | 50 | 42.0% |
| AAPL | 1m | 30 | 33.3% |
| AAPL | 7d | 27 | 55.6% |
| AMD | 1d | 31 | 22.6% |
| AMD | 1m | 11 | 9.1% |
| AMD | 7d | 8 | 37.5% |
| MU | 1d | 26 | 46.2% |
| MU | 1m | 9 | 11.1% |
| MU | 7d | 7 | 14.3% |
| NVDA | 1d | 51 | 39.2% |
| NVDA | 1m | 30 | 40.0% |
| NVDA | 7d | 27 | 33.3% |

## Matrice di confusione (predetto vs reale, tutti gli asset/orizzonti)

| Predetto \ Reale | UP | DOWN | FLAT |
|---|---|---|---|
| UP | 19 | 30 | 42 |
| DOWN | 10 | 9 | 8 |
| FLAT | 52 | 53 | 84 |

## Calibrazione (confidence dichiarata vs accuratezza reale)

| Fascia confidence | N | Accuratezza |
|---|---|---|
| bassa (0-49) | 231 | 32.9% |
| media (50-74) | 65 | 46.2% |
| alta (75-100) | 11 | 54.5% |

## Probabilità (Brier Score, Log Loss)

- Brier Score: **0.6727** (n=235; range 0-2, più basso è meglio)
- Log Loss: **1.1097** (n=235; più basso è meglio)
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
| v3 | 103 | 29.1% |

## Confronto con baseline naive

- Random (3 classi equiprobabili): 33.3%
- Persistenza (ripete l'ultimo esito reale osservato): 49.5% (n=295)
- Classe più frequente (frequenza storica su decenni di prezzi, pesata sullo stesso mix asset/orizzonte): 44.3% (n=307)
- Chronos-Bolt-tiny (Amazon, open-source — previsione numerica pura su serie storiche, zero news/macro/fondamentali): 35.7% (n=129)
- **Agente AI: 36.5%**

> La baseline "classe più frequente" è la più dura delle tre: è
> l'accuratezza di chi prevede sempre la stessa classe senza
> guardare né prezzi né notizie. Batterla è il minimo perché
> l'agente stia aggiungendo qualcosa. Dettaglio per asset e
> orizzonte in `data/baseline.json` (rigenerabile con
> `python -m src.baseline_run`).

