## Exercise 3
### Első kérdés:
Glucose PSI (seedek: 1 / 2 / 3):

| Ablak | Referencia | Drifted |
|---:|:---:|:---:|
| 100 | 0.1493 / 0.3666 / 0.1735 | 0.4700 / 0.2957 / 0.3628 |
| 300 | 0.1141 / 0.1891 / 0.1475 | 0.3887 / 0.2858 / 0.2951 |
| 800 | 0.1194 / 0.2329 / 0.1511 | 0.3611 / 0.3234 / 0.3363 |

### Második kérdés:
threshold: 0.234, min_samples: 400. A referencia maximuma 0.2329, a 720 soros drifted PSI 0.2358. Viszont 100 sornál a referenciaértékek erősen ingadoznak.

### Harmadik kérdés:
Az INSUFFICIENT túl kevés sor miatt nem tud dönteni, míg a NO_DRIFT elegendő adat alapján azt jelenti, hogy a mért eltérés nem lépte át a küszöböt.

## Exercise 4
### Első kérdés:
roc_auc, min_drop: 0.03: a drifted kohorszon 0.8761-ről 0.8050-re esik, a jó kohorszon viszont 0.8789-re nő. Az F1 prevalenciafüggő: a drifted kohorszon javul (0.6667 → 0.6970), a jó kohorszon viszont tévesen romlást jelez (0.6667 → 0.5905).
### Második kérdés:
| Eset | Mért számok | Teendő |
|---|---|---|
| Drift **és** degradáció | PSI 0.2506; ROC-AUC 0.8761 → 0.8265 (−0.0496) | Riasztás és rollback a korábbi modellre, majd címkék alapján döntés az újratanításról. |
| Drift, degradáció nélkül | PSI > 0.234; ROC-AUC-esés ≤ 0.03 (ilyen eset nem volt a mért kohorszokban) | Ticket és a változás kivizsgálása, automatikus újratanítás nélkül. |
| Degradáció, drift nélkül | Jó 800-as ablak: PSI 0.1612; F1 0.6667 → 0.6278, de ROC-AUC 0.8761 → 0.8807 | Az F1 téves riasztás lenne. A választott ROC-AUC szerint nincs degradáció. Ha ROC-AUC mégis romlana drift nélkül, címkéket/concept driftet kell vizsgálni, majd újratanítani vagy kivezetni a modellt. |