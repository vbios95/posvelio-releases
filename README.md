# Posvelio

La [beta 18][release-riferimento] è l’ultima versione pubblicata su GitHub. **Per le versioni successive e lo storico delle novità, vai al [sito di Posvelio][sito].** Puoi leggere le note liberamente. Per scaricare dal sito, accedi con il tuo account [Posvelio Cloud](https://cloud.posvelio.it/?download).

**Prima di aggiornare**, verifica di avere una licenza attiva e di poter collegare la postazione principale a Internet. Per registrare nuove vendite, la postazione principale deve essere abbinata alla licenza.

## Quale pacchetto scaricare

I collegamenti nella tabella scaricano la versione **0.1.0-beta.18**.

| Dispositivo e utilizzo | Pacchetto da scegliere | Download |
| --- | --- | --- |
| **Cassa Windows a 64 bit** | **Posvelio per Windows** — file `Posvelio-Setup-<versione>.exe` | [Scarica per Windows x64][download-windows] |
| **Cassa Android** | **Posvelio per Android** — file `Posvelio-Android-<versione>.apk` | [Scarica l’APK per la cassa][download-android] |
| **Palmare o telefono Android del cameriere** | **Posvelio Comande** — file `Posvelio-Comande-<versione>.apk` | [Scarica l’APK Comande][download-comande] |

Per i camerieri scegli **Posvelio Comande**. I file `beta.yml` e `.blockmap` servono all’aggiornamento automatico di Windows.

## Come aggiornare le postazioni

Leggi le note della release prima di procedere. Per mantenere l’installazione allineata, si consiglia di usare i pacchetti della stessa release su tutte le postazioni.

Se la versione già installata dispone della funzione di copia dell’archivio, salva una copia aggiornata prima di iniziare. Trovi le indicazioni nella sezione [Copia e ripristino dell’archivio](#copia-e-ripristino-dellarchivio).

1. Aggiorna la **postazione principale** e riapri Posvelio.
2. Apri **Impostazioni → Informazioni di sistema → Posvelio Cloud**. Se leggi «Cassa da abbinare», scegli «Genera codice di abbinamento» e comunica il codice in privato a chi gestisce la licenza. Attendi la conferma e verifica la data fino a cui puoi vendere senza Internet.
3. Aggiorna le **altre casse** con il pacchetto Windows o Android corrispondente.
4. Aggiorna **Posvelio Comande** su ogni palmare e telefono dei camerieri.

### Casse Windows

1. Scarica l’**installer Windows x64** della release scelta.
2. Termina le operazioni in corso, chiudi Posvelio e avvia il file `.exe`.
3. Conferma la richiesta di Windows con un **account amministratore**. L’installazione è prevista per **tutti gli utenti del PC**.
4. Al termine, riapri Posvelio con **il tuo account abituale**.
5. Se Windows chiede di consentire a Posvelio l’accesso alla **rete privata**, consentilo. È necessario per il collegamento delle altre casse e dei palmari.

Alla prima installazione Windows SmartScreen può mostrare un avviso.

### Casse Android e palmari

1. Scarica l’APK corrispondente per il dispositivo. Usa **Posvelio per Android** sulle casse, **Posvelio Comande** sui dispositivi dei camerieri.
2. Apri il file APK sul dispositivo e conferma l’installazione **sopra l’app esistente, senza disinstallarla**.
3. Riapri l’app al termine dell’installazione.

### Verifica finale

Dopo aver aggiornato tutti i dispositivi, verifica che le altre casse e i palmari si colleghino alla postazione principale. Se non si collegano e la principale usa Windows, controlla di aver consentito l’accesso di Posvelio alla rete privata.

## Copia e ripristino dell’archivio

Posvelio consente di creare una **copia cifrata dell’archivio**, protetta da password.

### Come creare una copia

1. Accedi alla **postazione principale** come amministratore di Posvelio.
2. Apri **Impostazioni → Dispositivi**.
3. Salva la copia su un **supporto esterno**, proteggendola con una password.

Per ripristinarla su una **cassa nuova**, scegli **«Ripristina da una copia»** dalla prima schermata. Tieni a disposizione la copia e la relativa password. Dopo il ripristino, **abbina nuovamente i dispositivi**.

## Gestire un’interruzione di connessione

- **Pagamenti e resi**. Se la connessione cade durante la conferma, la cassa cerca il documento sul giornale e segnala se è già stato registrato. Controlla l’esito prima di ripetere l’operazione.
- **Comande**. Se il conto del tavolo è cambiato mentre il telefono era senza rete, la comanda non viene inviata. Apri la bozza e scegli se inviarla al conto aperto sul tavolo oppure a un conto nuovo.

Consulta le [note della beta 18][release-riferimento] o lo [storico completo sul sito di Posvelio][sito].

[sito]: https://posvelio.it/download/
[release-riferimento]: https://github.com/vbios95/posvelio-releases/releases/tag/v0.1.0-beta.18
[download-windows]: https://github.com/vbios95/posvelio-releases/releases/download/v0.1.0-beta.18/Posvelio-Setup-0.1.0-beta.18.exe
[download-android]: https://github.com/vbios95/posvelio-releases/releases/download/v0.1.0-beta.18/Posvelio-Android-0.1.0-beta.18.apk
[download-comande]: https://github.com/vbios95/posvelio-releases/releases/download/v0.1.0-beta.18/Posvelio-Comande-0.1.0-beta.18.apk
