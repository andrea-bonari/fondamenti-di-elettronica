>[!note]
>I convertitori analogico digitali sono dei circuiti che ricevono in ingresso un segnale di tipo analogico $A_\text{in}\in[V_{SS},V_{DD}]$ e restituiscono in uscita un segnale di tipo digitale $D_\text{out}$, che rappresenta la conversione del segnale ricevuto in ingresso. 
>
>![[Pasted image 20261226144918.png|center]]
>
>Definiamo la risoluzione di un ADC come: $$LSB=\frac{\overbrace{V_{DD}-V_{SS}}^{FSR}}{2^{n}}$$
>Con $n$ numero di bit. La sua caratteristica è:
>![[Pasted image 20261225203809.png|center]]

>[!tip] Errore di quantizzazione
>Possiamo facilmente osservare che i convertitori ADC comportano una perdita inevitabile di informazione. Tale perdita di informazione è nota con il nome di errore di quantizzazione. L'errore di quantizzazione è definito come la differenza tra il livello di tensione che si otterrebbe riconvertendo in analogico il codice d'uscita dell'ADC e la tensione ricevuta in ingresso dall'ADC stesso.

>[!tip] Non idealità
>Le non idealità di un ADC sono:
>- Non linearità differenziale (DNL): $$\text{Larghezza gradino reale}-\text{Larghezza gradino ideale}$$
>- Non linearità integrale (INL): $$\text{Centro gradino reale}-\text{Centro gradino ideale}=\int\text{DNL}$$
>- Errore di guadagno: differenza di pendenza della caratteristica del ADC rispetto a quella ideale.
>- Errore di offset: differenza tra lo zero reale dell'ADC e lo zero ideale del convertitore stesso.

Un ADC ha dei segnali ausiliari:
- Start of Conversion (SoC): Segnale digitale per segnalare quando cominciare la conversione
- End of Conversion (EoC): Segnale digitale in uscita per segnalare quando la conversione è conclusa
- Busy: Segnale digitale in uscita per segnalare quando l'ADC è in uso
- Clock: Necessario per sincronizzare l'ADC

### Sample and hold
>[!note]
>Visto che il tempo di conversione di un segnale analogico non è istantaneo, è necessari mantenere la tensione costante durante il tempo di conversione, per questo si usa il circuito di sample and hold:
>
>![[Pasted image 20261226151339.png|center]]
>
>Questo funziona in fase di sample con interruttore chiuso, e in fase di hold con interruttore aperto.
>
>L'interruttore è realizzato attraverso un MOSFET:
>
>![[Pasted image 20261226151442.png|center]]
>
>Per la fase di sample è necessario avere $V_{GS}>V_{TN}$. Visto che $V_\text{in}$ è limitata, basta che: $$V_\text{G,S\&H}>V_\text{S,max}+V_{TN}$$
>
>Per la fase di hold è necessario che: $$V_\text{G,S\&H}<V_\text{S,min}+V_{TN}$$

>[!tip] Non idealità
>Durante la tensione di hold, realmente ci sono delle capacità parassite tra gate, source e drain di capacitanza $C_{p}$:
>![[Pasted image 20261226155952.png|center]]
>
>Allo spegnimento del MOS, si vanno a formare due circuiti equivalenti:
>![[Pasted image 20261226160143.png|center]]
>
>Facendo il partitore di tensione: $$\Delta V_{CH}= \Delta V_{G} \frac{C_{P}}{C_{P}+C_{H}}$$
>Questo fenomeno è detto charge injection.
>
>Inoltre, può esserci corrente di leakage mentre il transistore è spento. In questo caso: 
>![[Pasted image 20261226160627.png|center]]
>$$\Delta V_{CH}= \frac{I_\text{leak}}{C_{H}}I_\text{Hold}$$
>Per questo motivo può esserci una resistenza in ingresso all'ADC $R_\text{in,ADC}$, e quindi $V_{CH}(t)\to 0$, e pertanto: $$V_{CH}= |V_{CH,\text{iniziale}}|e^{- \frac{t}{\tau}}$$

### Sample and Hold avanzato
>[!note]
>Sia dato lo schema circuitale:
>![[Pasted image 20261226161450.png|center]]
>
>Questo circuito annulla il fenomeno di charge injection: $$\Delta V_\text{out}=0$$

### Convertitore di tipo flash
>[!note]
>Un convertitore di tipo flash è realizzato in questo modo:
>![[Pasted image 20261226162017.png|center]]
>Dove il numero di comparatori per l'implementazione è dato da: $$n_\text{comparatori}=2^{n}-1$$

Anche se estremamente veloce questo circuito richiede un numero molto elevato di comparatori.

### Convertitore a contatore-rampa
>[!note]
>Questo circuito utilizza un unico comparatore avente in uno dei suoi ingressi la tensione di ingresso e nell'altro una tensione di riferimento variabile. Il suo schema circuitale è:
>![[Pasted image 20261226162222.png|center]]

A differenza del convertitore flash, il convertitore a contatore-rampa ha un tempo di conversione maggiore, nello specifico: $$T_\text{conv,max}= 2^{n} T_\text{CK}$$

### Convertitore a inseguimento
>[!note]
>Come nel convertitore a contatore-rampa, il convertitore ad inseguimento utilizza un contatore. Però in questo la tensione non varia di molto da una conversione alla successiva, di fatti è sufficiente incrementare o decrementare di uno il precedente codice per ottenere quello nuovo. Il suo schema circuitale è:
>
>![[Pasted image 20261226162535.png|center]]

Inizialmente il convertitore si comporterà come quello di tipo contatore-rampa, tuttavia posi si aggancerà al segnale, e sarà in grado di riallinearsi molto velocemente alla tensione di ingresso. Tuttavia se il segnale di ingresso varia troppo velocemente il convertitore non è in grado di seguirlo e quindi si sgancerà. Se tale fenomeno non si verifica il suo tempo dopo la prima conversione sarà: $$T_\text{conv}=T_{CK}$$
Inoltre questo richiede frequenza in ingresso massima: $$f_\text{in}= \frac{1}{\pi\cdot2^{n}\cdot T_{CK}}$$
### Convertitore ad approssimazioni successive
>[!note]
>Questo è realizzato attraverso lo schema elettrico:
>![[Pasted image 20261226162830.png|center]]
>E si basa sulla ricerca dicotomica per fare delle approssimazioni.

Questo ha tempo di conversione: $$T_\text{conv}=(n+1)T_{CK}$$
E richiede come frequenza di ingresso massima: $$f_\text{in}= \frac{1}{2\pi\cdot2^{n}\cdot(n+1)\cdot T_{CK}}$$
### Convertitore a doppia rampa
>[!note]
>Questo è realizzato attraverso lo schema circuitale:
>![[Pasted image 20261226163025.png|center]]
>Questo tipo di convertitore funziona caricando un condensatore (integrando il segnale) e scaricandolo. Questo ha un alta resistenza al rumore  ed è indipendente dalla precisione dei componenti, ma dalla tensione di riferimento.
>
>

Questo ha tempo di conversione: $$T_\text{conv}=T_\text{carica}+T_\text{scarica}$$
Nello specifico: $$T_\text{carica}< T_\text{conv}< 2T_\text{carica}$$
Inoltre ha come frequenza di conversione: $$f_\text{conv}= \frac{f_{CK}}{2^{n+1}}$$
