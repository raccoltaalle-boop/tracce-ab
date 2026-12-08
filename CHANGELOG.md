# Changelog — Tracce A→B

Ogni versione ha la forma **APK.INTERFACCIA** (esempio `4.11`): è lo stesso numero che l'app mostra in fondo alla scheda Archivio.

- **APK** (`app/version.txt`): il codice nativo (servizio GPS, database, aggiornamenti). Cambia di rado; quando aumenta, l'app chiede "Aggiorna" e l'installazione richiede un tocco.
- **INTERFACCIA**: il numero della compilazione su GitHub. Cambia a ogni modifica e l'app la scarica da sola all'avvio.
- **Richiede APK ≥**: versione minima dell'APK necessaria a quell'interfaccia (`app/web-min-apk.txt`).

Ogni versione ha un **tag git** con lo stesso nome (`v4.11`, …). Dalla v4.12 in poi c'è anche una **Release su GitHub** con l'APK e l'interfaccia di quella versione da scaricare.

---

## Come tornare a una versione precedente

**Il modo più semplice:** scrivi a Claude "torna alla versione 4.10" (o quella che vuoi).

**Cosa succede dietro le quinte:**
1. I file del tag scelto vengono ripristinati sul ramo `main`, con un commit nuovo: la storia non si perde e si può sempre tornare avanti.
2. GitHub Actions ricompila. L'interfaccia riceve un numero nuovo, più alto, con il contenuto vecchio, e l'app la scarica da sola come un normale aggiornamento.
3. **Se la versione scelta ha un APK più vecchio di quello installato:** Android non permette di tornare a un APK con numero più basso. Il codice nativo vecchio viene quindi ricompilato con un numero di APK nuovo (`app/version.txt` +1). I dati restano.
4. **Tornare a prima della 3.6:** l'APK 3 ha aggiornato il database (colonna delle pause). Le versioni più vecchie lo leggono comunque, ma ignorano le pause. Prima di farlo è prudente esportare un backup dei dati dalla scheda Archivio.

**Per installare a mano una versione specifica** (dalla 4.12 in poi): apri la pagina *Releases* del repository, scarica `tracce-ab-vX.Y.apk` e installalo. Si installa sopra l'app solo se il suo numero di APK è uguale o più alto di quello installato.

**I tuoi dati** (tracce, luoghi, note, previsioni) non dipendono dalla versione dell'app. Il backup dei dati si fa da Archivio → ⬇ Backup.

---

## [4.12] — 2026-12-08
*APK 4 · richiede APK ≥ 3 · solo manutenzione, l'app non cambia*
- **Aggiunto:** questo changelog e i tag `v2.3` … `v4.11` sulle versioni precedenti.
- **Aggiunto:** a ogni compilazione GitHub Actions crea una Release (`vAPK.INTERFACCIA`) con `tracce-ab-vX.Y.apk` e `web-vX.Y.zip`. È il backup progressivo da cui ripartire.

## [4.11] — 2026-12-08
*APK 4 · richiede APK ≥ 3 · interfaccia*
- **Aggiunto:** "Stima realistica per te" accanto alla previsione del navigatore. Combina tre fonti, pesate per quantità di dati, usando solo tracce reali del mezzo scelto:
  - i tuoi tempi su quel tragitto (con la fascia oraria e la più veloce delle tue strade);
  - di quanto di solito sei più veloce o più lento del navigatore;
  - la tua velocità media con quel mezzo.
- **Aggiunto:** affidabilità bassa/media/alta (da 3 e da 7 viaggi) e orario di arrivo stimato. La stima compare anche durante il viaggio e, all'arrivo, l'app dice quanto era precisa.

## [4.10] — 2026-12-08
*APK 4 · richiede APK ≥ 3 · interfaccia*
- **Cambiato:** la destinazione si sceglie **prima** di partire, nel riquadro "🧭 Dove vai?" della scheda Registra. Mostra subito l'anteprima con il traffico (tempo, km, arrivo, percorso tratteggiato).
- **Cambiato:** premendo Avvia, l'anteprima (valida 10 minuti) diventa la previsione del viaggio senza un nuovo calcolo.
- **Rimosso:** la finestra "Dove vai?" che compariva dopo Avvia.

## [4.9] — 2026-11-22
*APK 4 · richiede APK ≥ 3 · interfaccia*
- **Corretto:** la previsione del navigatore non partiva mai su Android, perché la destinazione veniva associata alla registrazione prima che il servizio GPS fosse avviato.

## [4.8] — 2026-11-22
*APK 4 · richiede APK ≥ 3 · **nuovo APK***
- **Aggiunto:** navigatore TomTom con la chiave personale (Archivio → 🧭 Navigatore, con il pulsante Prova). Prevede il tempo con il traffico verso un luogo salvato: modalità moto per lo scooter, auto o bici.
- **Aggiunto:** all'arrivo il confronto "guadagnati/persi" rispetto al navigatore, e se hai fatto la stessa strada. Il badge 🧭 compare in Archivio, Tratte (con il totale e le vittorie) e Confronta.
- **APK:** `Bridge.httpGet`, limitato a `api.tomtom.com`, come alternativa se la WebView blocca la richiesta.

## [3.7] — 2026-11-21
*APK 3 · richiede APK ≥ 3 · interfaccia*
- **Aggiunto:** senso di marcia: marker P (partenza) e A (arrivo), frecce lungo il percorso; nel confronto le frecce hanno il colore della tratta.
- **Cambiato:** in archivio, orario partenza→arrivo; la data mostra l'anno se non è quello corrente.
- **Corretto:** il contorno della traccia non unisce più i punti prima e dopo una pausa.

## [3.6] — 2026-11-21
*APK 3 · richiede APK ≥ 3 · **nuovo APK***
- **Aggiunto:** Pausa/Riprendi la registrazione, dall'app e dalla notifica. In pausa il GPS è spento.
- **Cambiato:** tempi, velocità e grafici escludono il tempo di pausa e lo spostamento fatto durante la pausa.
- **APK:** database versione 2 (colonna `pauses` sulle tracce), compresa nel backup.

## [2.5] — 2026-11-21
*APK 2 · interfaccia*
- **Aggiunto:** nota facoltativa al salvataggio, con i tasti rapidi Traffico, Sosta, Pioggia, Lavori in corso e il testo libero. È visibile e modificabile in Archivio, Tratte e Confronta, e compare nel backup e nel GPX.

## [2.4] — 2026-11-20
*APK 2 · interfaccia*
- **Aggiunto:** velocità media ogni 100 m, con il grafico a barre nel dettaglio e il grafico di confronto.
- **Aggiunto:** traccia colorata per velocità, dal rosso (lenta) al verde (veloce), con soglie per mezzo e legenda.
- **Cambiato:** statistiche della scheda Registra con etichette chiare: in registrazione oppure ultima traccia.

## [2.3] — 2026-11-20
*APK 2 · primo rilascio firmato su GitHub*
- App Android con registrazione GPS anche a schermo spento (servizio in primo piano).
- Luoghi personali; tratte A→B con statistiche, strade alternative e fasce orarie; confronto di 2–6 tratte; archivio con GPX, backup e importazione.
- Aggiornamento automatico all'avvio: interfaccia scaricata e verificata con SHA-256, APK con un tocco.
