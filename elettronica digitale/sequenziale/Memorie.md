>[!note]
>Le memorie a semiconduttore si differenziano tra loro per una serie di parametri che le caratterizzano:
>- Volatilità dei dati
>- Riscrivibilità dei dati
>- Velocità di scrittura e di lettura
>- Capacità di memoria
>- Consumo di potenza
>- Costo per bit
>
>I principali tipi di memoria possono essere così elencati:
>
>![[Pasted image 20261221202031.png|center]]

### Memoria SRAM
>[!note]
>La memoria SRAM è realizzata da un latch SR, così alterato:
>![[Pasted image 20261222132140.png|center]]
>Che rappresenta un singolo bit della memoria SRAM.
>
>La $WL$ (Word Line) è la linea di selezione, che consente di indicare se si vuole operare su quel particolare bit o no, mentre la $BL$ (Bit Line) è la linea di lettura e scrittura dei bit.

Se $WL=0$ i MOSFET 1 e 2 rimangono spenti, e di conseguenza le due porte NOT restano isolate e mantengono il bit precedentemente memorizzato.

Se $WL=1$ e $BL=0$ allora il MOSFET 1 è acceso e il 2 è spento, quindi forniamo al latch $S=0$ e $R=0$. Tuttavia se $BL=1$ allora il MOSFET 1 è spento e il 2 è acceso, quindi forniamo al latch $S=1$ e $R=0$.

Se imponiamo allo stato alto la linea $WL$ e in stato di alta impedenza $BL$, allora $BL$ si porterà allo stesso potenziale del CMOS a cui è collegata, in modo da leggere il dato all'interno dell'elemento di memoria in analisi.

>[!tip] Matrice di memoria SRAM
>Se vogliamo connettere tra loro diversi elementi di memoria del tipo precedente, dobbiamo realizzare una matrice come realizzata in figura:
>![[Pasted image 20261222132800.png|center]]
>Con questa topologia, per $M$ righe e $N$ colonne possiamo indirizzare $2^{M}\times2^{N}$ celle di memoria indipendentemente, tuttavia ogni cella di memoria necessita di 6 MOSFET, limitando il numero di bit memorizzabili in un singolo chip

### Memoria DRAM
>[!note]
>Le memorie DRAM sfruttano il condensatore:
>![[Pasted image 20261222133004.png|center]]

In questo se poniamo $WL=0$ il MOSFET sarà spento e quindi la carica accumulata nel condensatore rimane invariata, mentre se $WL=1$ e $BL=1$ oppure $BL=0$ possiamo scrivere rispettivamente nel condensatore $0\text{ V}$ oppure $V_{DD}-V_{T}$.

La DRAM, a differenza della SRAM, non ha elementi attivi in grado di forzare il potenziale della bit-line durante la fase di lettura e di conseguenza la tensione dell $BL$ è modificata unicamente dalla carica precedentemente memorizzata nella capacità $C_{m}$. Viceversa $BL$ è costituita da un collegamento molto lungo a cui possono afferire migliaia di celle di memoria e di conseguenza ha un elevata capacità. Questa notevole differenza tra $C_{m}$ e $C_{BL}$ implica che la tensione della $BL$ è poco perturbata dalla carica immagazzinata nel condensatore $C_{m}$. Calcoliamo, partendo calla condizione iniziale: $$V_{BL}=0\text{ V}\qquad V_{M}=V_{DD}-V_{T}$$
Quanto si sposta la tensione di BL durante la fase di lettura di un bit alto. Segue che: $$Q_{\text{in}}=C_{m}(V_{DD}-V_{T})$$
Quando iniziamo la lettura, la linea $WL$ diventa alta, e di conseguenza la carica $Q_\text{in}$ si distribuisce tra $C_{m}$ e $C_{BL}$. Si ha che: $$\begin{cases}
Q_\text{in}=Q_\text{fin} \\
Q_\text{fin}=V_{BL}C_{m}+V_{BL}C_{BL}
\end{cases}\implies C_{m}(V_{DD}-V_{T})=V_{BL}C_{m}+V_{BL}C_{BL}$$
Da cui ricaviamo: $$V_{BL}= \frac{C_{m}}{C_{m}+C_{BL}}(V_{DD}-V_{T})<V_{DD}$$
Pertanto la lettura di queste celle richiede un particolare circuito in grado di distinguere due tensioni che differiscono di poche decine di millivolt. Questi sono i Sense Amplifier.

>[!tip] Matrice di memoria DRAM
>Anche con le DRAM si realizza di fatto una matrice di memoria, rappresentata in figura:
>![[Pasted image 20261222133216.png|center]]

### Memoria ROM
>[!note]
>La memoria ROM non è volatile e può essere scritta solo una volta. Una possibile implementazione è la seguente:
>![[Pasted image 20261222134032.png|center]]

### Memoria Flash
>[!note]
>La memoria flash è una memoria non volatile, dove l'informazione è immagazzinata modificando la tensione di soglia dei MOSFET. Per farlo è necessario usare dei MOSFET particolari che possiedono il floating gate, che è un elettrodo aggiuntivo che viene inserito nell'ossido del gate che non è accessibile esternamento.
>![[Pasted image 20261222134229.png|center]]
>
>La struttura della memoria flash è un semplice transistore con il floating gate:
>![[Pasted image 20261222134344.png|center]]

>[!tip] Funzionamento del floating gate
>Supponiamo che sul floating gate si accumuli una certa carica negativa. Per effetto di tale carica, la concentrazione di lacune tra il source e il drain sarà superiore quando il MOSFET è a riposo. Di conseguenza, per creare il canale di elettroni sarà necessaria una tensione superiore rispetto a quella che si aveva in precedenza.
>
>Si osserva che tale carica, una volta iniettata sul floating gate non potrà più uscirne, perché l'ossido svolge la sua funzione di isolante. Rimane perciò da chiarire come sia possibile fornire tale carica al floating gate. Osserviamo l'andamento dell'energia potenziale all'interno del MOSFET:
>
>![[Pasted image 20261222134625.png|center]]
>
>Perché un elettrone possa passare dal canale al floating gate è necessario fornirgli energia per fargli superare la barriera rappresentata nel grafico. A tale scopo, applichiamo una tensione tra il drain e source molto elevata, così che gli elettroni siano in grado di superare l'ossido e spostarsi nel floating gate, dove rimarranno permanentemente. Questa tecnica è detta Channel Hot Electron Injection (CHEI).
>
>In base alla meccanica quantistica, un elettrone ha una probabilità non nulla di attraversare una barriera di potenziale anche senza possedere l'energia sufficiente per superarle. Questa probabilità decresce esponenzialmente all'aumentare dello spessore della barriera.
>
>Per rimuovere gli elettroni dal floating gate si applica una tensione tra il control gate ed il source molto negativa, in modo da spingere gli elettroni verso il canale e ridurre lo spessore della barriera esponenziale.



