# SpectraCross — Manuale Utente Completo

**Versione di riferimento:** 1.2.1  
**Formati supportati:** macOS Universal (`arm64` Apple Silicon + `x86_64` Intel — AU `.component` e VST3 `.vst3`), Windows x64 (VST3 `.vst3`)  
**Intervallo analizzato:** `10 Hz – 30 kHz` (512 punti logaritmici, scala musicale `C0 – B8`)

---

## Indice

1. [Panoramica e Architettura](#1-panoramica-e-architettura)
2. [Installazione e Primo Avvio](#2-installazione-e-primo-avvio)
3. [Barra Superiore (TopBar) e Controlli DSP](#3-barra-superiore-topbar-e-controlli-dsp)
4. [Le Tre Modalità di Visualizzazione](#4-le-tre-modalità-di-visualizzazione)
5. [Pannello Multi-Istanza: *Active Instances & Unmasking*](#5-pannello-multi-istanza-active-instances--unmasking)
6. [Barra *Energy Clash*, Piano Roll e Crosshair](#6-barra-energy-clash-piano-roll-e-crosshair)
7. [Mix Zones: Le 7 Bande Critiche di Riferimento](#7-mix-zones-le-7-bande-critiche-di-riferimento)
8. [Motore Psicoacustico e Pipeline Matematica](#8-motore-psicoacustico-e-pipeline-matematica)
9. [Workflow Pratici di Mixaggio e Unmasking](#9-workflow-pratici-di-mixaggio-e-unmasking)
10. [Risoluzione dei Problemi (FAQ)](#10-risoluzione-dei-problemi-faq)

---

## 1. Panoramica e Architettura

**SpectraCross** è un analizzatore spettrale multi-istanza e motore di rilevamento del mascheramento psicoacustico (*frequency unmasking*) progettato per il mixaggio chirurgico in DAW moderne (Logic Pro, Cubase, Ableton Live, Reaper, Studio One, FL Studio, Bitwig, Pro Tools via VST3/AU wrapper).

Caratteristiche architetturali chiave:
- **Zero latenza e zero impatto sul thread audio real-time**: il metodo `processBlock()` trasferisce i campioni in un buffer circolare lock-free (*Single-Producer Single-Consumer* tramite `juce::AbstractFifo`) senza allocazioni heap, mutex o chiamate di sistema.
- **Elaborazione autonoma in background**: ogni istanza possiede un thread worker dedicato che esegue FFT, balistica, analisi psicoacustica sulle 24 bande critiche di Bark e pubblica i risultati nell'`InstanceHub` centrale anche **quando la finestra del plugin è chiusa**.
- **Comunicazione in-process RCU (*Read-Copy-Update*)**: tutte le istanze caricate sulle varie tracce della sessione DAW condividono istantaneamente spettri, colori, nomi e stati di visibilità senza configurazioni di sidechain o routing manuale.

---

## 2. Installazione e Primo Avvio

### macOS (Audio Unit e VST3)
1. Scarica `SpectraCross-macOS-Universal.zip` dalla sezione **Releases** di GitHub.
2. Estrai l'archivio e copia i plugin nelle rispettive cartelle di sistema (o utente `~/Library/Audio/Plug-Ins/`):
   - **Audio Unit (Logic Pro, GarageBand, Ableton, ecc.):** `SpectraCross.component` → `/Library/Audio/Plug-Ins/Components/`
   - **VST3 (Cubase, Reaper, Studio One, Ableton, Bitwig, ecc.):** `SpectraCross.vst3` → `/Library/Audio/Plug-Ins/VST3/`
3. **Sblocco Gatekeeper (se richiesto al primo avvio):**  
   Poiché le build open-source non utilizzano una firma notarile Apple Developer a pagamento, rimuovi l'attributo di quarantena da Terminale prima di avviare la DAW:
   ```bash
   sudo xattr -cr "/Library/Audio/Plug-Ins/VST3/SpectraCross.vst3"
   sudo codesign --force --deep --sign - "/Library/Audio/Plug-Ins/VST3/SpectraCross.vst3"

   sudo xattr -cr "/Library/Audio/Plug-Ins/Components/SpectraCross.component"
   sudo codesign --force --deep --sign - "/Library/Audio/Plug-Ins/Components/SpectraCross.component"
   ```
   *(In Cubase, se il plugin fosse già finito in Blocklist, vai su **Studio > Gestione plug-in VST > Elenco dei plug-in bloccati**, seleziona `SpectraCross.vst3` e clicca **Riattiva**).*

### Windows (64-bit VST3)
1. Scarica `SpectraCross-Windows-x64.zip` dalla sezione **Releases** di GitHub.
2. Estrai e copia la cartella `SpectraCross.vst3` in `C:\Program Files\Common Files\VST3\`.
3. Il binario utilizza il runtime MSVC linkato staticamente (`/MT`), quindi non richiede l'installazione separata di pacchetti Visual C++ Redistributable.

### Primo utilizzo in sessione
Inserisci **SpectraCross** come ultimo effetto (o nel punto di monitoraggio desiderato) su tutte le tracce che vuoi confrontare (es. *Drums*, *Bass*, *Guitar*, *Voce*). Non è necessario configurare alcun bus di sidechain: ogni istanza rileva automaticamente le altre tramite l'`InstanceHub` e appare nel pannello **Instances**.

---

## 3. Barra Superiore (TopBar) e Controlli DSP

La barra superiore (`40 px`) raccoglie tutti i controlli di identità della traccia, modalità di visualizzazione e parametri del motore FFT. Tutti i parametri DSP sono automabili e salvati nello stato del progetto DAW (APVTS).

| Controllo (da sx a dx) | Opzioni / Valori | Descrizione |
| :--- | :--- | :--- |
| **Campione Colore** | Click sinistro | Apre il selettore colore (*Track Color Palette*) con 12 preset DAW, slider R/G/B e campo esadecimale Hex per l'istanza corrente. |
| **Nome Traccia** | Campo di testo | Mostra il nome rilevato dalla DAW (es. *drums*, *bass*, *voce*). È modificabile manualmente in qualsiasi momento con `Invio` o perdita di focus. |
| **View Mode** | `View: Spectrum` *(default)*<br>`View: Spectrogram 2D`<br>`View: Waterfall 3D` | Cambia istantaneamente la modalità grafica del display principale tra spettro RTA, spettrogramma temporale 2D e cascata 3D. |
| **Summation Mode** | `Stereo` *(default)*, `Mono`, `Mid`, `Side`, `Max-Peak` | Definisce come vengono sommati i canali L/R prima dell'analisi:<br>• **Stereo / Mid**: `(L + R) * 0.5`<br>• **Mono**: media su tutti i canali disponibili<br>• **Side**: `(L - R) * 0.5` (componente stereofonica laterale)<br>• **Max-Peak**: `max(|L|, |R|)` istante per istante |
| **FFT Size** | `2048 pts`, `4096 pts` *(default)*, `8192 pts` | Risoluzione in frequenza della trasformata (con **75% di overlap**):<br>• **2048**: risposta temporale più rapida sui transienti.<br>• **4096**: equilibrio ottimale tra dettaglio in bassa frequenza e reattività.<br>• **8192**: massima precisione chirurgica sotto i 100 Hz (basso/cassa). |
| **Window Type** | `Blackman-Harris 7T` *(default)*, `Hann` | Funzione di finestratura con normalizzazione del guadagno coerente (una sinusoide a `0 dBFS` misura esattamente `0.0 dBFS`):<br>• **Blackman-Harris 7T**: lobi laterali ultra-bassi per misure ad altissima dinamica.<br>• **Hann**: lobo principale leggermente più stretto, ideale per separare armoniche vicine. |
| **Tilt Slope** | `Flat (0 dB)`, `+3.0 dB/oct`, `+4.5 dB (Pink)` *(default)*, `+6.0 dB/oct` | Pendenza di inclinazione centrata a `1000 Hz` per compensare la naturale distribuzione energetica della musica:<br>• **Flat**: risposta lineare matematica (ideale per segnali di test e sinusoidi).<br>• **+4.5 dB/oct**: curva psicoacustica standard (tipo FabFilter Pro-Q), rende il rumore rosa/mix bilanciati visivamente orizzontali. |
| **dB Range** | `48 dB Range` (`-36 .. +12 dB`)<br>`72 dB Range` (`-60 .. +12 dB`) *(default)*<br>`96 dB Range` (`-90 .. +6 dB`) | Escursione verticale dell'asse dB e della mappa termica dello spettrogramma. |
| **Peak Hold** | `Off`, `1s`, `2s` *(default)*, `5s`, `Infinite` | Trattiene la linea sottile di picco massimo per il tempo selezionato prima di decadere a `25 dB/s`. |
| **Mix Zones** | Checkbox ON/OFF *(default ON)* | Mostra/nasconde le 7 bande verticali di riferimento per le aree problematiche del mix. |
| **Piano** | Checkbox ON/OFF *(default ON)* | Mostra/nasconde il blocco inferiore composto dalla barra **Energy Clash** + **Piano Roll C0–B8**. |
| **Freeze** | Pulsante toggle | Congela l'analisi spettrale corrente nell'istanza locale per ispezionare un istante preciso senza interrompere la riproduzione della DAW. |
| **Instances (N)** | Pulsante toggle | Mostra il numero totale di istanze SpectraCross attive nella sessione e apre/chiude la sidebar **Active Instances & Unmasking**. |

---

## 4. Le Tre Modalità di Visualizzazione

### 4.1 `View: Spectrum` (Spettro di Frequenza Istantaneo RTA)
È la vista predefinita per il confronto diretto delle curve di livello:
- **Curva Locale**: tracciata con linea luminosa piena, riempimento verticale sfumato e linea superiore di **Peak-Hold**.
- **Curve Remote**: tutte le altre istanze visibili vengono sovrapposte come curve semi-trasparenti nel colore assegnato a ciascuna traccia.
- **Alone di Collisione SMR**: nelle bande di frequenza in cui una o più tracce remote mascherano la traccia locale, appare un'area pulsante rosso-arancio proporzionale alla gravità del mascheramento.
- **Interpolazione Cubica Monotona (Zero-Spike)**: il campionamento dai bin FFT lineari ai 512 punti logaritmici impiega un'interpolazione spline cubica monotona *Fritsch-Carlson / Catmull-Rom* alle basse frequenze (dove i bin FFT sono più larghi dei pixel), garantendo fianchi perfettamente lisci anche su sinusoidi pure (es. `100 Hz`), e il rilevamento di picco continuo alle alte frequenze per preservare i transienti.

### 4.2 `View: Spectrogram 2D` (Spettrogramma Temporale a Intensità Colore)
Rappresenta l'evoluzione dell'energia spettrale nel tempo:
- **Assi**: asse X = frequenza logaritmica (`10 Hz – 30 kHz`, allineata 1:1 con il Piano Roll e la barra Energy Clash); asse Y = tempo trascorso (ultimi **`3.0 secondi`** a `60 FPS`, `180` slice storiche). Il segnale più recente (`NOW 0.0s`) entra dal bordo inferiore e scorre verso l'alto fino a `-2.5s / -3.0s`.
- **Scala Cromatica Termica**: mappa il livello normalizzato nel `dB Range` attivo secondo 8 stadi ad alto contrasto:
  `Nero Ossidiana (silenzio)` → `Blu Indaco` → `Ciano Elettrico` → `Verde Smeraldo` → `Giallo Ambra` → `Arancio Fuoco` → `Rosso Cremisi` → `Bianco Incandescente (0 dBFS)`.
- **Evidenziazione Clash**: quando `Mix Zones` / collision overlay è attivo, le zone temporali con clash severo (`> 35%`) ricevono una sfumatura magenta-rossa.
- **Legenda e Readout Temporale**: in alto a sinistra è presente la barra di calibrazione in dB; passando il mouse sullo spettrogramma il badge del crosshair mostra l'esatta energia registrata in quel punto e in quell'istante temporale (es. `440.0 Hz   A4 (+0 ct)   -14.2 dB @ -1.25s`).

### 4.3 `View: Waterfall 3D` (Cascata Temporale Tridimensionale)
Mostra lo storico recente sotto forma di 36 creste spettrali 3D disposte in profondità:
- Usa un algoritmo di occlusione *Painter's back-to-front* in cui i profili più recenti davanti coprono in modo pulito quelli più vecchi sullo sfondo, sfumandoli progressivamente.
- Le creste fondono il colore della traccia locale con la scala termica del livello di picco (e il rosso nelle aree di clash).
- Sul piano frontale più vicino (`depth = 0`) vengono disegnate anche le curve delle tracce remote attive per un confronto immediato tra la storia della traccia corrente e il segnale istantaneo delle altre tracce.

---

## 5. Pannello Multi-Istanza: *Active Instances & Unmasking*

Premendo **`Instances (N)`** in alto a destra si apre la sidebar dedicata alla gestione dell'intero mix.

### Controllo `SMR Sensitivity` (`-12.0 dB` .. `+6.0 dB`, default `0.0 dB`)
Regola la soglia di **Signal-to-Mask Ratio (SMR)** oltre la quale una frequenza viene considerata mascherata:
- **Valori positivi (es. `+3.0 dB` / `+6.0 dB`)**: analisi più severa/sensibile — segnala un clash anche quando la traccia locale è di poco superiore o vicina al livello mascherante della traccia remota.
- **Valori negativi (es. `-6.0 dB` / `-12.0 dB`)**: analisi più permissiva — evidenzia solo i mascheramenti gravi in cui la traccia remota sovrasta nettamente quella locale.

### Cosa significano le percentuali (`Clash XX%` e `REF TARGET`)
Nel pannello ogni riga rappresenta un'istanza attiva nella DAW (anche se la sua finestra è chiusa):
- **`REF TARGET` (sulla traccia `(Local)`)**: indica che la finestra aperta appartiene a questa traccia, la quale funge da **bersaglio di riferimento**.
- **`Clash XX%` (sulle tracce remote)**: indica **quanta quota dello spettro udibile della traccia Local viene coperta/mascherata da quella specifica traccia remota**, pesata in base all'energia effettiva delle bande critiche di Bark della traccia locale sopra `-70 dB`:
  - **Verde (`< 15%`)**: sovrapposizione trascurabile o fisiologica.
  - **Giallo/Ambra (`15% – 35%`)**: conflitto moderato, valutare leggera scultura EQ o panning.
  - **Rosso (`> 35%`)**: clash severo, la traccia remota sta compromettendo la intelligibilità della traccia locale in una o più bande fondamentali.

### Controlli per ogni riga traccia
- **Checkbox a sinistra**: attiva/disattiva la visualizzazione della curva di quella traccia sul grafico.
- **Campione Colore (quadrato colorato)**:
  - **Click sinistro**: apre il selettore colore completo intitolato `Color: <Nome Traccia>` per personalizzare il colore di **qualsiasi istanza** (locale o remota), con sincronizzazione istantanea via `InstanceHub`.
  - **Click destro**: scorre rapidamente in avanti tra i 12 colori preset DAW.
- **Pulsanti `S` (Solo) e `M` (Mute)**: contrassegnano lo stato Solo/Mute dell'istanza nel registro del mixer visuale.

---

## 6. Barra *Energy Clash*, Piano Roll e Crosshair

Nella parte inferiore della finestra (attivabile/disattivabile con il toggle **Piano**) sono presenti due fasce sincronizzate logaritmicamente con il grafico superiore:

1. **Riga Heatmap *Energy Clash* (`18 px`, sopra i tasti del pianoforte)**:
   - Visualizza in tempo reale i 512 bin di frequenza indicando dove l'energia della traccia locale e quella delle tracce remote visibili entrano in conflitto.
   - Scala cromatica continua da meno grave a più grave (riassunta nella legenda a sinistra):
     - **Lieve**: Verde Smeraldo (`#06D6A0`)
     - **Medio**: Giallo / Ambra (`#FFD166`)
     - **Alto**: Arancio Intenso (`#FF6B00`)
     - **Grave**: Rosso Cremisi (`#FF1E42`)
   - Questa barra rimane sempre visibile e leggibile in tutte e tre le modalità grafiche (`Spectrum`, `Spectrogram 2D` e `Waterfall 3D`), rendendo immediato individuare le note o le ottave esatte in cui intervenire con l'EQ.

2. **Mini Piano Roll (`24 px`, da `C0` ~16.35 Hz a `B8` ~7902 Hz)**:
   - Evidenzia dinamicamente il tasto corrispondente alla frequenza puntata dal cursore.
   - **Crosshair & Badge**: muovendo il mouse sul grafico appaiono gli assi mirino e un badge flottante con:
     - Frequenza esatta (`Hz` o `kHz`)
     - Nota musicale e deviazione in centesimi di semitono (`es. A4 (+0 ct)`)
     - Livello in `dB` (e offset temporale nella modalità `Spectrogram 2D`).

---

## 7. Mix Zones: Le 7 Bande Critiche di Riferimento

Quando **Mix Zones** è attivo, la parte superiore del grafico evidenzia 7 regioni frequenziali note nel mixaggio professionale:

| Zona | Intervallo | Descrizione tipica |
| :--- | :--- | :--- |
| **Sub / Infrasound** | `10 Hz – 30 Hz` | Ronzio DC, sub-armoniche non udibili, spreco di headroom. |
| **Bottom / Low End** | `30 Hz – 100 Hz` | Fondamentale di cassa (Kick) e basso; zona primaria di mascheramento in gamma bassa. |
| **Warmth / Mud** | `200 Hz – 400 Hz` | Calore vs fango (*mud*), risonanze di cassa acustica e accumulo tra strumenti. |
| **Honk / Boxiness** | `500 Hz – 1000 Hz` | Effetto cartone/scatola (rullante, chitarre), risonanze nasali nei medi. |
| **Harshness / Bite** | `2.5 kHz – 4.5 kHz` | Risonanza del canale uditivo; aggressività e fatica d'ascolto. |
| **Sibilance** | `5.0 kHz – 8.5 kHz` | Sibilanti vocali (`'s'`, `'t'`), brillantezza di piatti e transienti. |
| **Hiss / Air** | `10 kHz – 20 kHz` | Aria, respiro, fruscio di nastro/microfono e apertura sulle alte. |

---

## 8. Motore Psicoacustico e Pipeline Matematica

1. **Analisi FFT e Balistica**:
   - Finestre normalizzate per guadagno coerente (`sum(w) / N`), con fattore di scala single-sided (`2x` per i bin positivi, `1x` per DC/Nyquist).
   - Ballistica indipendente su **Attack** (`0 – 100 ms`, default `10 ms`) e **Decay** (`50 – 3000 ms`, default `800 ms`), calcolata sul passo di avanzamento effettivo (`hopSize / sampleRate`).
2. **24 Bande Critiche di Bark (Formula di Traunmüller)**:
   $$z(f) = 26.81 \cdot \frac{f}{1960 + f} - 0.53$$
3. **Funzione di Spreading Psicoacustico (*Schroeder / Traunmüller*)**:
   - Offset di auto-mascheramento: `-6.0 dB`.
   - Diffusione verso le frequenze inferiori (`deltaZ <= 0`): pendenza ripida di `+27 dB/Bark`.
   - Diffusione verso le frequenze superiori (`deltaZ > 0`): pendenza dipendente dal livello di eccitazione `-(24 + 0.230 * L_i) dB/Bark`.
4. **Signal-to-Mask Ratio (SMR)**:
   - Per ogni banda Bark `b` in cui il segnale locale è udibile (`> -70 dB`), viene calcolato `SMR = E_local(b) - M_remote(b)`.
   - Se `SMR < smrThresholdDb`, la violazione viene normalizzata su un intervallo di `18 dB` (`[0.0 .. 1.0]`), combinata con il confronto fine sui 512 bin per la barra *Energy Clash* e pesata per l'energia locale della banda per calcolare `Clash %`.

---

## 9. Workflow Pratici di Mixaggio e Unmasking

### Caso 1: Separare Cassa (Kick) e Basso (Bass)
1. Inserisci SpectraCross sulle tracce **Kick** e **Bass**.
2. Apri SpectraCross sul **Bass**, attiva **Instances** e imposta `FFT Size: 8192 pts` su entrambe per la massima risoluzione sotto i `100 Hz`.
3. Osserva la barra **Energy Clash** sopra il Piano Roll tra `40 Hz` e `100 Hz`: vedrai esattamente su quali note (es. `E1` / `G1`) l'arancio/rosso si accende quando colpisce la cassa.
4. Usa un EQ dinamico o sidechain sul basso esattamente alla frequenza indicata dal crosshair fino a portare `Clash %` sotto il `15-20%`.

### Caso 2: Far emergere la Voce su Chitarre e Synth
1. Apri SpectraCross sulla traccia **Voce** (`REF TARGET`).
2. Nel pannello **Instances**, guarda quale traccia ha il valore **`Clash %`** più alto (es. *guitar* al `42%`).
3. Passa temporaneamente alla vista **`View: Spectrogram 2D`** per vedere nel tempo se il conflitto nella zona `Harshness / Bite` (`2.5 – 4.5 kHz`) o `Warmth / Mud` (`200 – 400 Hz`) è costante o legato solo a specifici accordi/sillabe.
4. Scava leggermente di `1.5 – 3 dB` sulla traccia remota (es. *guitar*) nella zona evidenziata dalla barra **Energy Clash**.

### Caso 3: Analisi stereo Mid/Side di un Master o Bus
1. Carica SpectraCross sul Master Bus.
2. Imposta `Summation Mode` su **`Side`** e `Tilt Slope` su **`+4.5 dB (Pink)`**.
3. Verifica che nella zona **Sub / Infrasound** e **Bottom / Low End** (`< 100 Hz`) non ci sia energia eccessiva in `Side`, per garantire compatibilità mono e solidità sui sistemi da club.

---

## 10. Risoluzione dei Problemi (FAQ)

- **Le altre tracce non compaiono nel pannello Instances:**  
  Assicurati che in ogni traccia sia inserita un'istanza di SpectraCross (non è necessario tenerne aperte le finestre). Se la tua DAW usa il *sandbox per singolo processo* (es. opzioni di isolamento plugin per istanza in Bitwig o Reaper), disattiva il sandboxing separato per SpectraCross in modo che le istanze condividano lo stesso spazio di processo per l'`InstanceHub`.
- **La mia DAW (es. Cubase) mostra la traccia come "Track 1" invece del nome reale:**  
  Alcuni host VST3/AU non espongono dinamicamente il colore o il nome traccia tramite `updateTrackProperties`. Puoi rinominare e colorare manualmente qualsiasi traccia direttamente dalla TopBar o dal campione colore nella sidebar **Instances**.
- **Come reimpostare la risposta lineare per misure di test (es. sinusoide a 100 Hz):**  
  Imposta `Tilt Slope` su **`Flat (0 dB)`** e `Summation Mode` su **`Stereo`** o **`Mono`**: una sinusoide pura a `0 dBFS` misurerà esattamente `0.0 dBFS` con fianchi completamente lisci.
