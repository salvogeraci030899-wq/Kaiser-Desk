# KAISER · report paper trading

Aggiornato: 2026-12-21 09:17 UTC · in esecuzione da 28.5 giorni · 1135 run

| | |
|---|---|
| Equity | **5.9130 SOL** (-1.5% dal capitale iniziale di 6 SOL) |
| Cassa | 5.9130 SOL |
| Trade chiusi | 20 |
| Win rate | 30% |
| P&L realizzato | -0.0870 SOL (~$-5.04) |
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
| Avvisi senza risposta | 59 |

## Coin di fascia alta e ricerca sui creatori
Il Radar guarda le Coin da 500000 dollari di market cap in su. Per ognuna si risale al creatore e si registra la market cap: una Coin e' «raddoppiata» se supera il doppio della prima lettura in fascia. Il profilo del creatore compare nell'avviso.
Memoria: 698686 lanci noti, 107418 creatori; 361 Coin in fascia alta viste (247 creatori), 103 raddoppiate (65 creatori). Creatore trovato: tabella 148, richiesta esterna 0, sconosciuto 0.
Richieste esterne per il creatore: nessuna ancora.

| Fascia | Avvisi | Prendo / Scarto | Tuoi trade chiusi | Netto medio |
|---|---|---|---|---|
| 500K-1M | 50 | 0 / 0 | 19 | -2.7% |
| 1M-2M | 10 | 0 / 0 | 1 | -19.6% |
| 2M+ | 0 | 0 / 0 | 0 | n/d |

Coin di fascia alta viste (diverse) e con punteggio sufficiente per l'avviso, per giorno: 12-18: 12 / 9; 12-19: 10 / 6; 12-20: 9 / 8; 12-21: 10 / 9.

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
09:17:09 ORACLE   360 raccolti, 278 analizzati, 2 BUY, 272 veto
09:16:47 ORACLE   360 raccolti, 273 analizzati, 2 BUY, 267 veto
09:16:24 ORACLE   360 raccolti, 279 analizzati, 2 BUY, 273 veto
09:16:02 ORACLE   360 raccolti, 279 analizzati, 2 BUY, 273 veto
09:15:39 ORACLE   360 raccolti, 281 analizzati, 2 BUY, 275 veto
09:15:17 ORACLE   360 raccolti, 278 analizzati, 2 BUY, 272 veto
09:14:54 ORACLE   360 raccolti, 273 analizzati, 2 BUY, 267 veto
09:14:32 QUARTER  SEGNALE $BANTHROPIC score 74 (semi-automatico)
09:14:32 ORACLE   360 raccolti, 281 analizzati, 2 BUY, 275 veto
09:14:09 ORACLE   360 raccolti, 285 analizzati, 1 BUY, 280 veto
09:13:47 ORACLE   360 raccolti, 276 analizzati, 1 BUY, 271 veto
09:13:25 ORACLE   360 raccolti, 281 analizzati, 1 BUY, 276 veto
09:13:02 ORACLE   360 raccolti, 280 analizzati, 1 BUY, 275 veto
09:12:40 ORACLE   360 raccolti, 279 analizzati, 1 BUY, 274 veto
09:12:18 ORACLE   352 raccolti, 276 analizzati, 1 BUY, 271 veto
09:11:55 ORACLE   345 raccolti, 260 analizzati, 1 BUY, 255 veto
09:11:33 ORACLE   341 raccolti, 259 analizzati, 1 BUY, 254 veto
09:11:11 ORACLE   322 raccolti, 253 analizzati, 1 BUY, 248 veto
09:10:49 ORACLE   314 raccolti, 241 analizzati, 1 BUY, 236 veto
09:10:27 ORACLE   313 raccolti, 234 analizzati, 1 BUY, 229 veto
09:10:05 ORACLE   295 raccolti, 227 analizzati, 1 BUY, 222 veto
09:09:43 ORACLE   290 raccolti, 215 analizzati, 1 BUY, 210 veto
09:09:21 ORACLE   285 raccolti, 215 analizzati, 1 BUY, 210 veto
09:08:59 ORACLE   267 raccolti, 205 analizzati, 1 BUY, 200 veto
09:08:37 ORACLE   261 raccolti, 199 analizzati, 1 BUY, 194 veto
09:08:16 ORACLE   260 raccolti, 197 analizzati, 1 BUY, 192 veto
09:07:54 ORACLE   237 raccolti, 176 analizzati, 1 BUY, 171 veto
09:07:32 ORACLE   233 raccolti, 167 analizzati, 1 BUY, 162 veto
09:07:10 ORACLE   227 raccolti, 164 analizzati, 1 BUY, 159 veto
09:07:07 KAISER   parametri dall'app: scanSec 30→15, minScore 68→63, sizePct 5→2, maxPos 3→1, slippageBps 300→200, prioritySOL 0.0005→0.001, cooldownMin 10→5, sl 25→30, tp1 40→60, tp1Sell 50→100, timeStopMin 45→5, minLiq 40000→50000, minAgeMin 5→1, srcGmgnTrenches false→true, rugLiqDrop 45→30, realApprove true→false, maxMcap 50000000→2000000, gmgnInterval 1h→1m, maxAgeH 720→72, minTxH1 40→50, entryGapSec 60→120, semiAuto spento→avvisi e paper
09:07:07 SCOUT    token giovani: collegato a RPC mainnet.helius-rpc.com
09:07:07 KAISER   run #1135 · 0 posizioni · equity 5.9130 SOL · GMGN spenta (nessuna chiave) · Grok off
09:07:07 CREATORI memoria: 698511 lanci, 107392 creatori, 360 Coin in fascia alta
09:06:48 SCRIBE   fine run · trade 20 · win 30% · P&L -0.0870 SOL · equity 5.9130 SOL
09:06:41 ORACLE   360 raccolti, 289 analizzati, 1 BUY, 284 veto
09:06:19 ORACLE   360 raccolti, 287 analizzati, 1 BUY, 282 veto
09:05:56 ORACLE   360 raccolti, 298 analizzati, 1 BUY, 293 veto
09:05:33 ORACLE   360 raccolti, 295 analizzati, 1 BUY, 290 veto
09:05:11 ORACLE   360 raccolti, 292 analizzati, 1 BUY, 287 veto
09:05:08 SCOUT    gecko nuovi: HTTP 429 (riuso l'ultimo elenco)
```

Regole attive: config.json su questo branch. Solo paper trading.
