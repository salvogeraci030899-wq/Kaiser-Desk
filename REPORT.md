# KAISER · report paper trading

Aggiornato: 2026-11-29 18:38 UTC · in esecuzione da 6.9 giorni · 517 run

| | |
|---|---|
| Equity | **5.9317 SOL** (-1.1% dal capitale iniziale di 6 SOL) |
| Cassa | 5.9317 SOL |
| Trade chiusi | 19 |
| Win rate | 32% |
| P&L realizzato | -0.0683 SOL (~$-4.94) |
| Media vincite / perdite | +24.6% / -15.6% |
| Profit factor | 0.72 |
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
Diagnosi dei prezzi: 3 trade chiusi con le letture registrate, 0 con almeno un cambio di pool, scarto massimo tra pool 0%.

| | |
|---|---|
| Esito | **in corso** |
| Prendo chiusi | 19 di 50, netto medio -2.9% (intervallo -14.0% / +8.2%), in utile 31.6% |
| Scarto simulati chiusi | 3, netto medio -38.0% (intervallo -102.1% / +26.1%), in utile 33.3%; ancora aperti 0 |
| Prendo meno Scarto (limite inferiore) | +35.0% (-30.0%) |
| Avvisi senza risposta | 53 |

## Coin di fascia alta e ricerca sui creatori
Il Radar guarda le Coin da 500000 dollari di market cap in su. Per ognuna si risale al creatore e si registra la market cap: una Coin e' «raddoppiata» se supera il doppio della prima lettura in fascia. Il profilo del creatore compare nell'avviso.
Memoria: 364397 lanci noti, 63140 creatori; 122 Coin in fascia alta viste (104 creatori), 44 raddoppiate (36 creatori). Creatore trovato: tabella 28, richiesta esterna 0, sconosciuto 0.
Richieste esterne per il creatore: nessuna ancora.

| Fascia | Avvisi | Prendo / Scarto | Tuoi trade chiusi | Netto medio |
|---|---|---|---|---|
| 500K-1M | 53 | 4 / 2 | 18 | -2.0% |
| 1M-2M | 7 | 0 / 1 | 1 | -19.6% |
| 2M+ | 0 | 0 / 0 | 0 | n/d |

Coin di fascia alta viste (diverse) e con punteggio sufficiente per l'avviso, per giorno: 11-26: 20 / 20; 11-27: 21 / 18; 11-28: 24 / 21; 11-29: 16 / 15.

## Uscite per motivo
| Motivo | Trade | P&L SOL |
|---|---|---|
| Stop loss | 10 | -0.2125 |
| Chiusura manuale (app) | 8 | +0.0696 |
| Trailing stop | 1 | +0.0746 |

## Ultimi 25 trade
| Token | Score | Esito | P&L SOL | Picco | Prezzo allo scatto | Motivo | Durata |
|---|---|---|---|---|---|---|---|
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
18:38:01 ORACLE   357 raccolti, 277 analizzati, 1 BUY, 275 veto
18:37:38 ORACLE   355 raccolti, 270 analizzati, 1 BUY, 268 veto
18:37:16 ORACLE   340 raccolti, 255 analizzati, 1 BUY, 253 veto
18:36:53 ORACLE   332 raccolti, 253 analizzati, 1 BUY, 251 veto
18:36:30 ORACLE   329 raccolti, 244 analizzati, 1 BUY, 242 veto
18:36:08 ORACLE   299 raccolti, 224 analizzati, 1 BUY, 222 veto
18:35:46 ORACLE   290 raccolti, 215 analizzati, 1 BUY, 213 veto
18:35:24 ORACLE   283 raccolti, 203 analizzati, 2 BUY, 201 veto
18:35:01 ORACLE   252 raccolti, 178 analizzati, 2 BUY, 176 veto
18:34:39 ORACLE   236 raccolti, 171 analizzati, 2 BUY, 169 veto
18:34:17 ORACLE   234 raccolti, 165 analizzati, 2 BUY, 163 veto
18:33:55 ORACLE   209 raccolti, 145 analizzati, 2 BUY, 143 veto
18:33:34 ORACLE   198 raccolti, 143 analizzati, 2 BUY, 141 veto
18:33:12 ORACLE   196 raccolti, 129 analizzati, 2 BUY, 127 veto
18:33:09 SCOUT    token giovani: collegato a RPC mainnet.helius-rpc.com
18:33:09 KAISER   parametri dall'app: scanSec 30→15, minScore 68→63, sizePct 5→2, maxPos 3→1, slippageBps 300→200, prioritySOL 0.0005→0.001, cooldownMin 10→5, sl 25→30, tp1 40→60, tp1Sell 50→100, timeStopMin 45→5, minLiq 40000→50000, minAgeMin 5→1, srcGmgnTrenches false→true, rugLiqDrop 45→30, realApprove true→false, maxMcap 50000000→2000000, gmgnInterval 1h→1m, maxAgeH 720→72, minTxH1 40→50, entryGapSec 60→120, semiAuto spento→avvisi e paper
18:33:09 KAISER   run #517 · 0 posizioni · equity 5.9317 SOL · GMGN spenta (nessuna chiave) · Grok off
18:33:09 CREATORI memoria: 364262 lanci, 63126 creatori, 122 Coin in fascia alta
18:32:53 SCRIBE   fine run · trade 19 · win 32% · P&L -0.0683 SOL · equity 5.9317 SOL
18:32:50 ORACLE   360 raccolti, 288 analizzati, 2 BUY, 286 veto
18:32:27 ORACLE   360 raccolti, 285 analizzati, 2 BUY, 283 veto
18:32:04 ORACLE   360 raccolti, 283 analizzati, 2 BUY, 281 veto
18:31:40 ORACLE   360 raccolti, 289 analizzati, 2 BUY, 287 veto
18:31:17 ORACLE   360 raccolti, 287 analizzati, 2 BUY, 285 veto
18:30:55 ORACLE   360 raccolti, 280 analizzati, 2 BUY, 278 veto
18:30:33 ORACLE   360 raccolti, 273 analizzati, 2 BUY, 271 veto
18:30:10 ORACLE   360 raccolti, 287 analizzati, 2 BUY, 285 veto
18:29:47 ORACLE   360 raccolti, 274 analizzati, 2 BUY, 272 veto
18:29:24 ORACLE   360 raccolti, 287 analizzati, 2 BUY, 285 veto
18:29:00 ORACLE   360 raccolti, 294 analizzati, 1 BUY, 292 veto
18:28:37 ORACLE   360 raccolti, 283 analizzati, 1 BUY, 281 veto
18:28:13 ORACLE   360 raccolti, 292 analizzati, 1 BUY, 290 veto
18:27:51 ORACLE   360 raccolti, 294 analizzati, 1 BUY, 292 veto
18:27:28 ORACLE   360 raccolti, 292 analizzati, 2 BUY, 290 veto
18:27:05 ORACLE   360 raccolti, 295 analizzati, 2 BUY, 293 veto
18:26:42 ORACLE   360 raccolti, 292 analizzati, 2 BUY, 290 veto
18:26:19 ORACLE   360 raccolti, 293 analizzati, 2 BUY, 291 veto
18:25:56 ORACLE   360 raccolti, 298 analizzati, 1 BUY, 296 veto
18:25:34 ORACLE   360 raccolti, 302 analizzati, 1 BUY, 300 veto
18:25:11 ORACLE   360 raccolti, 296 analizzati, 1 BUY, 294 veto
```

Regole attive: config.json su questo branch. Solo paper trading.
