>[!note]
>Il diodo è un componente costituito da una giunzione P-N. Si tratta perciò, di un bipolo non lineare, la cui relazione costitutiva è: $$I_{D}= I_{o}\left(e^{\frac{V_{D}}{V_{\text{TN}}}}-1\right)\qquad V_\text{TN}= \frac{kT}{q}$$
>![[Pasted image 20261209193841.png|center]]
>
>Il simbolo circuitale è:
>![[Pasted image 20261209193639.png|center]]
>
>Dove il terminale A è detto Anodo, e il terminale K è detto catodo.

Per l'analisi di un circuito ad uno o più diodi esistono diverse tecniche.

>[!tip] Metodo analitico
>Si risolve il circuito utilizzando la relazione costitutiva del diodo stesso, e quindi si risolve il circuito attraverso l'analisi nodale.
>
>Tuttavia, vista la trascedenza dell'equazione costitutiva anche risolvere circuiti semplici implicherà la risoluzione di sistemi di equazioni non banali.

>[!tip] Metodo della caratteristica
>Disegnando sullo stesso grafico la caratteristica del diodo e quella del bipolo complementare ad esso (retta di carico del circuito esterno) si può trovare il punto di intersezione, detto punto di lavoro, le cui coordinate rappresentano i valori corretti della corrente  che attraversa il diodo e la tensione ai suoi capi.

>[!tip] Metodo della modellizzazione del diodo
>Il diodo può essere modellizzato con un equazione lineare.
>
>Se la tensione ai capi del diodo è inferiore a $V_{\gamma}=0.7\text{ V}$, il diodo si dice spento e la corrente che lo attraversa è nulla. In caso contrario, il diodo si dice acceso e la tensione ai suoi capi è pari a $V_{\gamma}=0.7\text{ V}$. Quindi:
>$$I_{D}=\begin{cases}
>0\qquad&V_{D}\leq V_{\gamma} \\
>f(V_{D})>0& V_{D}> V_{\gamma}
>\end{cases}$$

Siccome il diodo è componente non lineare non è possibile usare il principio di sovrapposizione degli effetti (PSE).

>[!example] Esempio
>Si consideri il circuito rappresentato in figura, con $R=1\text{ k}\ohm$, e si voglia determinare la tensione ai capi del diodo $V_{D}$.
>![[Pasted image 20261210172630.png|center]]
>
>Possiamo avere due casi: diodo acceso oppure diodo spento. Proviamo ad ipotizzare che sia vera una delle due condizioni.
>
>**Ipotizziamo che il diodo sia spento**
>
>Se il diodo è spento, possiamo modificare il circuito come mostrato di seguito:
>![[Pasted image 20261210172745.png|center]]
>
>Osserviamo subito che, trattandosi di un circuito aperto, abbiamo:$$I_{D}=0$$
>Quindi per la legge di Ohm: $$V_{R}=R\cdot I_{D}=0\text{ V}$$
>E infine, per la KVL: $$V_{D}=5\text{ V}+V_{R}=5\text{ V}$$
>Ma, siccome abbiamo ottenuto $V_{D}>0.7\text{ V}$, l'ipotesi fatta non può essere verificata e di conseguenza possiamo affermare che il diodo è acceso.
>
>**Ipotizziamo che il diodo sia acceso**
>
>Supponiamo ora che il diodo sia acceso. In tal caso il nostro circuito diventa il seguente:
>
>![[Pasted image 20261210173034.png|center]]
>
>Per la KVL abbiamo che:
>$$V_{R}=5\text{ V}-0.7\text{ V}=4.3\text{ V}$$
>Quindi per la legge di Ohm: $$I_{D}= \frac{V_{R}}{R}= 4.3\text{ mA}$$
>Quindi la nostra ipotesi è verificata, perché la corrente che attraversa il diodo è positiva: il diodo è quindi acceso con: $$V_{D}=0.7\text{ V}$$

### Diodo zener
>[!note]
>I diodi zener sono dispositivi con con un funzionamento molto simile a quello di un normale diodo, ma realizzati con opportune tecnologie che consentono al diodo stesso di essere in grado di sopportare la tensione di breakdown senza danneggiarsi in alcun modo. Tali diodi possono entrare in conduzione anche in polarizzazione inversa. Il simbolo circuitale è:
>
>![[Pasted image 20261209194926.png|center]]
>
>A differenza del diodo ha come modello linearizzato ideale: $$I_{D=}\begin{cases}
>f(V_{D})> 0\qquad& V_{D} = V_{\gamma} \\
>0 & -V_\text{BD} < V_{D} < V_{\gamma} \\
>f(V_{D})<0 & V_{D} = -V_{\text{BD}}
>\end{cases}$$

