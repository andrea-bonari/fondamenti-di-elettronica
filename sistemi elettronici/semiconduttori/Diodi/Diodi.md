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

### Diodo zener
>[!note]
>I diodi zener sono dispositivi con con un funzionamento molto simile a quello di un normale diodo, ma realizzati con opportune tecnologie che consentono al diodo stesso di essere in grado di sopportare la tensione di breakdown senza danneggiarsi in alcun modo. Tali diodi possono entrare in conduzione anche in polarizzazione inversa. Il simbolo circuitale è:
>
>![[Pasted image 20261209194926.png|center]]

A differenza del diodo ha come modello linearizzato ideale:
$$I_{D=}\begin{cases}
f(V_{D})> 0\qquad& V_{D} = V_{\gamma} \\
0 & -V_\text{BD} < V_{D} < V_{\gamma} \\
f(V_{D})<0 & V_{D} = -V_{\text{BD}}
\end{cases}$$