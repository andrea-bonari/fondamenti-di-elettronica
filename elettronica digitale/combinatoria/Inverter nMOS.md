>[!note]
>È possibile realizzare un inverter nMOS con il seguente circuito:
>![[Pasted image 20261218160205.png|center]]
>
>Questo ha caratteristica:
>
>![[Pasted image 20261218161657.png|center]]

>[!example] Analisi del circuito
>Consideriamo che nel circuito precedente i componenti abbiano i seguenti parametri: $$R=500\space\ohm\qquad k= 10\space\frac{\text{mA}}{\text{V}^{2}}\qquad V_{T}= 1\text{ V}$$
>Per $V_\text{in}<V_{T}$ l'nMOS è spento e si ha $I_{D}=0\text{ A}$, di conseguenza si ha $V_{R}=0\space\ohm$, e di conseguenza per la KVL: $$V_\text{out}=5\text{ V}$$
>Se $V_\text{in}> V_{t}$, dovremo analizzare due sottocasi, in base al valore della tensione tra gate e drain, che si calcolerà come: $$V_\text{in}-V_{R}$$
>Dunque affinché la tensione tra gate e drain superi la tensione di soglia $V_{T}$ è necessario che la tensione in ingresso sia significativamente superiore a $V_{T}$. In altri termini, ci troveremo inizialmente in zona di saturazione e quindi dovremo utilizzare la relazione: $$I_{D}=k(V_\text{in}-V_{T})^{2}$$
>La tensione di uscita perciò sarà: $$V_\text{out}=5\text{ V}-k(V_\text{in}-V_{T})^{2}\cdot 500\space \ohm$$
>Quando poi la tensione tra gate e drain supera la soglia, si passa in zona ohmica. Ciò accade se: $$V_\text{in}-k(V_\text{in}-V_{T})^{2}\cdot 500\space\ohm=V_\text{in}-V_{R}>V_{T}$$
>Risolvendo questa equazione si ottiene: $$V_\text{in}>1.9\text{ V}$$
>Avremo quindi: $$I_{D}=2k\cdot(V_\text{in}-V_{T})(V_\text{in}-500\space\ohm\cdot I_{D})$$
>
>Considerando ad esempio $V_\text{in}=5\text{ V}$ e risolviamo tale questa equazione otteniamo: $$I_{D,m}=9.76\text{ mA}$$
>Quindi: $$V_\text{out}=5\text{ V}- I_{D,m}\cdot 500\space\ohm\simeq 0\text{ V}$$

Trattandosi di un inverter, il circuito che stiamo analizzando esegue la funzione logica di una porta NOT, quindi si riassume il comportamento in:

| In  | Out |
| --- | --- |
| 0   | 1   |
| 1   | 0   |
