>[!note]
>Il Mosfet (Metal Oxide Semiconductor Field Effect Transistor) è un quadripolo che assume un ruolo fondamentale in elettronica. Distinguiamo due categorie di Mosfet duali:
>- Il Mosfet a canale N (nMOS), che utilizza un canale conduttivo costituito da cariche negative.
>- Il Mosfet a canale P (pMOS), che utilizza un canale conduttivo costituito da cariche positive.

### nMOS
>[!note]
>Il mosfet a canale N è costituito da un semiconduttore drogato $P$, che costituisce il substrato (bulk), sul quale vengono inseriti due contatti di tipo $N$, detti source e drain. Tra il source ed il drain viene posto uno strato di materiale dielettrico isolante, ricoperto da un contatto metallico detto gate.
>
>![[Pasted image 20261218140149.png|center]]
>
>Il simbolo circuitale è: 
>
>![[Pasted image 20261218140237.png|center]]
>
>Questo, nonostante i 4 terminali dell'nMOS è rappresentato come tripolo, siccome è sottointeso che il bulk è sempre cortocircuitato con source.
>
>Possiamo dire che per: 
>- $V_{GS}<V_{T}$ il mosfet è spento, e si ha: $$I_{D}=0$$
>- $V_{GS}>V_{T}$ e $V_{GD}>V_{T}$ il mosfet è in zona ohmica e si ha: $$I_{D}=2k(V_{GS}-V_{T})V_{DS}-V_{DS}^{2}$$
>  $V_{GS}>V_{T}$ e $V_{GD}<V_{T}$ il mosfet è in zona di saturazione e si ha: $$I_{D}=k(V_{GS}-V_{T})^{2}$$
>
>Con: $$k= \frac{1}{2}\mu_{e}\cdot C_{\text{ox}}\cdot \frac{W}{L}$$
>![[Pasted image 20261218140858.png|center]]
>
>Il secondo di questo grafo è detto transcaratteristica, ed è rappresentata solo per $V_{DS}>0$. Questo perché se questa è negativa drain e source vengono scambiati.

>[!example] Analisi qualitativa
>Consideriamo i terminali bulk e source collegati a massa entrambi,e che nell'ossido non vi siano cariche elettriche.
>
>![[Pasted image 20261218142149.png|center]]
>
>Applichiamo i potenziali $V_{G}=0\text{ V}$ e $V_{D}=0\text{ V}$, la giunzione PN tra gate e drain è inversamente polarizzata, perciò la corrente $I_{D}$ è pari alla debolissima corrente di polarizzazione inversa, che è considerata nulla.
>
>Supponiamo ora di aumentare il potenziale dal gate. In questo modo creiamo un campo elettrico verticale tra gate e substrato. Tale campo elettrico fa in modo che le lacune si spostino verso il substrato, mentre gli elettroni minoritari andranno verso il gate.
>
>A seguito di tale spostamento di carica si creerà, appena al di sotto dell'ossido, una zona all'interno della quale diminuisce la concentrazione di lacune ed aumenta di quella degli elettroni: se il potenziale del gate è sufficientemente elevato, si creerà così un canale conduttivo costituito da elettroni e quindi il drain ed il source non sono più elettricamente isolati.
>
>A questo punto, se applichiamo un potenziale positivo $V_{D}$ al drain, otterremo una corrente $I_{D}$ non più nulla tra il drain ed il source.
>
>La stessa cosa accadrebbe applicando un potenziale positivo al source e collegando a massa il drain, osserviamo infatti che, dal punto di vista costruttivo, tali terminali sono indistinguibili, tuttavia si preferisce chiamare drain il terminale con potenziale più elevato.
>
>Affinché il canale conduttivo si formi effettivamente all'interno dell'nMOS è anche necessario che il valore di $V_{G}$ superi la tensione del source di un valore noto, che dipende anche dal singolo mosfet, indicato con $V_{T}$ (tensione di soglia). In termini più semplici: $$V_{G}-V_{S}=V_{GS}\geq V_{T}\iff \text{drain e source non elettricamente isolati}$$
>Nel caso semplificato che stiamo analizzando questo equivale a scrivere $V_{G}\geq V_{T}$.
>
>Si noti che tra il canale conduttivo di elettroni accumulati in superficie ed il substrato neutro si ha una zona svuotata. Quindi c'è completo isolamento elettrico tra i portatori mobili in superficie e quelli maggioritari del substrato.
>
>![[Pasted image 20261218143216.png|center]]
>
>Sappiamo che: $$I_{D}= \frac{V_{D}}{R_{\text{ch}}}= q\cdot \mu_{e}\cdot n\cdot \frac{\text{Area}}{L}\cdot V_{D}$$
>
>Osserviamo che, quando si crea il canale N, gli elettroni che si accumulano nel substrato creano, per effetto elettrostatico, un accumulo di cariche positive sul metallo sopra l'ossido. Possiamo modellizzare il funzionamento di questa parte di componente come un condensatore.
>
>![[Pasted image 20261218145100.png|center]]
>
>La capacità di questo condensatore è calcolabile utilizzando la formula che fa riferimento ai parametri del condensatore piano: $$C_\text{gate}= \varepsilon\cdot\frac{S_\text{armature}}{d_\text{armature}}= \varepsilon\frac{L\cdot W}{d_\text{ox}}$$
>![[Pasted image 20261218145439.png|center]]
>
>In genere $C_{ox}= \frac{\varepsilon}{d_{ox}}$, quindi: $$C_\text{gate}=C_{ox}\cdot L\cdot W$$
>Quindi, per l'equazione costitutiva del condensatore:
>$$Q_\text{ch}=C_\text{gate}\cdot (V_{G}-V_{T})$$
>Si ha quindi che: $$n= \frac{Q_\text{ch}}{q}\cdot \frac{1}{V_{\text{ch}}}$$
>Con $V_\text{ch}$ volume del canale: $$V_\text{ch}= t_\text{ch}\cdot L\cdot W$$
>Dove $t_\text{ch}$ è lo spessore del canale. Quindi: $$n= \frac{C_\text{gate}(V_{G}-V_{T})}{q\cdot t_\text{ch}\cdot L\cdot W}$$
>A questo punto, sostituendo i risultato nella formula per il calcolo della resistenza otteniamo: $$I_{D}=V_{D}\cdot \mu_{e}\cdot C_{ox}\cdot \frac{W}{L}(V_{G}-V_{T})$$
>Questa relazione è valida solamente se la tensione applicata al drain non è molto limitata. La zona all'interno della quale vale la relazione precedente è detta zona ohmica. Si osserva infatti che la concentrazione di portatori di carica è influenzata anche dalla tensione che applichiamo al drain: se $V_{D}$ aumenta, la concentrazione di elettroni nei pressi del drain diminuisce.
>
>![[Pasted image 20261218150101.png|center]]
>
>Quando la tensione $V_{D}$ sarà sufficientemente elevata si verrà a creare il punto di pinch-off, ciò accade se si ha: $$V_{D}=V_{G}-V_{T}$$
>Possiamo facilmente notare che, quando si raggiunge il punto di pinch-off, l'area del canale viene approssimativamente dimezzata, perciò: $$I_{D}= \frac{1}{2}\cdot\mu_{e}\cdot C_{ox}\cdot \frac{W}{L}\cdot(V_{G}-V_{T})^{2}$$

### pMOS
>[!note]
>In maniera del tutto analoga a quanto visto per gli nMOS, potremmo dimostrare che il pMOS ha il funzionamento di seguito descritto:
>![[Pasted image 20261218140237.png|center]]
>
>In questo per:
>- $V_{GS}>V_{T}$ il mosfet è spento e si ha: $$I_{D}=0$$
>- $V_{GS}<V_{T}$ e $V_{GD}< V_{T}$ il mosfet è in zona ohmica e si ha: $$I_{D}=2k(V_{GS}-V_{T})V_{DS}-V_{DS}^{2}$$
>- $V_{GS}<V_{T}$ e $V_{GD}>V_{T}$ il mosfet è in zona di saturazione e si ha: $$I_{D}=k(V_{GS}-V_{T})^{2}$$

### Equivalenze serie e parallelo di mosfet
>[!note]
>Due mosfet collegati in serie hanno:
>![[Pasted image 20261218155500.png|center]]
>
>$$k_\text{eq}= \frac{k_{1}k_{2}}{k_{1}+k_{2}}$$
>Due mosfet collegati in parallelo hanno:
>![[Pasted image 20261218155547.png|center]]
>
>$$k_\text{eq}= k_{1}+k_{2}$$

