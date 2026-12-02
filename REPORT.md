# KAISER · report paper trading

Aggiornato: 2026-12-02 02:53 UTC · in esecuzione da 9.2 giorni · 584 run

| | |
|---|---|
| Equity | **5.9317 SOL** (-1.1% dal capitale iniziale di 6 SOL) |
| Cassa | 5.9317 SOL |
| Trade chiusi | 19 |
| Win rate | 32% |
| P&L realizzato | -0.0683 SOL (~$-4.93) |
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
Memoria: 462371 lanci noti, 78994 creatori; 169 Coin in fascia alta viste (140 creatori), 53 raddoppiate (43 creatori). Creatore trovato: tabella 59, richiesta esterna 1, sconosciuto 0.
Richieste esterne per il creatore: pump v3: 0 riuscite, 1 fallite (ultimo errore: HTTP 404); pump v1: 0 riuscite, 1 fallite (ultimo errore: HTTP 530); jupiter: 1 riuscite, 0 fallite.

| Fascia | Avvisi | Prendo / Scarto | Tuoi trade chiusi | Netto medio |
|---|---|---|---|---|
| 500K-1M | 47 | 1 / 2 | 18 | -2.0% |
| 1M-2M | 13 | 0 / 1 | 1 | -19.6% |
| 2M+ | 0 | 0 / 0 | 0 | n/d |

Coin di fascia alta viste (diverse) e con punteggio sufficiente per l'avviso, per giorno: 11-29: 23 / 22; 11-30: 28 / 20; 12-01: 15 / 9; 12-02: 8 / 7.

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
02:53:07 ORACLE   360 raccolti, 268 analizzati, 1 BUY, 266 veto
02:52:45 ORACLE   360 raccolti, 266 analizzati, 1 BUY, 264 veto
02:52:33 ORACLE   360 raccolti, 265 analizzati, 1 BUY, 263 veto
02:52:00 ORACLE   360 raccolti, 262 analizzati, 1 BUY, 260 veto
02:51:38 ORACLE   360 raccolti, 266 analizzati, 2 BUY, 264 veto
02:51:15 ORACLE   360 raccolti, 261 analizzati, 2 BUY, 259 veto
02:51:03 ORACLE   360 raccolti, 269 analizzati, 2 BUY, 267 veto
02:50:38 ORACLE   360 raccolti, 265 analizzati, 2 BUY, 263 veto
02:50:15 ORACLE   360 raccolti, 262 analizzati, 2 BUY, 260 veto
02:49:51 ORACLE   360 raccolti, 272 analizzati, 2 BUY, 270 veto
02:49:29 ORACLE   360 raccolti, 268 analizzati, 2 BUY, 266 veto
02:49:07 ORACLE   360 raccolti, 273 analizzati, 3 BUY, 270 veto
02:48:54 QUARTER  SEGNALE $Warren score 67 (semi-automatico)
02:48:54 ORACLE   360 raccolti, 250 analizzati, 3 BUY, 247 veto
02:48:30 ORACLE   353 raccolti, 253 analizzati, 2 BUY, 251 veto
02:48:17 ORACLE   337 raccolti, 247 analizzati, 2 BUY, 245 veto
02:47:51 ORACLE   332 raccolti, 230 analizzati, 2 BUY, 228 veto
02:47:29 ORACLE   300 raccolti, 212 analizzati, 2 BUY, 210 veto
02:47:07 ORACLE   295 raccolti, 201 analizzati, 2 BUY, 199 veto
02:46:55 ORACLE   292 raccolti, 201 analizzati, 2 BUY, 199 veto
02:46:29 ORACLE   274 raccolti, 193 analizzati, 2 BUY, 191 veto
02:46:17 ORACLE   272 raccolti, 191 analizzati, 2 BUY, 189 veto
02:45:51 ORACLE   265 raccolti, 180 analizzati, 2 BUY, 178 veto
02:45:30 ORACLE   260 raccolti, 180 analizzati, 2 BUY, 178 veto
02:45:08 ORACLE   235 raccolti, 169 analizzati, 2 BUY, 167 veto
02:44:45 ORACLE   227 raccolti, 150 analizzati, 2 BUY, 148 veto
02:44:24 ORACLE   224 raccolti, 148 analizzati, 2 BUY, 146 veto
02:44:01 ORACLE   199 raccolti, 140 analizzati, 2 BUY, 138 veto
02:43:39 ORACLE   194 raccolti, 127 analizzati, 2 BUY, 125 veto
02:43:18 ORACLE   193 raccolti, 125 analizzati, 2 BUY, 123 veto
02:43:16 KAISER   parametri dall'app: scanSec 30→15, minScore 68→63, sizePct 5→2, maxPos 3→1, slippageBps 300→200, prioritySOL 0.0005→0.001, cooldownMin 10→5, sl 25→30, tp1 40→60, tp1Sell 50→100, timeStopMin 45→5, minLiq 40000→50000, minAgeMin 5→1, srcGmgnTrenches false→true, rugLiqDrop 45→30, realApprove true→false, maxMcap 50000000→2000000, gmgnInterval 1h→1m, maxAgeH 720→72, minTxH1 40→50, entryGapSec 60→120, semiAuto spento→avvisi e paper
02:43:16 SCOUT    token giovani: collegato a RPC mainnet.helius-rpc.com
02:43:15 KAISER   run #584 · 0 posizioni · equity 5.9317 SOL · GMGN spenta (nessuna chiave) · Grok off
02:43:15 CREATORI memoria: 462128 lanci, 78967 creatori, 168 Coin in fascia alta
02:43:02 SCRIBE   fine run · trade 19 · win 32% · P&L -0.0683 SOL · equity 5.9317 SOL
02:42:57 ORACLE   360 raccolti, 277 analizzati, 2 BUY, 275 veto
02:42:34 ORACLE   360 raccolti, 278 analizzati, 2 BUY, 276 veto
02:42:10 ORACLE   360 raccolti, 271 analizzati, 2 BUY, 269 veto
02:41:57 ORACLE   360 raccolti, 271 analizzati, 2 BUY, 269 veto
02:41:30 ORACLE   360 raccolti, 275 analizzati, 2 BUY, 273 veto
```

Regole attive: config.json su questo branch. Solo paper trading.
