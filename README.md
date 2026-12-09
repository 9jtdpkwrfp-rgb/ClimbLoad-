# CLIMBLOAD 2.0

Diario personale offline per boulder, board e trave. Nessun account, telemetria o sincronizzazione cloud.

## Installazione su iPhone
1. Nel repository aprire Settings → Pages.
2. Selezionare Deploy from a branch, main, / (root), poi Save.
3. Quando GitHub mostra l'indirizzo del sito pubblicato, aprirlo in Safari.
4. Condividi → Aggiungi alla schermata Home → Apri come app web (se disponibile).
5. Aprire l'app dall'icona mentre si è online e controllare che compaia "Locale · offline pronto".
6. Registrare un blocco di prova, chiudere l'app, attivare la modalità aereo e riaprire. Verificare che il blocco sia ancora disponibile.

## Utilizzo
- Home: settimana lunedì–domenica, carico arrampicata e trave separati, calendario a celle bicolori.
- Pulsante +: registrazione libera di blocchi; inserimento retroattivo tramite calendario.
- Statistiche: 7, 30, 90 e 365 giorni; grafici interpolati.
- Impostazioni: nome, peso, tema, colori indipendenti, CSV e backup JSON.
- Diario inizialmente vuoto; dati dimostrativi facoltativi.

## Algoritmi
Arrampicata: somma(movimenti × RPE locale). RPE medio ponderato = carico / movimenti totali.
Trave: kg per mano / (peso corporeo / 2) × serie × ripetizioni per serie per mano × secondi per ripetizione × numero di mani × RPE. Peso corporeo storico per blocco. Alzate da terra: 3 secondi preimpostati. Se le mani usano carichi diversi, registrare due blocchi. Il riferimento bilaterale non è il 100% MVC. Gli indici non sono clinicamente validati, né sommabili.

## Privacy
IndexedDB con ripiego localStorage. Il sito distribuisce il codice; i dati degli allenamenti restano nel browser. Non pubblicare backup JSON/CSV nel repository. La cancellazione dei dati del browser o dell'app può eliminare l'archivio. Conservare backup periodici e usare sempre lo stesso indirizzo.

## Collaudo
Nella versione sorgente originale sono stati superati i test matematici (290 UA per 40×5 + 10×9; 720 UA trave per 3×5×3 s×2 mani×8 a 35 kg/mano con peso 70 kg), sintassi JavaScript e prove UI Chromium con dati in memoria. Installazione HTTPS, persistenza IndexedDB, importazione/esportazione fisica e riapertura offline su iPhone reale devono ancora essere verificate.
