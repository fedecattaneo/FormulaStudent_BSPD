# FSAE_BSPD
Schema per realizzare il componente BSPD "Brake system plausibility device" seguendo il regolamento di formula Student dell'anno 2024.  
Nel progetto utilizzo il circuito integrato "NE555", scelta legata ad un'attività universitaria.  
Gli spazi e le piste della scheda non sono ottimizzate.  
La documentazione presente all'interno del README è in italiano ma verrà tradotta in inglese


Schematic to build the BSPD ("Brake System Plausibility Device") component following the 2024 Formula Student rules.  
In this project, I use the "NE555" integrated circuit, a choice tied to a university assignment.  
The board spacing and traces are not optimized.  
The documentation in the README is in Italian, but it will be translated into English.

For LTSpice -> LTSpice_BSPD.asc

For Eagle -> PCB_BSPD.brd and PCB_BSPD.sch

# Introduzione

Auto elettrica<br>
due motori posteriori<br>
Il BSPD è un circuito standalone non programmabile, utilizzato nel circuito di sicurezza per il controllo dei sensori del pedale del freno e la misura della potenza erogata.<br>
Il BSPD è un componente obbligatorio richiesto dal regolamento del campionato di formula ATA e formula SAE.<br>
Fa parte del circuito di spegnimento (SDC "Shut Down Circuti"), un circuito di sicurezza presente all'interno della vettura che permette, in caso di condizioni di fail, l'interruzione dell'erogazione di potenza da parte degli inverter ai motori.
<img width="50%" alt="sdc" src="https://github.com/user-attachments/assets/02c193b4-9ce2-43ba-b902-ba69eefb9042" />

---

## Regolamento
**Regole principali:**

- Deve essere un circuito standalone non programmabile e deve aprire l'SDC nel caso in cui avviene una frenata brusca mentre vengono erogati >=5kW ai motori.
- L'SDC deve rimanere aperto fino al riavvio del LVMS ( "Low Voltage Master Switch") oppure il BSPD si resetta se la condizione di apertura non è più presente per più di 10 secondi
- L'azione di apertura del SDC avviene se la condizione di implausibilità persiste per più di 500ms
- Per identificare la frenata brusca deve essere utilizzato un sistema di pressione del freno.<br>La soglia deve essere scelta in modo tale da non far avenire il bloccaggio delle ruote e in modo tle che la pressione del freno sia <= di 30 bar.
- Per misurare la potenza erogata, viene utilizzato un sensore di corrente DC.<br>La soglia viene scelta all'equivalente di <=5kW al massimo voltaggio del TS ("Tractive System").

**Altre regole:**

- Il BSPD deve essere alimentato direttamente dal LVMS
- Per standalone si intende che non ci siano funzioni addizionali implementate all'interno del PCB.<br>Le interfacce devono essere ridotte ai segnali minimi necessari, cioè l'alimentazione, i sensori richiesti e l'SDC.<br>I segnali di alimentazione e dei sensori non devono essere instradati attraverso altri dispositivi prima di entrare nel BSPD.

# Schema a blocchi

Come primo passo abbiamo realizzato uno schema a blocchi rappresentante i componenti utili a svolgere le funzioni richieste dal regolamento.<br>
Come convenzione abbiamo usato segnale logico alto individua un errore, livello logico basse individua stato sicuro

1. all'ingresso della porta OR abbiamo collegato i segnali di uscita dei comparatori del **Master Power Sensor** e del **Brake pressure sensor** per individuare condizioni di corto circuito e di circuito aperto, cioè presenza di guasti dei sensori (livello logico alto)
2. All'ingresso della porta AND abbiamo collegato i segnali per individuare se si sta effettuando una frenata brusca in contemporanea all'erogazione di una potenza superiore a 5kW
3. La porta OR serve ad individure la condizione "se è presente uno di questi errori" allora all'uscita della porta logica troviamo un livello logico alto
4. Se un errore persiste per più di 500ms ( livello = 0) allora dobbiamo aprire il relè e interrompere l'erogazione di potenza ai motori, settando il latch portandolo a stato logico = 1
5. Se il circuito viene resettato tramite il power cycle o la condizione di safe è presente per più di 10 secondi, allora resettiamo il latch a stato logico = 1 per chiudere il contatto e alimentare il relè

| S | R | Q | !Q |
| :--- | :--- | :--- | :--- |
| 0 | 0 | hold | hold |
| 0 | 1 | 0 | 1 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | proibited | proibited |

Il circuito viene alimentato da una batteria a bassa tensione, da 24V.<br>
Per semplificare la scheda e portare un solo tipo di alimentazione, dobbiamo scegliere una tensione di alimentazione comune per tutti i componenti, scelta che verrà fatta in corso di progettazione quando avremo una visione d'insieme di tutti i componenti.

# Scelta singoli componenti

## Comparatori

Per poter comparare i segnali di ingresso dei sensori con determinati valori di soglia, all'interno del circuito dobbiamo utilizzare dei comparatori.

Esistono diverse tipologie di comparatori:<br>
differenziale, di precisione, ad uso generale<br>
I segnali che dobbiamo gestire sono a basse frequenze, poichè cambiano in base a come il pilota preme il pedale del freno e dell'accelleratore, quindi questo aspetto non incide sulla scelta del comparatore.<br>
L'aspetto importante per la scelta del comparatore, nel nostro caso, è la tipologia di output:<br>
Open collector, Open drain, Push-pull, Rail to rail.<br>
Per poter decidere quale tipologia di comparatore dobbiamo capirne le differenze. [[5]](#bibliografia)

### Op-Amp, configurazione non invertente

Utiliziamo un op-amp senza feedback, per comparare il voltaggio di due segnali analogici in ingresso e produrre il segnale di uscita basandosi sulla comparazione, determinando quale segnale è il più alto.<br>
Usando un Op-Amp in configurazione open-loop abbiamo che Vout vale A(V+ - V-), con A il guadagno e V+, V- ai voltaggi dell'ingresso non invertente e di quello invertente. [[4]](#bibliografia)

<img width="50%" alt="opamp01" src="https://github.com/user-attachments/assets/0d654891-cd53-4e38-8a30-7961f77f8ee4" />

Può essere comparato ad un dispositivo bistabile poichè può avere solo due possibili stati di output, +Vcc (tensione di alimentazione) o -Vcc (massa).<br>
Se V+ è maggiore di V- allora Vout corrisponde al livello alto (+Vcc)<br>
Se V- maggiore V+ allora Vout corrisponde al livello basso (-Vcc)

<img width="50%" alt="opamp02" src="https://github.com/user-attachments/assets/520fa831-2e82-4973-a06d-b81b02b0d5f0" />

#### amplificatore non invertente con isteresi

Essendo un segnale d'ingresso lento e non sapendo se sia un segnale disturbato, dobbiamo mettere un feedback positivo.<br>
Questo viene fatto per evitare che le interferenze sul segnale in ingresso causino la commutazione dell'ingresso al di sopra e al di sotto del valore di soglia, generando in uscita un segnale errato.<br>
Questo è chiamato anche **Trigger di Schmitt** (non invertente):<br>
Il dispositivo è caratterizzato da due livelli di riferimento, Vtl e Vth, grazie ai quali avviene la commutazione.<br>
Se Vin maggiore di VtH in uscita avremo il livello massimo, se Vin minore di VtL in uscita avremo il valore minimo.<br>
L'ampiezza dell'intervallo delimitato da VtL e VtH è chiamata **Isteresi**

<img width="50%" alt="isteresi" src="https://github.com/user-attachments/assets/9eeaceec-ce72-43d5-a53c-218180bab8d6" />

nel nostro caso -Vsat coincide con la massa (circa 0V) ed è a soglie non simmetriche. [[2]](#bibliografia)<br>
Per calcolare i valori di soglia usiamo le seguenti formule:

<img width="50%" alt="vtlvth" src="https://github.com/user-attachments/assets/c3e77991-2de8-41f5-a628-7767b1dee615" />

Per il calcolo dell'isteresi:

<img width="50%" height="225" alt="vh" src="https://github.com/user-attachments/assets/a52aef8f-2793-485c-b5a9-79057a5aed75" />

Per il valore medio:

<img width="50%" height="238" alt="vtm" src="https://github.com/user-attachments/assets/4feeda09-b96c-4a86-9a47-df6e315516fe" />

---

- Gli amplificatori operazionali sono ottimizzati per operazioni lineari, dove i segnali di ingresso sono allo stesso segnale di tensione e lo stadio di uscita è progettato per produrre una Vout lineare che non è satura per lunghi periodi di tempo.
- Considerando il componente LT1001, un problema degli op-amp è il doverli alimentare con una tensione maggiore rispetto al valore atteso in uscita, quando il segnale è alto.<br>Se utilizzassimo una Vcc pari a 5V, in uscita quando il segnale è a livello alto, otteniamo Vout = 4.06V

Preferiamo quindi indirizzarci sull'utilizzo di componenti dedicati, i comparatori, perchè lo stadio di uscita è ottimizzato per operazioni continue e sature.

### Rail-to-rail

Lavorando a basse tensioni (5V) dobbiamo usare componenti che lavorino vicino alla tensione di alimentazione, poichè gli op-amp, o i comparatori, hanno tensioni di uscita più basse rispetto a quelli di alimentazione, quindi lavorando a basse tensioni abbiamo una gamma dinamica limitata per l'uscita.<br>
I comparatori rail to rail pilotano l'uscita (e gli ingressi) vicino alla tensione di alimentazione e quindi ci permettono di avere una gamma dinamica più ampia. [[5]](#bibliografia)<br>
Altre differenze rispetto ad un comparatore (o op-amp) sono:

- Basso ritardo di propagazione: basso tempo di commutazione dell'uscita rispetto al cambiamento dell'ingresso
- Bassi consumi: generalmente il consumo di questi componenti è vicino ai 10uA rispetto ai 100uA degli op-amp
- Isteresi: data dalla struttura interna del comparatore rail to rail

Il comparatore scelto è il modello LT1720.<br>
Non inseriamo una resistenza in retroazione positica poichè l'op-amp include l'isteresi.

<img width="50%" alt="comparatori01" src="https://github.com/user-attachments/assets/e695f2f6-902a-40ea-956d-83fbd84928c8" />

---

### Comparatore per pressione freno maggiore di 30 bar

come esempio di funzionamento consideriamo il comparatore utilizzato per individuare quando il pilota esegue un hard braking.<br>
In ingresso del morsetto - è presente il valore di riferimento calcolato basandoci sul datasheet del sensore del freno

<img width="50%" alt="sens freno" src="https://github.com/user-attachments/assets/8392aeb4-2542-4256-9dab-02f9aef71c83" />

Da datasheet quando il sensore legge una pressione di 30 bar, in output genera un segnale di 0.95V (considerando che il sensore genera un segnale che va da 0.5V a 4.5V).<br>
La simulazione tramite LTSpice ha prodotto il seguente risultato:

<img width="50%" alt="grafico freno" src="https://github.com/user-attachments/assets/3b4e3bd6-363d-4d3f-9fd2-3665675e85cb" />


Quando il segnale del sensore del freno (verde) è maggiore del segnale di riferimento (rosa), l'output del comparatore passa dallo stato di basso livello, allo stato di alto livello (rosso).

### Comparatori per CTOCTO e circuito aperto

I comparatori U6-U9 vengono utilizzati per individuare situazioni di Corto circuito e di circuito aperto, per fare questo sfruttiamo la caratteristica dei sensori, i quali hanno un output che varia da 0,5V a 4,5V.<br>
**U8-U9** confrontiamo il segnale dei sensori con un valore di riferimento pari a 0,3V, se il segnale dei sensori è minore di 0.3V possiamo assumere che siamo in presenza di circuito aperto.<br>
**U6-U7**confrontiamo il segnale dei sensori con un valore di riferimento pari a 4,5V, se il segnale dei sensori è maggiore di questo valore, possiamo assumere che siamo in presenza di un corto circuito.

# porte logiche

All'interno di ltspice abbiamo utilizzato delle porte logiche universali, senza introdurre modelli che si possono trovare in commercio.

### AND A1

La porta logica **A1** ha in ingresso i segnali generati dall'hard braking e dall'erogazione di una potenza pari o superiore a 5kW, questa porta AND genererà un segnale di alto livello (stato fail) quando entrambi gli ingressi della porta saranno ad un livello logico alto.

### OR A2

La porta logica **A2** ha in ingresso i segnali dei 4 comparatori utilizzati per individuare situazioni di corto circuito o di circuito aperto.<br>
Se almeno un comparatore ha un livello logico alto all'uscita, allora la porta logica produrrà anchessa un segnale di valore alto in uscita.

### OR A3

La porta logica **A3** viene utilizzata per attivare l'uscita nel caso in cui almeno una delle precedenti porte logiche producano un valore logico alto in uscita.

<img width="50%" alt="logic" src="https://github.com/user-attachments/assets/73c32091-b5b1-4c4c-b323-2a656462f86f" />

# Condensatori C8-C9

Per il countdown di 0.5s abbiamo utilizzato un condensatore in uscita della porta logica A3.<br>
Il tempo di carica di un condensatore è di t=5\*R\*C, avendo t=0,5 e ipotizzando l'utilizzo di un condensatore C = 10 uF, ricaviamo il valore della resistenza di 62k.

<img width="50%" alt="cond" src="https://github.com/user-attachments/assets/cd6a4f07-d18b-4a23-8026-993b728f17f4" />

Come possiamo vedere dalla simulazione,quando la porta OR è a livello logico alto (rosso), per far si che il condensatore raggiunga circa 2,7V (verde) sono necessari circa 0.5s

<img width="50%" height="411" alt="caricacond" src="https://github.com/user-attachments/assets/af32135a-522d-40db-9994-6bd54d4fbe17" />

# NE555

All'interno del circuito devo utilizzare:

- Un timer per contare un errore che dura per più di 0,5s
- Un timer per verificare che non siano presenti errori per più di 10s
- Un latch sr, viene settato, portando l'uscita a 1, nel caso in cui non siano presenti errori (dal timer di 10s e dal segnale di power cycle), e viene resettato, portando l'uscita a 0, nel caso in cui ci siano errori per più di 0,5s.

Per fare questi componenti utiliziamo l'NE555 in differenti configurazioni.

---

### Descrizione

<img width="50%" alt="connection-block-diagram-of-555-timer (1)" src="https://github.com/user-attachments/assets/63038473-d8f1-4164-ad94-e5e987788521" />


Il dispositivo è dotato di 8 pin: [[3]](#bibliografia)
- **1**: polo negativo di alimentazione, generalmente collegato a massa
- **2**: pin collegato al morsetto - del comparatore , che ha 1/3 Vcc al morsetto +. Se la tensione al morsetto - è minore di 1/3 Vcc allora avviene il trigger (livello alto in uscita al comparatore) ci permette di avviare il timer.
- **3**: pin dove viene portato il risultato del timer (segnale di output).
- **4**: pin utilizzato per ripristinare il flip flop interno al NE555. Questo viene resettato se al pin 4 è presente un'alimentazione minore di 0,7V. Nel caso in cui non si voglia utilizzare, viene collegato a Vcc.
- **5**: su questo morsetto la tensione può variare da Vcc a quasi 0, può essere usato per modificare i tempi. Se non viene utilizzato si collega un condensatore collegato a massa, di 10nF, per filtrare la tensione di riferimento.
- **6**: pin di ingresso che compara 2/3Vcc con un valore di soglia, se il valore è maggiore di 2/3Vcc, setta il flip flop e porta l'uscita dell'NE555 a zero.
- **7**: pin utilizzato per scaricare il condensatore del temporizzatore, presente nel circuito esterno al dispositivo.
- **8**: Pin al quale viene collegata la tensione di alimentazione, nel nostro caso 5V.

---

### Timer

Per la funzione di timer, da 0.5s e 10s, usiamo l'NE555 in configurazione monostabile.<br>
Significa che nel sistema è presente un solo stato stabile in uscita, se arriva un evento esterno si va in uno stato quasi stabile, cioè che permane per un determinato tempo t, con t=1.1\*R\*C, dopo di che tornerà nello stato stabile. [[3]](#bibliografia)

<img width="50%" alt="singolo10s" src="https://github.com/user-attachments/assets/a0730b04-af7c-4e50-92a7-b1b6910248cb" />

Tra alimentazione e pin 7 colleghiamo la resistenza R, tra pin 7 e massa il condensatore; questi due componenti servono a regolare la durata dell'impulso.<br>
Colleghiamo il pin 6(soglia) con il 7(scarica).<br>
Se l'ingresso trigger è a livello alto, lo stato di uscita dell'NE555 è basso.<br>
Il comparatore collegato al set del flip flop ha come ingressi il pin trigger (pin 2, morsetto -) e Vcc/3 (morsetto +); essendo il trigger maggiore di Vcc/3, in uscita abbiamo un livello logico basso.<br>
Il BJT interno diventa saturo e porta il pin 6 a potenziale 0.<br>
Essendo gli ingressi del flip flop interno a 0 lo stato dell'uscita si conserva.<br>
Quando il valore del tigger è minore di Vcc/3 allora Vout=Vcc.<br>
Il BJT si chiude e il condensatore si carica fino a Vcc tramite la resistenza esterna R; quando il pin 6 (soglia) raggiunge 2/3Vcc abbiamo S=0 e R=1.<br>
S=0 poichè il pin 2 collegato al morsetto - del comparatore interno (sull'ingresso set del flip flop) risulta maggiore di Vcc/3.<br>
R=1 poichè il pin 6 collegato al morsetto + del comparatore interno (sull'ingresso reset del flip flop) risulta maggiore di 2/3Vcc.<br>
Otteniamo Q=Vout=0 e il BJT torna in saturazione (QN =1) riportando S=R=0 mantenendo lo stato stabile basso.<br>
Con questa configurazione, durante il tempo in cui lìuscita è alta, applicando altri impulsi al trigger, l'usita non viene influenzata e lo stato alto termina dopo il tempo fissato da R e C iniziato dopo il primo impulso.

---

<img width="50%" alt="mononoretrig" src="https://github.com/user-attachments/assets/7a7a1d2d-58c1-4644-9535-892a4836605e" />

Come da simulazione, quando avviene il primo impulso di trigger (verde) a t=1s, l'uscita (rosa) passa da livello basso ad alto, il condensatore inizia a caricarsi (blu) e solo quando si raggiunge un valore pari a 2/3Vcc il segnale torna a livello basso e il condensatore si scarica.

Per poterlo rendere retriggerabile aggiungiamo un PNP tra i morsetti del condensatore, attivato dal segnale di controllo.<br>
Se arriva un secondo impulso di trigger mentre Vout è ancora a 1 (prima che il condensatore raggiunga 2/3Vcc), il PNP fa scaricare il condensatore e fa ripartire il conteggio, mantenendo lo stato di uscita a 1; Vout passa da 1 a 0 solo quando il condensatore riesce a superare 2/3Vcc senza ulteriori impulsi di trigger. [[6-8]](#bibliografia)

<img width="50%" alt="timer" src="https://github.com/user-attachments/assets/aee6a9d5-578e-4949-a1fc-ebb28822a8c3" />

<img width="50%" alt="retrigger" src="https://github.com/user-attachments/assets/7536a10b-0fba-4e39-ae32-bd39f6bd7b60" />

---

### flip flop sr

Per la funzione di flip flop SR, a scopo didattico, utiliziamo il componente NE555 in configurazione bistabile.<br>
In questo caso non utilizzo condensatori o pin 7 (scarica) perchè posso sfruttare solamente il flip flop dell'integrato.<br>
Al pin trigger e al pin di soglia collego due pulsanti, in questo caso due n-mos.<br>
Essendo i pin 2 e 6 ingressi dei comparatori, quando il valore di soglia supera i 2/3Vcc, allora avviene un reset (uscita off), quando il valore al pin 2 è minore di Vcc/3, avviene un set del flipflop (uscita on). [[3]](#bibliografia)

<img width="50%" alt="flipflop" src="https://github.com/user-attachments/assets/30769f8d-cac1-478b-a5ca-09b0851fa612" />

Abbiamo quindi simulato il comportamento, basandoci sugli ingressi utilizzati negli esempi precedenti.

<img width="50%" alt="flipflopsim" src="https://github.com/user-attachments/assets/a8589933-f6d4-4a4f-862a-37de63938cc4" />

Come si vede dalla simulazione, il flipflop viene settato circa al secondo 17 (rosa), quando sono passati 10 secondi dall'ultimo impulso di errore (verde), quindi come da regolamento per 10 secondi siamo stati in stato di safe e il circuito può essere riattivato portando l'uscita ad un livello alto (blu)

# Relè

<img width="50%" alt="relec" src="https://github.com/user-attachments/assets/d7b3fa24-21f0-486f-8a50-c5f855c4f761" />

La parte finale del circuito serve a pilotare l'apertura e la chiusura del relè.<br>
Per l'attivazione utiliziamo un nmos collegato al circuito di pilotaggio.<br>
Per alimentare il circuito a bassa tensione dell'auto utiliziamo una batteria a 24V, per non dover utilizzare diversi step down e semplificare i ciruciti alimentiamo il relè a 24V.<br>
Il relè utilizzato è il kilovac ev200, normalemente aperto, che lavora da 9V a 36V.<br>
Quando in uscita del latch abbiamo livello logico basso, l'nmos è aperto e nel circuito sono presenti 24V, non circola corrente e il relè risulta non attivo (nel circuito è presente uno stato non sicuro)

<img width="50%" alt="rele0v" src="https://github.com/user-attachments/assets/ec3b31e5-77e2-4b7a-8b81-53be9fbb7cad" />

---

Quando in uscita del latch abbiamo un livello logico alto, l'nmos è in conduzione e viene attivato il relè (nel circuito tutti gli stati sono safe)

<img width="50%" alt="rele5v" src="https://github.com/user-attachments/assets/9380abbd-757b-45aa-8ea3-430b000af9ad" />

# Circuito completo

In questo capitolo ripotiamo il cirucito completo che andremo ad utilizzare per la creazione della pcb

<img width="50%" alt="circuito" src="https://github.com/user-attachments/assets/185b1898-3e72-4019-b2da-d098aaae085e" />

# PCB

Dopo aver simulato il circuito in LTSpice, procediamo a riportarlo in EAGLE.<br>
A differenza di LTSpice, abbiamo inserito i connettori coaxiali per gli input dei segnali utilizzati dai comparatori e il connettore per il segnale di uscita utile a pilotare il relè.<br>
Il relè non viene inserito sulla scheda ma verrà alimentato esternamente.

<img width="50%" alt="schemapcb1053265" src="https://github.com/user-attachments/assets/7e94b276-b74e-4765-96b5-10c3a83668ad" />

---

### Sbroglio

Dallo schema passiamo allo sbroglio, posizioniamo i componenti sulla scheda e successivamente tracciamo le piste

<img width="50%" alt="primoPCBlayout1053265" src="https://github.com/user-attachments/assets/1edfaaf6-2822-4c23-81ae-5bc6630f2ec0" />

### Piste

per prima cosa abbiamo tracciato le piste di larghezza 0.016 pollici

<img width="50%" alt="pisteSegnaliPCB" src="https://github.com/user-attachments/assets/52a3a8f6-811d-41e0-9233-c5c9a1c3e09c" />

### GND

aggiungiamo i collegamenti al GND utilizzando le vie e tramite la funzione "poligono" seguiamo il perimetro della scheda.<br>
Una volta fatto usiamo la funzione "ratsnest" per creare un piano di massa.

<img width="50%" alt="PCBconGND" src="https://github.com/user-attachments/assets/375be908-5531-438a-a605-904cba8b539b" />

### Alimentazione

dopo aver messo le piste per i segnali e per la massa, procediamo a mettere le piste per l'alimentazione

<img width="50%" alt="pcbFinita" src="https://github.com/user-attachments/assets/f794cca7-3683-4e9f-a4a4-534cfd04402a" />

# Bibliografia

2. playlist "Amplificatore operazionale" del canale youtube "Elisabetta Vannucchi" https://www.youtube.com/watch?v=0xLYyp-Exn8
3. https://www.electroyou.it/bagolaro/wiki/tutorial_timer_555
4. https://www.electronics-tutorials.ws/opamp/op-amp-comparator.html
5. https://www.ne555.it/comparatori-analogici/
6. https://electronics.stackexchange.com/questions/677350/how-re-trigger-ne555-timer-in-monostable-mode-while-it-is-already-triggered
7. "Designing retriggerable monostable timer" https://www.youtube.com/watch?v=XEQm0mt2qt0
8. https://electronics.stackexchange.com/questions/609060/how-to-retrigger-555-timer-when-already-triggered-high
