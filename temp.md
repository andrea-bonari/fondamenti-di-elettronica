>[!note]
>Vedi [questo](https://andrea-bonari.github.io/elettrotecnica/Elettromagnetismo/Elettrostatica/Corrente-elettrica).

Definiamo $n$ come la concentrazione dei portatori, si ha che: $$\#\text{portatori}=n\cdot A\cdot L=Q$$
E di conseguenza: $$I=qnA v= qnA\mu \frac{V}{L}= \frac{V}{R}$$
Questo perché: $$v= \mu E= \mu \frac{V}{L}$$

---

I materiali si classificano in 3 categorie in base al numero di portatori di corrente:
- Pochi portatori: isolante
- Tanti portatori: conduttori
- Caratteristiche intermedie: semiconduttori


Il silicio è un elemento caratterizzato da 4 elettroni nell'orbitale esterno. L'atomo di silicio può fare un legame covalente con gli altri elettroni di silicio vicini, che è un legame "debole".

Quando un elettrone si allontana dal suo orbitale, un altro elettrone può occupare il suo posto, lasciando a sua volta un posto libero, permettendo uno spostamento. Questi "posti liberi" si chiamano lacune, e sono l'assenza di elettrone.

Le lacune saranno studiate come un elettrone di carica positiva.

L'effetto delle cariche positive è detto coefficiente di carica delle lacune.

È possibile rompere legami covalenti tramite calore.

Quindi, a bassa temperatura è un isolante, e ad alta temperatura è un conduttore.

Per commutare da isolante a conduttore, modifichiamo la struttura del silicio, inserendo degli atomi del quinto gruppo (come il fosforo, 5 elettroni orbitale esterno). Questo processo è detto drogaggio.

Quando droghiamo un materiale con $N_{D}$ atomi donori (del quinto gruppo), si creano $N_{D}$ elettroni liberi. Questo drogaggio è detto di tipo N.

Se droghiamo con atomi del terzo gruppo (tipo il boro, detti accettori), si creano lacune. Questo drogaggio è detto di tipo $P$.


Se droghiamo il materiale in maniera non uniforme, in base al coefficiente di diffusione (dipendente dalla posizione sul materiale in questo caso), si ha un flusso di: $$I_\text{diff}=q A D_{n}\frac{\text{d} n(x)}{\text{d}x}$$


Attaccando un pezzetto di materiale drogato p ad uno drogato n si crea una giunzione pn, e questo porta a uno spostamento di lacune dal lato p al lato n, e uno spostamento di elettroni dal lato n al lato p.

>[!todo] Vedere disegni da registrazione

Questo crea quindi un campo elettrico di built-in, e quindi una differenza di potenziale (tensione): $$V_{\gamma}\approx 0.7\text{ V}$$.

La zona centrale di una giunzione pn è detta zona svuotata (depleted region), cioè priva di portatori liberi. Questa zona ha spessore: $$x_{D}=\sqrt{\frac{2\varepsilon}{q}\left( \frac{1}{N_{A}}+ \frac{1}{N_{B}} \right)V_{\gamma}}$$
E quindi dipende dal drogaggio e dal materiale.

Collegando la giunzione ad un generatore di tensione $V_\text{rev}$, e quindi polarizzando il circuito, positiva a n e negativa a p, allarghiamo: $$x_{D}=\sqrt{\frac{2\varepsilon}{q}\left( \frac{1}{N_{A}}+ \frac{1}{N_{B}} \right)(V_{\gamma}+V_\text{rev})}$$
E quindi impediamo il passaggio di corrente. Analogamente, con polarizzazione diretta diminuiamo $x_{D}$ (per $|V_{D}|<V_{\gamma}$).

In questo modo creiamo un interruttore. La giunzione pn realizza quindi un diodo.

---

# Diodo

Il diodo è un componente con equazione costitutiva: $$I_{D}= I_{o}(e^{\frac{V_{D}}{V_{\text{TN}}}}-1)\qquad V_\text{TN}= \frac{kT}{q}$$

Questo usa convenzione degli utilizzatori e la corrente scorre da anodo a catodo (seguendo la direzione della freccia del diodo).

---

# Diodo zener

Il diodo zener è una variante che permette corrente negativa. In corrispondenza della corrente di breakdown $V_{BD}$ funziona esattamente come un diodo ma con $V_{D}$ negativa

---

# Light Emitting Diode (LED)

Il LED è un diodo che emette luce quando passa corrente.

---

# Sensori

I fotodiodi permettono il passaggio di corrente se la zona svuotata di un diodo è esposta alla luce, liberando due elettroni.

---

# Modello approssimativo del diodo
>[!note]
>Vista la complessità dell'equazione trascendente del diodo, si utilizza un modello linearizzato meno accurato ma più semplice: $$I_{D}=\begin{cases}
>0\qquad&V_{D}<V_{\gamma} \\
>\ >0& V_{D}> V_{\gamma}
>\end{cases}$$
>Quindi per $V_{D}<V_{\gamma}$ circuito aperto, per $V_{D}> V_{\gamma}$ generatore di tensione con corrente imposta sempre positiva.

>[!tip] Caratteristica statica
>Definiamo la caratteristica statica come la relazione di $V_\text{out}$ dato $V_\text{in}$.

>[!tip] Signori teste di cazzo, ecco la vostra sinusoide
>Data $V_\text{in}=A\sin(\omega t+ \varphi)$:
>$$V_\text{out}= \min(V_\text{in}, V_{\gamma})$$

$n$ diodi in serie si possono semplificare con un diodo con $V=nV_{\gamma}$.

---

# Circuito di protezione

Lo scopo di un circuito di protezione è di limitare la tensione in ingresso ad un circuito.

Per esempio, se un circuito integrato ha bisogno di segnali nell'intervallo $(V_{A},V_{B})$, e abbiamo un antenna che ha un segnale imprevedibile.

Per il limite superiore si inserisce un diodo in parallelo

![[Pasted image 20261026114857.png]]

Processo standard.

Talvolta si inserisce una resistenza aggiuntiva di protezione per limitare la corrente in ingresso, vista la caratteristica esponenziale del diodo

---

### Progetto di un trasformatore DC

Per proporzionare la tensione si usano degli induttori mutualmente accoppiati:
![[Pasted image 20261026120645.png]]
$$V_{S}= \frac{n_{2}}{n_{1}}V_{R}$$
![[Pasted image 20261026120735.png]]
Quando D off $V_{out}=0$, altrimenti quando D on $V_{out}=V_{s}-0.7 V$

Possiamo notare che $D_{on}$ per $V_{s}\geq 0.7 V$
Questo ci da una caratteristica di questa forma
![[Pasted image 20261026120908.png]]

Introducendo un condensatore
![[Pasted image 20261026120947.png]]

Quando D on $V_{out}=V_{s}-0.7 V$, quando D off $V_{out}=V_{c}=V_{R_{L}}$

Questo crea un raddrizzatore a singola semionda
![[Pasted image 20261026121121.png]]

Per avere questa forma è necessario che: $$V_{out}= 4.3e^{-{\frac{t}{\tau}}}$$
Con $\tau>> T= \frac{1}{f}$.to

La massima variazione che avremo in uscita è detta ripple: $$\text{ripple}= \frac{\Delta V_{\max}}{V_\text{picco}}$$
Con $\Delta V_{\max}\simeq V_\text{picco}-V_\text{picco}e^{- \frac{T}{\tau}}\simeq V_\text{picco} \frac{T}{\tau}$. Questo siccome per $\tau>> T$ si ha $\frac{T}{\tau}\to 0$.

Quindi nella fase iniziale ($0< t<t_{1}$):
$$V_{out}=\begin{cases}
OV\qquad&\text{ D off} \\
V_{s}-0.7V&\text{D on}
\end{cases}$$

POi, con D on, $V_{c}=V_{out}$ e quindi $i_{c}= C \frac{\text{d}V_{out}}{\text{d}t}$. Si ha che $i_{c,\max}\simeq C\cdot \text{Ampiezza}\cdot 2\pi f$


# Porte logiche a diodi
![[Pasted image 20261026134457.png]]

$A,B\in\set{0,V_{DD}}$

Questa è una porta and con
![[Pasted image 20261026135047.png]]

Il problema è che le tensioni di uscita sono diverse da quelle di ingresso.

# Transistore MOS (Metallo Ossido Semiconduttore) a canale n
ANche detto MOSFET

Partiamo da silicio drogato P, tranne due zone drogate n, quindi si hanno due giunzioni pn
![[Pasted image 20261026140922.png]]

È equivalente a due diodi back to back.

Si aggiunge uno strato di ossido e uno strato di metallo.

Dando tensione al metallo (detto gate) $V_{G}>0$ si crea una carica positiva, degli elettroni liberi nell'area P vengono attirati verso il gate, attirando dei portatori liberi verso l'ossido. In questo modo possiamo invertire il drogaggio e permettere il passaggio di corrente.

![[Pasted image 20261026141644.png]]

Si crea canale quando $V_{GS}>V_{TN}$ dove $V_{TN}$ è una tensione di soglia dell' nMOS.

![[Pasted image 20261026142655.png]]

In zona ohmica: $$I_{D}=k_{N}[2(V_{gs}-V_{TN})V_{DS}-V_{DS}^{2}]$$
Pinch off quando $V_{DS}=V_{GS}-V_{TN}$ oppure $V_{GD}=V_{TN}$

Poi in zona di saturazione: $$I_{D,SAT}=k_{N}(V_{GS}-V_{TN})^{2}$$I parametri dell'nMOS sono:
- $V_{TN}$ tensione di soglia
- $k_{N}$ conducibilita del'nMOS $\frac{A}{V^{2}}$: $$k_{N}= \frac{1}{2}\mu_{n}\cdot \text{C}_{ox}\cdot \frac{W}{L}$$
Con W larghezza del canale, L lunghezza, $\mu_{n}$.

Simbolo circuitale è
![[Pasted image 20261026143344.png]]

nMOS è on quando $V_{GS}>V_{TN}$

Quando pinch off c'è canale lato source e non lato drain
![[Pasted image 20261026143835.png]]


Si ha che: $$\frac{\partial I_{D}}{\partial V_{DS}}=k_{n}2(V_{GS} -V_{TN})-2k_{n}V_{DS}$$

$R_{DSON}= \frac{1}{\frac{\partial I_{D}}{\partial V_{DS}}}\bigg|_{V_{DS}=0}= \frac{1}{2k_{n}(V_{GS}-V_{TN})}$ 

È quindi possibile approssimare il mosfet con:
![[Pasted image 20261026150330.png]]

# Transistore pmos
![[Pasted image 20261026151911.png]]

Questo ha $V_{TP}<0$.
Con $k_{p}=- \frac{1}{2}\mu_{p}\cdot \text{C}_{ox}\cdot \frac{W}{L}$
pMOS è ON se $V_{GS}<V_{TP}$


zona saturazione: $V_{DS}<V_{GS}-V_{TP}$
zona ohmica: $V_{DS}>V_{GS}-V_{TP}$ oppure $V_{GD}<V_{TP}$

$I_{D,OHM}=k_{p}[2(V_{GS}-V_{TP})V_{DS}-V_{DS}^{2}]$
$I_{D,SAT}=k_{p}(V_{GS}-V_{TP})^{2}$

![[Pasted image 20261026152708.png]]

# Inverter CMOS
![[Pasted image 20261026152841.png]]

Questo ha caratteristica statica

![[Pasted image 20261026155749.png]]

Consideriamo $V_{in}=V_{TN}+\Delta X$ con $\Delta X\to 0$.

Si definisce l'overdrive come: $$\text{OVERDRIVE}\equiv (con triangolo sopra uguale)=V_{GS}-V_{T}$$
Quindi $I_{D,SAT,N}=k_{n} V_{ov}^{2}$.

Questo è l'extra che serve per far passare corrente. In questo caso gli stiamo dando come overdrive $\Delta X$.

Possiamo notare che $\exists \overline{V_{in}}$ tc nMOS e pMOS sono entrambi in saturazione. Questo è $\overline{V_{in}}= \frac{V_{DD}}{2}$. In questo caso:

![[Pasted image 20261028105228.png]]

Verificando le tensioni di saturazione del nMOS e del pMOS otteniamo
![[Pasted image 20261028105822.png]]

Tra $V_{TN}$ e $V_{DD}+V_{TR}$ pMOS e nMOS sono entrambi ON. Questo fenomeno è detto cross conduzione, passando quindi un percorso diretto tra alimentazione e massa.

Simbolo circuitale
![[Pasted image 20261028110104.png]]

#### Analisi dinamica

Generalmente si ha un carico capacitivo
![[Pasted image 20261028110052.png]]

![[Pasted image 20261028110148.png]]

Dal punto di vista del primo inverter, il secondo può essere modellizzato con una capacità.

Calcoliamo il tempo di commutazione.

Consideriamo all'istante $0$ la commutazione di $V_{in}$ da $0$ a $V_{DD}$. All'istante $t=0^{-}$ si ha $V_{out}(0^{-})=V_{DD}$. Quindi il codensatore di carico ha tensione $V_{DD}$.

All'istante $t=0^{+}$ si ha $V_{in}=V_{DD}$, quindi $V_{GS,n}=V_{in}=V_{DD}>V_{in}$. Il condensatore non può variare istantaneamente la tensione ai suoi capi. Per raggiungere pinch off e quindi la saturazione si ha la formula: $$t_{SAT}= \frac{C_{L}}{I_{D,SAT,N}} \Delta V_{out,SAT}$$
![[Pasted image 20261028111729.png]]

Per raggiungere dal pinch off a $V_{out}=0$. È possibile considerare una $R_{eq}$ nella zona ohmica. Questa è data da: $$R_{eq}= \frac{V_{GS}-V_{TN}}{I_{D,SAT}}= \frac{\text{OVERDRIVE}}{I_{D,SAT}}$$
![[Pasted image 20261028112215.png]]

Ripartendo da $V_{out}=V_{out,po}$

Si ha che $V_{out}=V_{out,PO}e^{- \frac{t}{\tau}}$ con $\tau=R_{eq}\cdot C_{L}$

---

Definiamo la soglia logica come quel valore di ingresso $V_{TH}$ tc $V_{out}=V_{in}$.

Per un inverter CMOS calcoliamo $V_{TH}$. Cioe per $I_{DN}=I_{P}$, e quindi per $V_{GD}=0,$ e quindi $V_{TH}= \frac{V_{DD}}{2}$

![[Pasted image 20261028114859.png]]

#### Potenza dissipata

Analizziamo:
- potenza statica
- potenza dinamica
- potenza di cross-conduzione

La potenza statica è $P_{statica}=0$

La potenza dinamica iniziale è $0$. SI ha che l'energia per fare una commutazione completa è $E=Q\cdot V_{DD}$ dove $Q$ è la carica spostata. $Q=C_{L}\cdot \Delta V_{C}$. E quindi: $$E=C_{L}\cdot \Delta V_{C}\cdot V_{DD}$$
Quindi $P_{dinamica}= \frac{E\cdot N_{CC}}{T_{out}}$ con $N_{CC}$ numero di commutazioni complete, e $T_{out}$ è il periodo. In logica CMOS possiamo scrivere: $$P_{din}= C_{L}\cdot V_{DD}^{2}\cdot \frac{N_{CC}}{T_{out}}$$Quando c'è Cross conduzione: $$P_{CC}= (I_{CC}\cdot t_{comm,0\%}\cdot V_{DD}\cdot 2)/T_{V_{IN},2}$$

![[Pasted image 20261028121518.png]]

---

![[Pasted image 20261028121619.png]]

---

Consideriamo una porta logica a più ingressi

![[Pasted image 20261208172807.png]]

Con $A,B\in\set{0, V_{DD}}$.

Nel caso $A=B=0$