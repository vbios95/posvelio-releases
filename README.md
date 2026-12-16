# Posvelio

Installer e aggiornamenti per le casse Windows e Android e per i palmari dei camerieri.

Questo repository raccoglie i pacchetti di distribuzione di **Posvelio** e dell’app **Posvelio Comande**. Scegli il pacchetto in base al dispositivo e al suo utilizzo.

## Quale pacchetto scaricare

**Versione di riferimento: [0.1.0-beta.15][release-riferimento] — versione beta.** I collegamenti nella tabella scaricano i pacchetti di questa release.

| Dispositivo e utilizzo | Pacchetto da scegliere | Download |
| --- | --- | --- |
| **Cassa Windows a 64 bit** | **Posvelio per Windows** — file `Posvelio-Setup-<versione>.exe` | [Scarica per Windows x64][download-windows] |
| **Cassa Android** | **Posvelio per Android** — file `Posvelio-Android-<versione>.apk` | [Scarica l’APK per la cassa][download-android] |
| **Palmare o telefono Android del cameriere** | **Posvelio Comande** — file `Posvelio-Comande-<versione>.apk` | [Scarica l’APK Comande][download-comande] |

Sui dispositivi dei camerieri scegli **Posvelio Comande**; l’altro APK è destinato alle casse Android.

Per cercare versioni successive o consultare lo storico, apri la **[pagina delle release][releases]** e leggi le note della versione scelta.

I file `beta.yml` e `.blockmap` sono file tecnici: per l’installazione manuale usa uno dei tre pacchetti indicati nella tabella.

## Come aggiornare le postazioni

Leggi le note della release prima di procedere. Per mantenere l’installazione allineata, si consiglia di usare i pacchetti della stessa release su tutte le postazioni.

Se la versione già installata dispone della funzione di copia dell’archivio, salva una copia aggiornata prima di iniziare. Trovi le indicazioni nella sezione [Copia e ripristino dell’archivio](#copia-e-ripristino-dellarchivio).

Segui questo ordine:

1. **Postazione principale:** aggiornala per prima e riapri Posvelio.
2. **Altre casse:** aggiorna ciascuna con il pacchetto Windows o Android corrispondente.
3. **Palmari e telefoni dei camerieri:** aggiorna l’app Posvelio Comande su ogni dispositivo.

### Casse Windows

1. Scarica l’**installer Windows x64** della release scelta.
2. Termina le operazioni in corso, chiudi Posvelio e avvia il file `.exe`.
3. Conferma la richiesta di Windows con un **account amministratore**: l’installazione è prevista per **tutti gli utenti del PC**.
4. Al termine, riapri Posvelio con **il tuo account abituale**.
5. Se Windows chiede di consentire a Posvelio l’accesso alla **rete privata**, consentilo: è necessario per il collegamento delle altre casse e dei palmari.

Alla prima installazione Windows SmartScreen può mostrare un avviso.

### Casse Android e palmari

1. Scarica l’APK corrispondente all’app da aggiornare: **Posvelio per Android** sulle casse, **Posvelio Comande** sui dispositivi dei camerieri.
2. Apri il file APK sul dispositivo e conferma l’installazione **sopra l’app esistente, senza disinstallarla**.
3. Riapri l’app al termine dell’installazione.

### Verifica finale

Dopo aver aggiornato tutti i dispositivi, verifica che le altre casse e i palmari si colleghino alla postazione principale. Se non si collegano e la principale usa Windows, controlla di aver consentito l’accesso di Posvelio alla rete privata.

## Copia e ripristino dell’archivio

Posvelio consente di creare una **copia cifrata dell’archivio**, protetta da password.

Per creare una copia:

1. Accedi alla **postazione principale** come amministratore di Posvelio.
2. Apri **Impostazioni → Dispositivi**.
3. Salva la copia su un **supporto esterno**, proteggendola con una password.

Per ripristinarla su una **cassa nuova**, scegli **«Ripristina da una copia»** dalla prima schermata. Tieni a disposizione la copia e la relativa password. Dopo il ripristino, **abbina nuovamente i dispositivi**.

## Gestire un’interruzione di connessione

- **Pagamenti e resi:** se la connessione cade durante la conferma, la cassa cerca il documento sul giornale e segnala se è già stato registrato. Controlla l’esito prima di ripetere l’operazione.
- **Comande:** se il conto del tavolo è cambiato mentre il telefono era senza rete, la comanda non viene inviata. Apri la bozza e scegli se inviarla al conto aperto sul tavolo oppure a un conto nuovo.

Per tutte le novità e le istruzioni specifiche, consulta le **[note della release di riferimento][release-riferimento]**. Lo storico completo è disponibile nella **[pagina delle release][releases]**.

<!--
Manutenzione del README
- Mantieni una sola indicazione visibile del numero di versione, all’inizio della guida.
- Per cambiare la release di riferimento, aggiorna quel numero e i quattro link
  versionati qui sotto, verificando i nomi degli asset effettivamente pubblicati.
- I nomi file nella tabella usano <versione> per evitare ripetizioni da aggiornare.
- Verifica le procedure e le funzionalità descritte rispetto alle nuove note di rilascio.
- Mantieni il dettaglio delle singole versioni nelle release.
- Conserva il collegamento generale a /releases: /releases/latest non è il
  riferimento adatto per indirizzare gli utenti a una specifica prerelease.
-->

[releases]: https://github.com/vbios95/posvelio-releases/releases
[release-riferimento]: https://github.com/vbios95/posvelio-releases/releases/tag/v0.1.0-beta.15
[download-windows]: https://github.com/vbios95/posvelio-releases/releases/download/v0.1.0-beta.15/Posvelio-Setup-0.1.0-beta.15.exe
[download-android]: https://github.com/vbios95/posvelio-releases/releases/download/v0.1.0-beta.15/Posvelio-Android-0.1.0-beta.15.apk
[download-comande]: https://github.com/vbios95/posvelio-releases/releases/download/v0.1.0-beta.15/Posvelio-Comande-0.1.0-beta.15.apk
