# KAISER · report paper trading

Aggiornato: 2026-12-31 19:34 UTC · in esecuzione da 38.9 giorni · 1433 run

| | |
|---|---|
| Equity | **5.9130 SOL** (-1.5% dal capitale iniziale di 6 SOL) |
| Cassa | 5.9130 SOL |
| Trade chiusi | 20 |
| Win rate | 30% |
| P&L realizzato | -0.0870 SOL (~$-5.15) |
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
Memoria: 846930 lanci noti, 113725 creatori; 447 Coin in fascia alta viste (296 creatori), 133 raddoppiate (76 creatori). Creatore trovato: tabella 61, richiesta esterna 0, sconosciuto 0.
Richieste esterne per il creatore: nessuna ancora.

| Fascia | Avvisi | Prendo / Scarto | Tuoi trade chiusi | Netto medio |
|---|---|---|---|---|
| 500K-1M | 54 | 0 / 0 | 19 | -2.7% |
| 1M-2M | 6 | 0 / 0 | 1 | -19.6% |
| 2M+ | 0 | 0 / 0 | 0 | n/d |

Coin di fascia alta viste (diverse) e con punteggio sufficiente per l'avviso, per giorno: 12-28: 12 / 9; 12-29: 17 / 14; 12-30: 12 / 11; 12-31: 12 / 7.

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
19:34:23 ORACLE   360 raccolti, 122 analizzati, 0 BUY, 120 veto
19:34:01 ORACLE   360 raccolti, 141 analizzati, 0 BUY, 139 veto
19:33:39 ORACLE   360 raccolti, 122 analizzati, 0 BUY, 120 veto
19:33:17 ORACLE   360 raccolti, 143 analizzati, 0 BUY, 141 veto
19:32:55 ORACLE   360 raccolti, 149 analizzati, 0 BUY, 147 veto
19:32:33 ORACLE   360 raccolti, 174 analizzati, 0 BUY, 172 veto
19:32:11 ORACLE   360 raccolti, 159 analizzati, 0 BUY, 157 veto
19:31:49 ORACLE   360 raccolti, 126 analizzati, 0 BUY, 124 veto
19:31:27 ORACLE   360 raccolti, 152 analizzati, 0 BUY, 150 veto
19:31:05 ORACLE   360 raccolti, 136 analizzati, 0 BUY, 134 veto
19:30:43 ORACLE   360 raccolti, 163 analizzati, 0 BUY, 161 veto
19:30:21 ORACLE   360 raccolti, 137 analizzati, 0 BUY, 135 veto
19:29:59 ORACLE   360 raccolti, 177 analizzati, 0 BUY, 175 veto
19:29:37 ORACLE   360 raccolti, 145 analizzati, 0 BUY, 143 veto
19:29:15 ORACLE   360 raccolti, 176 analizzati, 0 BUY, 174 veto
19:28:52 ORACLE   360 raccolti, 149 analizzati, 0 BUY, 147 veto
19:28:31 ORACLE   360 raccolti, 156 analizzati, 0 BUY, 154 veto
19:28:08 ORACLE   360 raccolti, 127 analizzati, 0 BUY, 125 veto
19:27:46 ORACLE   360 raccolti, 137 analizzati, 0 BUY, 135 veto
19:27:24 ORACLE   360 raccolti, 128 analizzati, 0 BUY, 126 veto
19:27:02 ORACLE   360 raccolti, 158 analizzati, 0 BUY, 156 veto
19:26:40 ORACLE   360 raccolti, 154 analizzati, 0 BUY, 152 veto
19:26:18 ORACLE   360 raccolti, 156 analizzati, 0 BUY, 154 veto
19:25:56 ORACLE   360 raccolti, 182 analizzati, 0 BUY, 180 veto
19:25:33 ORACLE   326 raccolti, 163 analizzati, 0 BUY, 161 veto
19:25:12 ORACLE   312 raccolti, 149 analizzati, 0 BUY, 147 veto
19:24:50 ORACLE   247 raccolti, 141 analizzati, 0 BUY, 138 veto
19:24:28 ORACLE   218 raccolti, 128 analizzati, 0 BUY, 125 veto
19:24:07 ORACLE   209 raccolti, 117 analizzati, 0 BUY, 114 veto
19:24:04 KAISER   parametri dall'app: scanSec 30→15, minScore 68→63, sizePct 5→2, maxPos 3→1, slippageBps 300→200, prioritySOL 0.0005→0.001, cooldownMin 10→5, sl 25→30, tp1 40→60, tp1Sell 50→100, timeStopMin 45→5, minLiq 40000→50000, minAgeMin 5→1, srcGmgnTrenches false→true, rugLiqDrop 45→30, realApprove true→false, maxMcap 50000000→2000000, gmgnInterval 1h→1m, maxAgeH 720→72, minTxH1 40→50, entryGapSec 60→120, semiAuto spento→avvisi e paper
19:24:04 SCOUT    token giovani: collegato a RPC mainnet.helius-rpc.com
19:24:04 KAISER   run #1433 · 0 posizioni · equity 5.9130 SOL · GMGN spenta (nessuna chiave) · Grok off
19:24:04 CREATORI memoria: 845700 lanci, 113655 creatori, 446 Coin in fascia alta
19:23:36 SCRIBE   fine run · trade 20 · win 30% · P&L -0.0870 SOL · equity 5.9130 SOL
19:23:31 ORACLE   360 raccolti, 196 analizzati, 0 BUY, 194 veto
19:23:09 ORACLE   360 raccolti, 198 analizzati, 0 BUY, 196 veto
19:22:46 ORACLE   360 raccolti, 195 analizzati, 0 BUY, 193 veto
19:22:24 ORACLE   360 raccolti, 203 analizzati, 0 BUY, 201 veto
19:22:01 ORACLE   360 raccolti, 189 analizzati, 0 BUY, 187 veto
19:21:38 ORACLE   360 raccolti, 211 analizzati, 0 BUY, 209 veto
```

Regole attive: config.json su questo branch. Solo paper trading.
