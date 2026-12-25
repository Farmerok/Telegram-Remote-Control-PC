<div align="center">

# 🛡️ PCGuardControl

**Controllo remoto di un computer Windows tramite Telegram**

![Windows](https://img.shields.io/badge/Windows-7%20%7C%208%20%7C%2010%20%7C%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![License](https://img.shields.io/badge/Licenza-Proprietaria-red?style=for-the-badge)

[Introduzione](#-introduzione) •
[Funzionalità](#-funzionalità-principali) •
[Sistemi](#️-sistemi-supportati) •
[Configurazione](#️-configurazione-dello-script) •
[Proxy](#-configurazione-del-proxy) •
[Avvio](#-come-ottenere-i-dati-per-lavvio)

</div>

---

## 📝 Introduzione

Benvenuto in **PCGuardControl** — uno strumento per controllare da remoto il tuo computer Windows tramite Telegram.

Il bot consente di eseguire le azioni quotidiane sul PC direttamente dalla chat: gestire alimentazione e audio, lavorare con file e applicazioni, ottenere screenshot, controllare i processi, usare mouse e tastiera remoti, avviare la trasmissione dello schermo e della fotocamera e molto altro.

Sono supportati **uno o più amministratori**. Ad esempio, si può concedere l'accesso a diversi utenti fidati sullo stesso computer.

Il progetto riceve aggiornamenti con correzioni, miglioramenti e nuove funzionalità.

---

## 🌟 Funzionalità principali

🔧 **Navigazione comoda** — le funzioni principali sono raccolte in sezioni chiare: sistema, trasmissione, processi, multimedia, applicazioni, plugin e altri strumenti.

> 👇 Fai clic su una sezione per espandere una mini-galleria e la descrizione.

<details open>
<summary><b>📡 Trasmissione in diretta</b></summary>

<br>

<p align="center">
  <img src="resource/image/primarymenuserver.png" width="275" align="top" alt="Scelta della modalità di trasmissione">
  <img src="resource/image/livecamera.png" width="275" align="top" alt="Fotocamera">
  <img src="resource/image/livedesktop.png" width="275" align="top" alt="Desktop">
  <img src="resource/image/desktop-func.png" width="275" align="top" alt="Funzioni">
  <img src="resource/image/liveFileManager.png" width="275" align="top" alt="Gestione file">
</p>

- **🖥️ Trasmissione in diretta** — guarda il desktop in tempo reale, scegli monitor, FPS, qualità e scala. È supportata una trasmissione audio separata: puoi ascoltare il microfono e l'audio di sistema.
  - **📁 Gestione file** — nella trasmissione è presente un gestore di file completo: sfoglia i file, usa l'anteprima, scaricali ed eliminali.
- **📸 Fotocamera** — ricevi l'immagine dalle fotocamere collegate e usa la videosorveglianza tramite Telegram. È disponibile la trasmissione audio: puoi ascoltare il microfono e l'audio di sistema.

</details>

<details>
<summary><b>🤖 Bot e impostazioni</b></summary>

<br>

<p align="center">
  <img src="resource/image/language.png" width="275" align="top" alt="Lingua dell'interfaccia">
  <img src="resource/image/botconfig.png" width="275" align="top" alt="Configurazione del bot">
  <img src="resource/image/panelbot.png" width="275" align="top" alt="Pannello del bot">
  <img src="resource/image/preferences.png" width="275" align="top" alt="Preferenze del bot">
</p>

- **🌍 8 lingue dell'interfaccia** — inglese, ucraino, russo, spagnolo, italiano, francese, tedesco e arabo.
- **🤖 Configurazione del bot** — gestisci amministratori, token, proxy, utenti e posizione della configurazione. Per ogni amministratore si può impostare separatamente l'accesso alle funzioni e alle sezioni del bot.
- **⚙️ Pannello del bot** — tramite il pannello del bot sono disponibili:
  - riavvio del bot;
  - riavvio con diritti di amministratore;
  - spegnimento del bot;
  - attivazione/disattivazione delle notifiche;
  - cambio della lingua;
  - centro aggiornamenti;
  - gestione dell'avvio automatico;
  - impostazioni;
  - ripristino della configurazione;
  - configurazione del bot;
  - scelta del profilo di prestazioni del bot.

</details>

<details>
<summary><b>🧰 Sistema e alimentazione</b></summary>

<br>

<p align="center">
  <img src="resource/image/panelsystem.png" width="275" align="top" alt="Pannello di sistema">
  <img src="resource/image/systemSection.png" width="275" align="top" alt="Gestione di Windows">
  <img src="resource/image/PowerPC.png" width="275" align="top" alt="Gestione dell'alimentazione">
</p>

- **🧰 Pannello di sistema** — accesso rapido a sistema, funzioni pericolose, pulizia, installatore di programmi, applicazioni, trasmissione in diretta, processi, media, moduli e plugin.
- **🖥️ Gestione di Windows** — alimentazione, blocco dello schermo, disconnessione, rete, Wi‑Fi, riavvio di Esplora risorse, luminosità, batteria, antifurto e sensore di movimento.
- **🔋 Gestione dell'alimentazione** — spegni, riavvia o metti in ibernazione il PC subito oppure con un timer. Sono disponibili l'inserimento manuale dell'ora e l'annullamento dell'azione pianificata.

</details>

<details>
<summary><b>🎵 Multimedia, mouse e tastiera</b></summary>

<br>

<p align="center">
  <img src="resource/image/playersettings.png" width="400" align="top" alt="Controllo multimediale">
  <img src="resource/image/devicecontrol.png" width="359" align="top" alt="Tastiera, mouse e appunti">
</p>

- **🎵 Controllo multimediale** — gestisci la riproduzione e il volume: pausa/ripresa, traccia precedente/successiva, disattivazione dell'audio e regolazione del livello del volume.
- **🖱️ Tastiera, mouse e appunti** — controlla mouse e tastiera, inserisci testo, invia combinazioni di tasti e lavora con gli appunti.

</details>

<details>
<summary><b>🖼️ Screenshot e registrazione</b></summary>

<br>

<p align="center">
  <img src="resource/image/takescreenshot.png" width="480" align="top" alt="Screenshot">
  <img src="resource/image/recording.png" width="340" align="top" alt="Registrazione">
  <img src="resource/image/recordingexample.png" width="340" align="top" alt="Esempio di registrazione dello schermo">
</p>

- **🖼️ Screenshot** — ottieni un'istantanea di uno o di tutti i monitor, attiva la visualizzazione del cursore, scegli formato dell'immagine, dimensioni e monitor predefinito.
- **🎬 Registrazione** — scatta screenshot e foto con la fotocamera, registra video dalla webcam, lo schermo di uno o di tutti i monitor e l'audio di un microfono selezionato. Per la registrazione si possono scegliere dispositivo, monitor e durata.

</details>

<details>
<summary><b>📊 Processi</b></summary>

<br>

<p align="center">
  <img src="resource/image/processmonitoring.png" width="400" align="top" alt="Monitoraggio dei processi">
  <img src="resource/image/checkprocess.png" width="400" align="top" alt="Gestione processi">
</p>

- **📊 Monitoraggio dei processi** — tieni d'occhio l'avvio delle applicazioni, usa una blacklist e ricevi notifiche sui processi rilevati o sconosciuti.
- **🗂️ Gestione processi** — visualizza i processi in esecuzione, i PID, il carico, le relazioni genitore/figlio, usa la ricerca e termina il processo selezionato.

</details>

<details>
<summary><b>🌐 Browser e applicazioni</b></summary>

<br>

<p align="center">
  <img src="resource/image/browsercontrol.png" width="275" align="top" alt="Controllo del browser">
  <img src="resource/image/installerapp.png" width="275" align="top" alt="Installazione di programmi">
  <img src="resource/image/myaplication.png" width="275" align="top" alt="Le mie applicazioni">
</p>

- **🌐 Controllo del browser** — cambia pagina, aggiorna una scheda, esegui ricerche, apri nuove schede, scorri la pagina e chiudi le schede o il browser.
- **🔧 Installazione di programmi** — installa applicazioni tramite Chocolatey: scegli le categorie, usa la ricerca, l'installazione multipla, aggiorna i pacchetti obsoleti o inserisci manualmente il nome del programma.
- **🈸 Le mie applicazioni** — aggiungi i tuoi programmi con nome e percorso del file, quindi avviali, modificali o rimuovili dall'elenco.

</details>

<details>
<summary><b>📂 Gestione file</b></summary>

<br>

<p align="center">
  <img src="resource/image/filemanager.png" width="350" align="top" alt="Gestione file">
  <img src="resource/image/Examplefilemanager.png" width="350" align="top" alt="Esempio di visualizzazione di un file">
</p>

- **📂 Gestione file** — visualizza la cartella corrente e il numero di cartelle e file, passa tra dischi e cartelle, torna indietro e gestisci i file direttamente da Telegram.

</details>

<details>
<summary><b>🔘 Autoclicker, scherzi e funzioni pericolose</b></summary>

<br>

<p align="center">
  <img src="resource/image/clicker.png" width="275" align="top" alt="Autoclicker">
  <img src="resource/image/jokemenu.png" width="275" align="top" alt="Menu degli scherzi">
  <img src="resource/image/scaryfunc.png" width="275" align="top" alt="Funzioni pericolose">
</p>

- **🔘 Autoclicker** — avvia clic automatici del mouse o della tastiera e mettili in pausa direttamente da Telegram.
- **🤡 Menu degli scherzi** — segnale acustico, avvisi di sistema, movimento caotico del mouse, blocco dello schermo, riproduzione audio, lettura vocale del testo e scuotimento della finestra attiva.
- **⚠️ Funzioni pericolose** — una sezione separata per le azioni ad alto rischio, tra cui la generazione di una BSOD e la terminazione forzata di un processo.

</details>

---

## 📂 Gestione di file e cartelle

PCGuardControl consente di lavorare con il file system del computer senza accesso diretto al desktop.

| | Funzionalità | Descrizione |
|:-:|:--|:--|
| 📁 | **Navigazione tra le cartelle** | Spostati tra le cartelle e visualizza il loro contenuto. |
| 📂 | **Creazione di cartelle** | Crea nuove cartelle nella posizione scelta. |
| ✏️ | **Rinomina** | Cambia i nomi di file e cartelle. |
| 🔍 | **Visualizzazione del contenuto** | Ottieni l'elenco di file e cartelle della cartella corrente. |
| 📥 | **Caricamento sul PC** | Invia file da Telegram al computer. |
| 📤 | **Download dal PC** | Ricevi in Telegram i file che ti servono dal computer. |
| 🚀 | **Avvio di file** | Apri file e programmi dalla cartella scelta. |
| 🗑️ | **Eliminazione** | Elimina i file e le cartelle selezionati. |
| 🔗 | **Download tramite link** | Scarica file sul PC tramite un link diretto. |

---

## 🛠️ Funzionalità aggiuntive

| | Funzionalità | Descrizione |
|:-:|:--|:--|
| 💻 | **Console** | Esegui comandi Windows da remoto. |
| ✍️ | **Inserimento di testo** | Digita testo sul computer tramite Telegram. |
| ⌨️ | **Combinazioni di tasti** | Invia scorciatoie da tastiera personalizzate. |
| 📦 | **Appunti** | Visualizza e modifica il contenuto degli appunti. |
| 👀 | **Monitoraggio degli appunti** | Ricevi notifiche quando cambiano. |
| 🗣️ | **Messaggi vocali** | Invia audio da riprodurre sul computer. |
| 🛡️ | **Firewall** | Gestisci lo stato del firewall di Windows dal bot. |
| 🖥️ | **Gestione del monitor** | Accendi o spegni il monitor. |
| ⌨️ | **Blocco dell'input** | Limita l'uso di mouse e tastiera. |
| 🪫 | **Controllo della batteria** | Monitora la carica del portatile e ricevi notifiche. |
| 🗂️ | **Riavvio di Esplora risorse** | Riavvia Esplora risorse di Windows senza riavviare il PC. |
| 🌐 | **Rete e Wi‑Fi** | Gestisci le funzioni di rete e i parametri Wi‑Fi. |
| 👮 | **Antifurto** | Attiva una modalità di protezione che può bloccare lo schermo quando rileva attività. |
| 🎥 | **Sensore di movimento** | Usa la fotocamera per rilevare il movimento. |
| 🧩 | **Moduli e plugin** | Estendi le funzionalità del bot tramite moduli separati e il gestore dei plugin. |
| 🧹 | **Pannello di pulizia** | Accesso rapido alle funzioni di pulizia. |
| 🗓️ | **Pianificazione attività** | Esegui attività a un'ora stabilita, ogni giorno o secondo un programma. |
| 💾 | **Backup della configurazione** | Crea un backup della configurazione e ripristinalo. |
| 🗃️ | **Importazione e backup dei plugin** | Importa i plugin e crea i loro backup. |
| 🔌 | **Notifiche USB** | Ricevi notifiche sul collegamento e lo scollegamento di dispositivi USB. |
| 🔒 | **Blocco delle unità USB** | Blocca l'uso delle unità USB e monitoralo. |
| 📡 | **Monitoraggio in background** | Monitora la rete e le azioni USB in background. |
| 🔁 | **Riavvio nel BIOS/UEFI** | Riavvia il computer direttamente nel BIOS/UEFI. |
| ⚡ | **Combinazione per il risparmio energia** | Scegli una combinazione per il risparmio di energia di Windows. |
| ℹ️ | **Informazioni sul computer** | Visualizza le informazioni sul computer. |
| 🪟 | **Gestione delle finestre** | Gestisci le finestre attive. |
| 🚫 | **Blocco degli utenti** | Blocca gli utenti e imposta messaggi individuali per quelli bloccati. |
| 🎹 | **Registrazione dei tasti premuti** | Registra la pressione dei tasti oltre al normale inserimento di testo. |

---

## 🖼️ Gestione dello sfondo

| | Funzionalità | Descrizione |
|:-:|:--|:--|
| 📥 | **Caricamento dell'immagine** | Salva l'immagine desiderata sul computer. |
| 🎨 | **Impostazione dello sfondo** | Invia un'immagine tramite Telegram e impostala come sfondo del desktop. |

---

## 💬 Notifiche

| | Funzionalità | Descrizione |
|:-:|:--|:--|
| 📝 | **Notifiche di sistema** | Mostra messaggi sul computer. |
| 🔔 | **Notifiche del bot** | Attiva o disattiva le notifiche tramite il pannello. |
| 🚀 | **Notifica all'avvio** | Configura la notifica all'avvio del bot: aspetto, frequenza, livello di dettaglio e campi selezionabili. |
| 📢 | **Notifica degli aggiornamenti** | Il bot può segnalare l'uscita di una nuova versione. |
| 💡 | **Suggerimenti** | Se necessario, si possono attivare suggerimenti per singole funzioni. |

---

## 🤖 Configurazione del bot

Da Telegram si può aprire un pannello di configurazione separato e gestire:

- **amministratori** — aggiungere e rimuovere amministratori, nonché impostare separatamente per ciascuno l'accesso alle funzioni e alle sezioni necessarie del bot;
- il token del bot di Telegram;
- il proxy;
- gli utenti;
- la cartella di configurazione.

---

## 🖥️ Sistemi supportati

| Sistema | Supporto | Nota |
|:--|:-:|:--|
| Linux | ❌ | Non supportato |
| macOS | ❌ | Non supportato |
| Windows 7 | ✔️ | Per l'avvio automatico può essere necessaria l'attivazione manuale tramite `msconfig` |
| Windows 8 | ✔️ | L'avvio automatico si può verificare in `Gestione attività → Avvio` |
| Windows 10 | ✔️ | Supportato |
| Windows 11 | ✔️ | Supportato |

---

## ⚠️ Informazioni importanti

> - Il progetto è **proprietario** e non ha codice sorgente aperto.
> - Le funzioni di controllo remoto, di gestione dei processi, dell'input, dei file e del sistema possono attirare l'attenzione degli antivirus.
> - Scarica il programma solo da una fonte di cui ti fidi.
> - Non usare lo stesso token di Telegram contemporaneamente in più istanze del programma.
> - Prima di usare le funzioni della sezione **Funzioni pericolose**, controlla con attenzione l'azione selezionata.
> - Usa il programma solo sul tuo computer o su dispositivi che hai il permesso di controllare.

### Che cos'è `update.exe`?

`update.exe` serve per aggiornare PCGuardControl. Permette di scaricare e installare una nuova versione senza una reinstallazione manuale completa.

### Sui rilevamenti da parte degli antivirus

Alcuni antivirus possono reagire ai programmi di controllo remoto a causa delle funzioni di lavoro con sistema, processi, file, input e rete.

Se l'antivirus mostra un avviso:

1. assicurati che il file provenga da una fonte ufficiale o fidata;
2. controlla il file con gli strumenti a tua disposizione;
3. aggiungilo alle esclusioni solo se sei sicuro dell'origine del file.

### 🚨 Esclusione di responsabilità

> **Gli sviluppatori non sono responsabili dell'uso illecito o non autorizzato del programma.**
>
> Non usare PCGuardControl per accedere a dispositivi altrui senza permesso, interferire con sistemi altrui o compiere azioni che violino la legge e i diritti di altre persone.

---

## ⚙️ Configurazione dello script

Esistono due modi per eseguire la configurazione iniziale.

### Opzione 1 — automatica

1. Avvia il programma.
2. Se `settings.ini` non è presente, verrà creato automaticamente.
3. Indica il token del bot di Telegram e l'ID dell'amministratore.

### Opzione 2 — manuale

Crea accanto al programma il file `settings.ini`:

```ini
[BotConfig]
token = YOUR_BOT_TOKEN
admin_list = 123456789, 987654321

[Proxy]
use_proxy = False
proxy_type = http
proxy_url = ip:port
proxy_user =
proxy_pass =
```

> 💡 La sezione `[Proxy]` è facoltativa. Se non usi un proxy, lascia `use_proxy = False`. Se necessario, il programma può creare automaticamente i parametri mancanti.

---

## 🌐 Configurazione del proxy

Il proxy può essere usato se la connessione diretta a Telegram non è disponibile o se serve un altro percorso di connessione.

<table>
<tr>
<td valign="top" width="50%">

**Con nome utente e password**

```ini
[Proxy]
use_proxy = True
proxy_type = http
proxy_url = 45.67.89.10:3128
proxy_user = mylogin
proxy_pass = mypassword
```

</td>
<td valign="top" width="50%">

**Senza autenticazione**

```ini
[Proxy]
use_proxy = True
proxy_type = http
proxy_url = 45.67.89.10:3128
proxy_user =
proxy_pass =
```

</td>
</tr>
</table>

Tipi supportati: `http`, `https`, `socks5`.

> ⚠️ I proxy pubblici gratuiti sono spesso instabili e possono smettere di funzionare in qualsiasi momento.

Se il proxy non è disponibile all'avvio, il bot effettua fino a **3 tentativi di connessione**, poi disattiva il proxy e si avvia con la connessione diretta. Se il proxy smette di funzionare mentre il bot è in esecuzione, anch'esso passa alla connessione diretta e invia una notifica su Telegram.

Puoi configurare o cambiare il proxy direttamente nel bot:

**Pannello del bot → Configurazione del bot → Proxy**

---

## 🔑 Come ottenere i dati per l'avvio

### 1. Token del bot di Telegram

1. Apri [@BotFather](https://t.me/BotFather).
2. Invia il comando `/newbot`.
3. Segui le istruzioni di Telegram.
4. Copia il token ricevuto nel parametro `token` del file `settings.ini`.

Esempio di formato:

```text
123456789:ABCDefghIJKLMNOPQRSTUVWXYZ
```

> 🔐 **Non comunicare a nessuno il token reale del bot.** Con esso si può ottenere l'accesso al controllo del bot.

### 2. ID Telegram dell'amministratore

Puoi ottenere il tuo ID Telegram tramite appositi bot informativi, ad esempio `@userinfobot`.

Aggiungi l'ID in:

```ini
admin_list = 123456789
```

Per più amministratori, indica gli ID separati da virgole:

```ini
admin_list = 123456789, 987654321
```

---

<div align="center">

⬆️ [Torna su](#️-pcguardcontrol)

</div>