# homebridge-inim-prime

Plugin [Homebridge](https://homebridge.io) per centrali antifurto **INIM Prime, Prime60 e SmartLiving**, tramite **INIM Cloud**.

Porta l'allarme in Apple Home: inserimento e disinserimento da app Casa e Siri, stato delle zone in tempo reale, scenari della centrale come interruttori.

## Cosa espone in HomeKit

- **Security System** — uno per ogni area configurata, oppure uno globale (a scelta)
- **Switch** — uno per ogni scenario della centrale (Totale, Notte, Perimetrale, …)
- **Contact Sensor / Motion Sensor** — uno per ogni zona: porte, finestre, volumetrici

Niente altro: nessuna diagnostica, nessun termostato, nessun dato di rete. Solo allarme, aree, scenari e zone.

## Come funziona

Tre canali, in ordine di velocità:

1. **WebSocket INIM Cloud** — eventi in tempo reale (apertura/chiusura zone, inserimenti, allarmi)
2. **Polling REST** — lettura periodica dello stato come rete di sicurezza, intervallo configurabile
3. **SIA-IP locale** (opzionale) — la centrale notifica gli eventi direttamente al plugin sulla LAN, sotto il secondo, senza passare dal cloud

Il refresh completo della centrale (`RequestPoll`) è limitato internamente a una richiesta ogni 450 secondi: INIM Cloud applica una quota di circa 250 refresh al giorno e superarla può bloccare l'accesso cloud, app ufficiale inclusa. La lettura REST e il WebSocket non sono soggetti a questa quota.

## Requisiti

- Centrale INIM (Prime, Prime60, SmartLiving) associata a un account **INIM Cloud** (app INIM Home)
- **PIN utente della centrale** — quello che si usa sulla tastiera, non la password del cloud
- **Homebridge 1.6+** (o 2.x) e **Node.js 18.17+**
- Qualunque host Homebridge: Raspberry Pi, NAS, mini-PC. Il plugin è puro Node

## Installazione

Il plugin non è pubblicato su npm. Si installa da GitHub, dal terminale integrato di Homebridge UI o via SSH:

```bash
cd /var/lib/homebridge && npm install github:promehh/homebridge-inim-prime
```

Poi riavvia Homebridge. Per aggiornare, ripeti lo stesso comando e riavvia.

> Su installazioni Homebridge diverse dal pacchetto ufficiale Raspberry, adatta il percorso alla cartella dei plugin della tua installazione.

## Configurazione

Dalla Homebridge UI: **Plugins → INIM Prime → Settings**. I campi obbligatori sono tre:

| Campo | Descrizione |
|---|---|
| `username` | Email dell'account INIM Cloud |
| `password` | Password dell'account INIM Cloud |
| `userCode` | PIN utente della centrale (per inserire/disinserire) |

Esempio completo in `config.json`, sezione `platforms[]`:

```json
{
  "platform": "InimPrime",
  "name": "INIM Prime",
  "username": "tu@example.com",
  "password": "la-password-del-cloud",
  "userCode": "1234",
  "pollIntervalSeconds": 30,
  "zoneMapping": "auto",
  "exposeExtraSceneSwitches": false,
  "areaMode": "globalOnly",
  "sceneMapping": {
    "stayScenarioId": 1,
    "awayScenarioId": 3,
    "nightScenarioId": 2,
    "disarmScenarioId": 0
  },
  "useSiaIp": false,
  "siaIpPort": 6001,
  "debug": false
}
```

### Opzioni

| Campo | Default | Descrizione |
|---|---|---|
| `pollIntervalSeconds` | `30` | Intervallo di lettura REST dello stato (minimo 15). Non consuma quota `RequestPoll` |
| `zoneMapping` | `"auto"` | `auto` (euristica sul nome zona), `contact`, `motion`, `none` |
| `exposeExtraSceneSwitches` | `true` | Uno switch HomeKit per ogni scenario INIM |
| `areaMode` | `"perArea"` | `perArea`, `globalOnly` o `globalPlusSwitches` (vedi sotto) |
| `sceneMapping` | `{}` | Quale scenario INIM corrisponde a Stay/Away/Night/Disarm in HomeKit |
| `useSiaIp` | `false` | Ricezione eventi locale via SIA-IP (richiede programmazione della centrale) |
| `siaIpPort` | `6001` | Porta TCP di ascolto SIA-IP |
| `siaAccountId` | — | Filtro account per i frame SIA |
| `debug` | `false` | Log verbosi. Utile alla prima installazione, da spegnere dopo |

### Modalità aree

- **`perArea`** — ogni area diventa un Security System separato in Apple Home. Ogni area si inserisce/disinserisce per intero
- **`globalOnly`** — un solo Security System per tutta la centrale. Gli stati HomeKit Stay/Away/Night si mappano sugli scenari INIM tramite `sceneMapping`
- **`globalPlusSwitches`** — Security System globale più uno switch per area

### Mappatura scenari

Apple Home conosce tre stati di inserimento: **Stay** (Casa), **Away** (Fuori), **Night** (Notte). In `sceneMapping` si indica quale `ScenarioId` della centrale corrisponde a ciascuno stato, più l'eventuale scenario di disinserimento.

Gli ID di aree, scenari e zone si leggono nel log di Homebridge con `debug: true` al primo avvio, oppure con lo script di test incluso:

```bash
INIM_USER=tu@example.com INIM_PASS='la-password-del-cloud' node dist/scripts/test-connection.js --ws
```

Lo script verifica login, snapshot e WebSocket senza Homebridge e stampa ID e nomi di device, aree, scenari e zone. Con `--ws` resta in ascolto 60 secondi: apri e chiudi una porta per vedere gli eventi in tempo reale.

## SIA-IP (opzionale)

Con SIA-IP la centrale invia gli eventi direttamente al plugin sulla rete locale: reattività sotto il secondo e nessuna dipendenza dal cloud per le notifiche.

Richiede la programmazione della centrale da parte dell'installatore (Prime/STUDIO o SmartLeague):

1. Destinatario SIA-IP: IP dell'host Homebridge, porta `6001`
2. Formato **SIA DC-09**, senza cifratura AES per la prima prova
3. Account ID numerico a scelta, da riportare in `siaAccountId`
4. Eventi associati: allarme zona, ripristino zona, inserimento, disinserimento, manomissione

Poi nel plugin: `"useSiaIp": true`. Nessuna porta va aperta sul router: è la centrale a chiamare il plugin in LAN. Il listener SIA-IP non ha autenticazione: non esporlo mai fuori dalla rete locale.

Senza SIA-IP il plugin funziona comunque via cloud; la velocità di aggiornamento delle zone dipende dal WebSocket INIM.

## Risoluzione problemi

**Le zone si aggiornano lentamente**
Il WebSocket INIM Cloud è rapido per inserimenti e allarmi; gli stati zona possono arrivare con ritardo dal cloud. Verifica nei log che compaia `WS event applied`. Per reattività immediata sulle zone serve SIA-IP locale. Non ridurre `pollIntervalSeconds` sotto 15: non accelera il refresh della centrale, che è limitato dalla quota INIM.

**`quotas exceeded` o app INIM che non si connette**
Quota `RequestPoll` superata. Dalla versione 0.1.7 il plugin limita il refresh a 192 richieste/giorno. Se il blocco è già attivo, attendi: INIM lo rilascia dopo alcune ore.

**Autenticazione fallita**
Credenziali cloud errate. Verifica l'accesso dall'app INIM Home con le stesse credenziali.

**Comandi HomeKit senza effetto sulla centrale**
Quasi sempre `userCode` errato. Attiva `debug: true` e cerca nel log la risposta della centrale al comando di inserimento.

**Le zone non compaiono**
Controlla `zoneMapping` (con `none` sono nascoste di proposito). Le zone con visibilità disattivata in centrale non vengono esposte.

**Errori WebSocket frequenti**
Rete instabile o manutenzione INIM Cloud. Il plugin si riconnette automaticamente e il polling REST copre l'intervallo.

## Sicurezza

- Le credenziali INIM Cloud e il PIN utente stanno in chiaro nel `config.json` di Homebridge, come per qualunque plugin Homebridge. Tratta quel file e i suoi backup come le chiavi di casa: chi lo legge può disinserire l'allarme
- Il plugin comunica solo con INIM Cloud, in HTTPS/WSS. Nessuna telemetria, nessun server di terze parti
- Non esporre mai l'interfaccia Homebridge a internet. Per l'accesso remoto usa una VPN (es. Tailscale)
- La protezione fisica di casa non deve dipendere da HomeKit: la centrale funziona autonomamente, questo plugin è un telecomando aggiuntivo

## Crediti e licenza

Derivato dall'analisi del protocollo della custom integration [pla10/homeassistant_inim_alarm](https://github.com/pla10/homeassistant_inim_alarm) di Placido Falqueto, licenza MIT. Vedi `NOTICE`.

Licenza MIT, vedi `LICENSE`.

Plugin non ufficiale, non affiliato né supportato da INIM Electronics S.p.A. INIM, Prime e SmartLiving sono marchi dei rispettivi proprietari. L'uso è a proprio rischio.
