# KAISER · report paper trading

Aggiornato: 2026-11-30 17:21 UTC · in esecuzione da 7.8 giorni · 544 run

| | |
|---|---|
| Equity | **5.9317 SOL** (-1.1% dal capitale iniziale di 6 SOL) |
| Cassa | 5.9317 SOL |
| Trade chiusi | 19 |
| Win rate | 32% |
| P&L realizzato | -0.0683 SOL (~$-4.86) |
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
| Scarto simulati chiusi | 3, netto medio -42.5% (intervallo -105.5% / +20.4%), in utile 33.3%; ancora aperti 0 |
| Prendo meno Scarto (limite inferiore) | +39.6% (-24.3%) |
| Avvisi senza risposta | 55 |

## Coin di fascia alta e ricerca sui creatori
Il Radar guarda le Coin da 500000 dollari di market cap in su. Per ognuna si risale al creatore e si registra la market cap: una Coin e' «raddoppiata» se supera il doppio della prima lettura in fascia. Il profilo del creatore compare nell'avviso.
Memoria: 399726 lanci noti, 69118 creatori; 147 Coin in fascia alta viste (124 creatori), 48 raddoppiate (39 creatori). Creatore trovato: tabella 60, richiesta esterna 0, sconosciuto 0.
Richieste esterne per il creatore: nessuna ancora.

| Fascia | Avvisi | Prendo / Scarto | Tuoi trade chiusi | Netto medio |
|---|---|---|---|---|
| 500K-1M | 49 | 2 / 2 | 18 | -2.0% |
| 1M-2M | 11 | 0 / 1 | 1 | -19.6% |
| 2M+ | 0 | 0 / 0 | 0 | n/d |

Coin di fascia alta viste (diverse) e con punteggio sufficiente per l'avviso, per giorno: 11-27: 21 / 18; 11-28: 24 / 21; 11-29: 23 / 22; 11-30: 23 / 15.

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
17:21:03 ORACLE   360 raccolti, 262 analizzati, 1 BUY, 260 veto
17:20:48 ORACLE   360 raccolti, 250 analizzati, 1 BUY, 248 veto
17:20:22 ORACLE   360 raccolti, 255 analizzati, 1 BUY, 253 veto
17:19:57 ORACLE   360 raccolti, 263 analizzati, 1 BUY, 261 veto
17:19:33 ORACLE   360 raccolti, 260 analizzati, 2 BUY, 258 veto
17:19:09 ORACLE   360 raccolti, 260 analizzati, 2 BUY, 258 veto
17:18:56 ORACLE   360 raccolti, 277 analizzati, 2 BUY, 275 veto
17:18:40 ORACLE   360 raccolti, 279 analizzati, 2 BUY, 277 veto
17:18:23 ORACLE   360 raccolti, 279 analizzati, 2 BUY, 277 veto
17:17:58 ORACLE   360 raccolti, 268 analizzati, 2 BUY, 266 veto
17:17:35 ORACLE   360 raccolti, 287 analizzati, 2 BUY, 285 veto
17:17:11 ORACLE   360 raccolti, 284 analizzati, 2 BUY, 282 veto
17:16:57 ORACLE   360 raccolti, 257 analizzati, 1 BUY, 255 veto
17:16:54 SCOUT    DexScreener errore: This operation was aborted
17:16:25 ORACLE   360 raccolti, 257 analizzati, 1 BUY, 255 veto
17:16:21 SCOUT    DexScreener errore: This operation was aborted
17:15:46 ORACLE   360 raccolti, 274 analizzati, 1 BUY, 272 veto
17:15:34 ORACLE   360 raccolti, 253 analizzati, 1 BUY, 251 veto
17:15:07 ORACLE   360 raccolti, 286 analizzati, 1 BUY, 284 veto
17:14:54 ORACLE   357 raccolti, 279 analizzati, 1 BUY, 277 veto
17:14:28 ORACLE   352 raccolti, 273 analizzati, 1 BUY, 271 veto
17:14:04 ORACLE   328 raccolti, 264 analizzati, 1 BUY, 262 veto
17:13:40 ORACLE   319 raccolti, 256 analizzati, 1 BUY, 254 veto
17:13:29 ORACLE   315 raccolti, 244 analizzati, 1 BUY, 242 veto
17:13:00 ORACLE   287 raccolti, 229 analizzati, 1 BUY, 227 veto
17:12:37 ORACLE   282 raccolti, 202 analizzati, 2 BUY, 200 veto
17:12:15 ORACLE   273 raccolti, 194 analizzati, 2 BUY, 192 veto
17:11:52 ORACLE   242 raccolti, 170 analizzati, 2 BUY, 168 veto
17:11:30 ORACLE   227 raccolti, 143 analizzati, 1 BUY, 140 veto
17:11:09 ORACLE   205 raccolti, 143 analizzati, 1 BUY, 140 veto
17:10:56 ORACLE   204 raccolti, 122 analizzati, 1 BUY, 120 veto
17:10:51 SCOUT    token giovani: collegato a RPC mainnet.helius-rpc.com
17:10:51 KAISER   parametri dall'app: scanSec 30→15, minScore 68→63, sizePct 5→2, maxPos 3→1, slippageBps 300→200, prioritySOL 0.0005→0.001, cooldownMin 10→5, sl 25→30, tp1 40→60, tp1Sell 50→100, timeStopMin 45→5, minLiq 40000→50000, minAgeMin 5→1, srcGmgnTrenches false→true, rugLiqDrop 45→30, realApprove true→false, maxMcap 50000000→2000000, gmgnInterval 1h→1m, maxAgeH 720→72, minTxH1 40→50, entryGapSec 60→120, semiAuto spento→avvisi e paper
17:10:51 KAISER   run #544 · 0 posizioni · equity 5.9317 SOL · GMGN spenta (nessuna chiave) · Grok off
17:10:50 CREATORI memoria: 399292 lanci, 69050 creatori, 147 Coin in fascia alta
17:10:21 SCRIBE   fine run · trade 19 · win 32% · P&L -0.0683 SOL · equity 5.9317 SOL
17:10:21 ORACLE   360 raccolti, 234 analizzati, 2 BUY, 232 veto
17:09:58 ORACLE   360 raccolti, 227 analizzati, 1 BUY, 225 veto
17:09:45 ORACLE   360 raccolti, 244 analizzati, 1 BUY, 242 veto
17:09:18 ORACLE   360 raccolti, 242 analizzati, 1 BUY, 239 veto
```

Regole attive: config.json su questo branch. Solo paper trading.
