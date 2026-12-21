### Circuito di clipping
>[!note]
>I circuiti di clipping, detti anche circuiti di taglio, sono dei circuiti che, dato un segnale in ingresso, forniscono in uscita un nuovo segnale che rappresenta la limitazione dell'ingresso all'interno di una particolare fascia di valori.
>
>![[Pasted image 20261210172020.png|center]]
>
>Questi ultimi vengono utilizzati principalmente per proteggere altri circuiti che ricevendo in ingresso delle tensioni con valore assoluto troppo elevato potrebbero danneggiarsi.
>
>
>Lo schema elettrico del circuito di clipping è il seguente:
>
>![[Pasted image 20261210172210.png|center]]
>
>Considerata le tensioni ai capi dei diodi di valore $V_{A}$ e $V_{B}$, avremo che il circuito darà in uscita tensioni nell'intervallo $(V_{A}+0.7\text{ V}, V_{B}-0.7\text{ V})$.
>

>[!example] Analisi del circuito
>Consideriamo di avere il circuito precedente con generatore di tensione: $$V_{S}(t)=10\sin(t)$$
>Durante il semiperiodo in cui il segnale di ingresso è positivo il diodo $D_{1}$ avrà sul proprio catodo una tensione positiva e sull'anodo una tensione nulla. Di conseguenza il diodo è necessariamente spento, e quindi possiamo sostituirlo con un circuito aperto, ottenendo quindi:
>![[Pasted image 20261210173608.png|center]]
>Per la KVL abbiamo: $$I_{R}=I_{D_{2}}$$
>Il diodo $D_{2}$ invece non condurrà finche la tensione ai suoi capi è inferiore a $0.7\text{ V}$. La tensione ai suoi capi è quindi: $$V_{D_{2}}=V_\text{out}-5\text{ V}$$
>Quindi, finché $V_\text{out}-5\text{ V}<0.7\text{ V}$, il diodo $D_{2}$ non conduce e abbiamo: $$I_{R}=I_{D_{2}}=0\text{ A}$$
>Per la KVL: $$V_\text{out}=V_{S}-I_{R}\cdot R=V_{S}-0\text{ V}=V_{S}$$
>Quindi possiamo ricavare che il diodo non conduce fino a quando non abbiamo: $$V_{S}-5\text{ V}<0.7\text{ V}\implies V_{S}<5.7\text{ V}$$
>E di conseguenza il diodo sarà acceso solamente quando $V_{S}\geq 5.7\text{ V}$. In tale condizione abbiamo: $$V_{S}\geq 5.7\text{ V}\iff V_{D_{2}}=0.7\text{ V}$$
>In questo caso otteniamo facilmente che vale la relazione: $$V_\text{out}=V_{D_{2}}+5\text{ V}= 5.7\text{ V}$$
>
>Durante il semiperiodo in cui il segnale di ingresso è negativo, il diodo $D_{2}$ avrà sul proprio catodo una tensione di $5\text{ V}$ e sull'anodo una tensione negativa. Di conseguenza il diodo $D_{2}$ è necessariamente spento, e possiamo quindi sostituirlo con un circuito aperto, ottenendo lo schema:
>
>![[Pasted image 20261210174335.png|center]]
>
>$D_{1}$ invece condurrà solo se la tensione $V_{D_{1}}$ è superiore a $0.7\text{ V}$, cioè: $$V_{D_{1}}=-V_\text{out}>0.7\text{ V}\implies V_\text{out}<0.7\text{ V}$$
>Quando il diodo è spento possiamo sostituirlo con circuito aperto e avremo: $$I_{R}=I_{D_{1}}=0\text{ A}$$
>E per la KVL: $$V_\text{out}=V_{S}+R\cdot I_{D_{1}}=V_{S}+0\text{ V}=V_{S}$$
>Di conseguenza quando $V_{S}>-0.7\text{ V}$ il diodo $D_{1}$ è spento, mentre quando $V_{S}\leq 0.7\text{ V}$ il diodo $D_{1}$ è acceso, e in quest'ultima condizione abbiamo: $$V_\text{out}=-V_{D_1}=-0.7\text{ V}$$
>
>![[Pasted image 20261210174904.png|center]]

### Circuito di raddrizzamento
>[!note]
>I circuiti di raddrizzamento (o di rettificazione) sono circuiti che lasciano passare solamente segnali positivi oppure negativi.
>
>![[Pasted image 20261210180254.png|center]]
>
>Il risultato di questo circuito è produrre: $$V_{A}=\min\set{0\text{ V},V_{S}-0.7\text{ V}}$$
>![[Pasted image 20261210180946.png|center]]

### Circuito di raddrizzamento e livellamento
>[!note]
>Il circuito di raddrizzamento e livellamento rende costate la tensione in uscita, utilizzando un condensatore. Questo ha schema elettrico:
>
>![[Pasted image 20261218133321.png|center]]
>
>È possibile rappresentare l'andamento dei suoi segnali di ingresso e di uscita in questo modo:
>![[Pasted image 20261218133431.png|center]]

>[!example] Analisi del circuito
>Assumiamo che il condensatore sia inizialmente scarico e supponiamo di applicare in ingresso una tensione sinusoidale del tipo: $$v_{s}=V_{SP}\sin(\omega t)$$
>La tensione ai capi del diodo è quindi: $$v_{D}=v_{s}-v_{A}$$
>Dove $v_{A}$ è la tensione ai capi del condensatore. Perciò inizialmente avremo: $$v_{D}=v_{s}$$
>Di conseguenza, fino a quando $v_{s}$ rimane al di sotto della soglia di $0.7\text{ V}$, il diodo è spento. Quando invece il diodo arriva per la prima volta a $0.7\text{ V}$, il diodo si accende e il condensatore inizia a caricarsi.
>
>In questa condizione il diodo si comporta come un generatore indipendente di tensione, perciò, trascurando le resistenze interne, possiamo facilmente verificare che la resistenza equivalente del bipolo complementare al condensatore è nulla: il tempo di carica di $C$ è perciò idealmente nullo. Abbiamo: $$v_{A}=v_{s}-v_{D}=v_{s}-0.7\text{ V}$$
>Nell'istante in cui la tensione in ingresso supera il suo valore di picco ed inizia a scendere, la tensione ai capi del diodo sarà: $$v_{D}=v_{s}-v_{A}=v_{s}-(v_{sp}-0.7\text{ V})$$
>
>Siccome abbiamo $v_{s}<v_{sp}$ è facile verificare che la tensione ai capi del diodo è inferiore a $0.7\text{ V}$, perciò il diodo si spegne. A questo punto, il condensatore vede una resistenza infinita e dunque dovrebbe scaricarsi in un tempo infinito. Di conseguenza, la tensione ai capi del condensatore, ovvero $v_{A}$, da questo momento in poi rimarrà costante al valore: $$v_{ap}=v_{sp}-0.7\text{ V}$$

>[!tip] Da tensione alternata a tensione continua
>Per trasformare della tensione alternata in tensione continua si usano circuiti di raddrizzamento assieme ai circuiti di livellamento.
>
>![[Pasted image 20261210175919.png|center]]
>
>Il blocco di riduzione della tensione può semplicemente essere implementato attraverso un trasformatore (utilizzando degli induttori mutualmente accoppiati) oppure con un partitore di tensione.

In un circuito ideale avremo sempre una resistenza a carico, che dobbiamo aggiungere allo schema:
![[Pasted image 20261218134809.png|center|573]]

Avremo quindi come andamento dei segnali:
![[Pasted image 20261218134857.png]]

Questo è detto raddrizzatore a singola semionda, e si ha che: $$V_{out}= 4.3e^{-{\frac{t}{\tau}}}\qquad \tau>> T= \frac{1}{2\omega\pi}$$
La massima variazione in uscita è detta ripple: $$\text{ripple}= \frac{\Delta V_\text{max}}{V_\text{picco}}$$
Con: $$\Delta V_\text{max}\simeq V_\text{picco}-V_\text{picco}\cdot e^{- \frac{T}{\tau}}\simeq \frac{T}{\tau} V_\text{picco}$$
Questo perché per $\tau>> T$ si ha $\frac{T}{\tau}\to 0$. Si avrà quindi che: $$i_{c,\text{max}}\simeq C\cdot 2V_{sp}\cdot 2\pi  f$$
