# KAISER · report paper trading

Aggiornato: 2026-12-16 07:16 UTC · in esecuzione da 23.4 giorni · 990 run

| | |
|---|---|
| Equity | **5.9130 SOL** (-1.5% dal capitale iniziale di 6 SOL) |
| Cassa | 5.9130 SOL |
| Trade chiusi | 20 |
| Win rate | 30% |
| P&L realizzato | -0.0870 SOL (~$-4.78) |
| Media vincite / perdite | +24.6% / -15.6% |
| Profit factor | 0.67 |
| Circuit breaker | no |

## Posizioni aperte
_nessuna_

## Test ingresso rapido (solo paper, quotazioni Jupiter)
Ipotesi: comprare 5 secondi dopo la creazione, tenere 30 secondi, vendere. Un token su 3, 0.05 SOL a operazione. Serie 2 dal 2026-11-22 11:02 UTC.
Regola decisa in anticipo: almeno 300 operazioni, netto medio >= +3% e limite inferiore dell'intervallo al 95% sopra zero.

| | |
|---|---|
| Esito | **non passa** (302 di 300 operazioni) · test concluso, non raccoglie piu |
| Netto medio per operazione | -22.1% (intervallo -31.2% / -13.0%) |
| Mediana / operazioni in utile | -14.3% / 12.6% |
| Quota dei guadagni dall'1% migliore | 50% |
| Token campionati / con rotta di acquisto | 303 / 302 (99.7%) |
| Tempo per ottenere la quotazione (mediana / 90%) | 5.0 s / 5.1 s |
| Senza rotta in acquisto / in vendita (perdita totale) | 1 / 40 |
| Motivi dell'assenza di rotta (Jupiter) | sell:NO_ROUTES_FOUND: 40; buy:NO_ROUTES_FOUND: 1 |
| Vendite riuscite solo con la rotta non limitata | 0 |
| Errori di rete (acquisto / vendita) / interrotte a fine run | 0 / 0 / 0 |

## Token migrati: costo reale e rendimento (solo paper, quotazioni Jupiter)
Si compra 0.1 SOL quando la curva si completa e si quota la vendita ogni 30 s per 15 minuti. Serie 1 dal 2026-11-22 15:13 UTC.
Regola decisa in anticipo: orizzonte 300 s (gli altri sono solo descrittivi), almeno 300 token, netto medio >= +3% e limite inferiore al 95% sopra zero.

| | |
|---|---|
| Esito | **in corso** (4 di 300 token) |
| Costo del giro (vendita subito dopo l'acquisto) | -12.9% (intervallo -30.8% / +5.1%), mediana -3.8%, in utile 0%, senza rotta 0 su 4 |
| Netto a 60 s | -16.2% (intervallo -70.9% / +38.5%), mediana +7.4%, in utile 50%, senza rotta 0 su 4 |
| Netto a 300 s (primario) | -8.8% (intervallo -76.9% / +59.2%), mediana -1.5%, in utile 50%, senza rotta 0 su 4 |
| Netto a 900 s | n/d (0) |
| Impatto di prezzo in acquisto (mediana) / ritardo del lettore (mediana) | 6.53% / 7.8 s |
| Curve completate viste / acquistate / senza rotta / coda piena / interrotte | 4 / 4 / 0 / 0 / 0 |

## Le tue decisioni: prese e scartate
Il paper e' il registro di cio' che decidi sugli avvisi di Telegram. Con Prendo si apre subito una posizione paper con le uscite impostate (netto di impatto, commissioni e priority fee); con Scarto si simula la stessa uscita con costi stimati dalla liquidita', per vedere cosa avresti ottenuto. Non c'e' nessun bot a parte.
Regola decisa in anticipo, sui tuoi Prendo chiusi: almeno 50, netto medio >= +3% con limite inferiore del 95% sopra zero. Il confronto con gli Scarto e' solo descrittivo.
Il conteggio parte dal 2026-11-23 09:12 UTC (primo run con id unici e senza blocco per slippage): le decisioni precedenti restano nel registro ma non contano.
Diagnosi dei prezzi: 4 trade chiusi con le letture registrate, 0 con almeno un cambio di pool, scarto massimo tra pool 0%.

| | |
|---|---|
| Esito | **in corso** |
| Prendo chiusi | 20 di 50, netto medio -3.6% (intervallo -14.2% / +7.0%), in utile 30% |
| Scarto simulati chiusi | 0; ancora aperti 0 |
| Prendo meno Scarto (limite inferiore) | n/d |
| Avvisi senza risposta | 60 |

## Coin di fascia alta e ricerca sui creatori
Il Radar guarda le Coin da 500000 dollari di market cap in su. Per ognuna si risale al creatore e si registra la market cap: una Coin e' «raddoppiata» se supera il doppio della prima lettura in fascia. Il profilo del creatore compare nell'avviso.
Memoria: 637494 lanci noti, 88149 creatori; 319 Coin in fascia alta viste (220 creatori), 93 raddoppiate (59 creatori). Creatore trovato: tabella 30, richiesta esterna 0, sconosciuto 0.
Richieste esterne per il creatore: nessuna ancora.

| Fascia | Avvisi | Prendo / Scarto | Tuoi trade chiusi | Netto medio |
|---|---|---|---|---|
| 500K-1M | 55 | 0 / 0 | 19 | -2.7% |
| 1M-2M | 5 | 0 / 0 | 1 | -19.6% |
| 2M+ | 0 | 0 / 0 | 0 | n/d |

Coin di fascia alta viste (diverse) e con punteggio sufficiente per l'avviso, per giorno: 12-13: 8 / 8; 12-14: 12 / 10; 12-15: 13 / 10; 12-16: 5 / 4.

## Uscite per motivo
| Motivo | Trade | P&L SOL |
|---|---|---|
| Stop loss | 11 | -0.2312 |
| Chiusura manuale (app) | 8 | +0.0696 |
| Trailing stop | 1 | +0.0746 |

## Ultimi 25 trade
| Token | Score | Esito | P&L SOL | Picco | Prezzo allo scatto | Motivo | Durata |
|---|---|---|---|---|---|---|---|
| $Suzy | 55 | -15.6% | -0.0187 | +0% | -22% | Stop loss | 2m |
| $Claude | 57 | -4.4% | -0.0053 | +321% | -99% | Stop loss | 42m |
| $Elfball | 86 | -7.9% | -0.0095 | +0% | -32% | Stop loss | 1m |
| $Hoppy | 86 | -8.1% | -0.0097 | +4% | +4% | Chiusura manuale (app) | 0m |
| $MemeStonks | 86 | -39.8% | -0.0482 | +22% | -31% | Stop loss | 3m |
| $Pompompurin | 86 | -45.1% | -0.0551 | +85% | -32% | Stop loss | 15m |
| $PPK | 86 | -14.2% | -0.0173 | +0% | -31% | Stop loss | 1m |
| $Pompom | 58 | -21.3% | -0.0262 | +8% | -20% | Stop loss | 36m |
| $LENDR | 58 | +13.3% | +0.0163 | +26% | +14% | Chiusura manuale (app) | 6m |
| $MIM | 86 | -2.0% | -0.0024 | +0% | -36% | Stop loss | 1m |
| $PORTAL | 68 | -1.1% | -0.0014 | +0% | -30% | Stop loss | 0m |
| $BASKET | 72 | +14.3% | +0.0176 | +18% | +18% | Chiusura manuale (app) | 4m |
| $4CHAN | 56 | -19.6% | -0.0241 | +0% | -13% | Chiusura manuale (app) | 7m |
| $cateball | 81 | +61.4% | +0.0746 | +111% | +54% | Trailing stop | 13m |
| $JENSEN | 84 | -15.5% | -0.0189 | +14% | -27% | Stop loss | 2m |
| $Tribe | 86 | +7.5% | +0.0092 | +11% | -7% | Chiusura manuale (app) | 1m |
| $JENSEN | 86 | +21.7% | +0.0263 | +0% | -0% | Chiusura manuale (app) | 1m |
| $HUANG | 86 | -0.8% | -0.0009 | +14% | +14% | Chiusura manuale (app) | 1m |
| $JENSEN | 83 | +29.1% | +0.0350 | +17% | -4% | Chiusura manuale (app) | 4m |
| $SIDOOR | 64 | -23.3% | -0.0282 | +4% | -20% | Stop loss | 11m |

## Ultimi eventi
```
07:16:09 ORACLE   319 raccolti, 250 analizzati, 0 BUY, 248 veto
07:15:47 ORACLE   314 raccolti, 247 analizzati, 0 BUY, 245 veto
07:15:26 ORACLE   312 raccolti, 243 analizzati, 0 BUY, 241 veto
07:15:05 ORACLE   295 raccolti, 222 analizzati, 0 BUY, 220 veto
07:14:43 ORACLE   288 raccolti, 213 analizzati, 0 BUY, 211 veto
07:14:22 ORACLE   285 raccolti, 213 analizzati, 0 BUY, 211 veto
07:14:00 ORACLE   265 raccolti, 204 analizzati, 0 BUY, 202 veto
07:13:39 ORACLE   258 raccolti, 192 analizzati, 0 BUY, 190 veto
07:13:18 ORACLE   254 raccolti, 183 analizzati, 1 BUY, 181 veto
07:12:57 ORACLE   231 raccolti, 165 analizzati, 0 BUY, 163 veto
07:12:36 ORACLE   221 raccolti, 154 analizzati, 0 BUY, 152 veto
07:12:16 ORACLE   219 raccolti, 154 analizzati, 1 BUY, 152 veto
07:11:54 ORACLE   198 raccolti, 140 analizzati, 1 BUY, 138 veto
07:11:33 ORACLE   193 raccolti, 127 analizzati, 1 BUY, 125 veto
07:11:12 ORACLE   191 raccolti, 126 analizzati, 1 BUY, 124 veto
07:11:11 KAISER   parametri dall'app: scanSec 30→15, minScore 68→63, sizePct 5→2, maxPos 3→1, slippageBps 300→200, prioritySOL 0.0005→0.001, cooldownMin 10→5, sl 25→30, tp1 40→60, tp1Sell 50→100, timeStopMin 45→5, minLiq 40000→50000, minAgeMin 5→1, srcGmgnTrenches false→true, rugLiqDrop 45→30, realApprove true→false, maxMcap 50000000→2000000, gmgnInterval 1h→1m, maxAgeH 720→72, minTxH1 40→50, entryGapSec 60→120, semiAuto spento→avvisi e paper
07:11:11 SCOUT    token giovani: collegato a RPC mainnet.helius-rpc.com
07:11:11 KAISER   run #990 · 0 posizioni · equity 5.9130 SOL · GMGN spenta (nessuna chiave) · Grok off
07:11:11 CREATORI memoria: 637385 lanci, 88137 creatori, 319 Coin in fascia alta
07:10:51 SCRIBE   fine run · trade 20 · win 30% · P&L -0.0870 SOL · equity 5.9130 SOL
07:10:47 ORACLE   360 raccolti, 288 analizzati, 1 BUY, 286 veto
07:10:26 ORACLE   360 raccolti, 287 analizzati, 1 BUY, 285 veto
07:10:04 ORACLE   360 raccolti, 284 analizzati, 0 BUY, 282 veto
07:09:42 ORACLE   360 raccolti, 286 analizzati, 0 BUY, 284 veto
07:09:20 ORACLE   360 raccolti, 284 analizzati, 0 BUY, 282 veto
07:08:58 ORACLE   360 raccolti, 289 analizzati, 0 BUY, 287 veto
07:08:36 ORACLE   360 raccolti, 291 analizzati, 0 BUY, 289 veto
07:08:14 ORACLE   360 raccolti, 289 analizzati, 0 BUY, 287 veto
07:07:52 ORACLE   360 raccolti, 293 analizzati, 0 BUY, 291 veto
07:07:31 ORACLE   360 raccolti, 293 analizzati, 0 BUY, 291 veto
07:07:08 ORACLE   360 raccolti, 288 analizzati, 0 BUY, 286 veto
07:06:46 ORACLE   360 raccolti, 290 analizzati, 0 BUY, 288 veto
07:06:24 ORACLE   360 raccolti, 290 analizzati, 0 BUY, 288 veto
07:06:02 ORACLE   360 raccolti, 288 analizzati, 0 BUY, 286 veto
07:05:39 ORACLE   360 raccolti, 287 analizzati, 0 BUY, 285 veto
07:05:18 ORACLE   360 raccolti, 275 analizzati, 0 BUY, 273 veto
07:04:56 ORACLE   360 raccolti, 274 analizzati, 0 BUY, 272 veto
07:04:34 ORACLE   360 raccolti, 278 analizzati, 0 BUY, 276 veto
07:04:12 ORACLE   360 raccolti, 279 analizzati, 0 BUY, 277 veto
07:03:50 ORACLE   360 raccolti, 277 analizzati, 0 BUY, 275 veto
```

Regole attive: config.json su questo branch. Solo paper trading.
