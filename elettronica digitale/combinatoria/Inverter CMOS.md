>[!note]
>Un inverter viene in genere realizzato con il seguente circuito:
>![[Pasted image 20261218161945.png|center]]
>
>Si osserva che in tale circuito si hanno un pMOS e un nMOS. Questa tecnologia è detta CMOS proprio per questo motivo.
>
>Quest'ultimo ha caratteristica:
>![[Pasted image 20261218164703.png|center]]

>[!example] Analisi del circuito
>Consideriamo $V_\text{in}=0\text{ V}$, in questo caso l'nMOS è spento ($I_{D_{n}}=0\text{ A}$) mentre il pMOS è acceso. Osserviamo inoltre che: $$I_{D_{p}}=I_{D_{n}}=0\text{ A}$$
>Quindi il pMOS è necessariamente in zona ohmica, e che $V_{SD}=0\text{ V}$, e quindi per la KVL: $$V_{\text{out}}=V_{DD}$$
>
>Consideriamo $V_\text{in}=V_{DD}$, in questo caso l'pMOS è spento ($I_{D_{p}}=0\text{ A}$) mentre il pMOS è acceso. Osserviamo inoltre che: $$I_{D_{p}}=I_{D_{n}}=0\text{ A}$$
>Quindi il pMOS è necessariamente in zona ohmica, e che $V_{DS}=0\text{ V}$, e quindi per la KVL: $$V_{\text{out}}=0\text{ V}$$
>
>Nel caso $V_{\text{in}}<V_{T_{n}}$ continua a valere l'ipotesi fatta nel caso $V_{\text{in}}=0\text{ V}$, pertanto: $$V_\text{out}=V_{DD}\qquad I_{D}=0\text{ A}$$
>Nel caso $V_\text{in}>V_{DD}-\left| V_{T_{p}} \right|$ continua a valere l'ipotesi fatta nel caso $V_\text{in}=V_{DD}$, pertanto: $$V_\text{out}=0\text{ V}\qquad I_{D}=0\text{ A}$$
>
>Consideriamo $V_{T_{n}}<V_\text{in}<V_{DD}-\left| V_{T_{p}} \right|$. In questo caso entrambi i mosfet sono accesi. All'aumentare di $V_\text{in}$, la tensione $V_{GS_{p}}=V_\text{in}-V_{DD}$ si avvicina sempre di più allo zero. Tramite KVL otteniamo che: $$V_\text{out}=V_{DD}-V_{SD}$$
>
>![[Pasted image 20261218170911.png|center]]
>Per quanto riguarda l'nMOS la situazione sarà simmetrica. Siccome $I_{D}=I_{D_{p}}=I_{D_{n'}}$, otteniamo:
>
>![[Pasted image 20261218171023.png|center]]
>
>Si ha quindi che entrambi i mosfet sono in zona di saturazione quando sono verificate le tre equazioni: $$\begin{cases}
>I_{D_{p}}= I_{D_{n}} \\
>I_{D_{p}}= k_{p}(V_{GS_{p}}-V_{T_{p}})^{2} \\
>I_{D_{n}}= k_{n}(V_{GS_{n}}-V_{T_{n}})^{2}
>\end{cases}$$
>Per semplicità, ipotizziamo $k_{p}=k_{n}=k$ e $V_{T_{n}}=\left| V_{T_{p}}\right| =V_{T}$, da cui possiamo ricavare: $$V_{\text{in}}= \frac{V_{DD}}{2}$$
>
>Le soglie che determinano la zona di indeterminazione sono i valori in cui i mosfet sono in zona ohmica.
>
>L'nMOS entra in zona ohmica se $V_{GD_{n}}>V_{T_{n}}$, cioè se: $$V_\text{in}-V_\text{out}>V_{T}\implies V_\text{out}< \frac{V_{DD}}{2}-V_{T}$$
>Il pMOS entra in zona ohmica se $V_{GD_{n}}<V_{T_{p}'}$, cioè se: $$V_{\text{in}}-V_\text{out}<-V_{T}\implies V_\text{out}> \frac{V_{DD}}{2}+V_{T}$$
>Quindi la zona di indeterminazione è inclusa nell'intervallo: $$\left( \frac{V_{DD}}{2}-V_{T}, \frac{V_{DD}}{2}+V_{T} \right)$$

Osserviamo che la soglia di commutazione è: $$V_\text{TH}= \frac{V_{DD}}{2}$$
### Consumo di potenza
>[!note]
>Normalmente la corrente nella porta è sempre nulla, perciò: $$P_{s}=0\text{ W}$$
>Tuttavia per il consumo di potenza dinamico dobbiamo considerare la corrente media che determina lo spostamento di carica dall'alimentazione alla massa: $$\overline{I}= \frac{Q}{T}= \frac{C_{L}\cdot V_{DD}}{T}$$
>Pertanto: $$P_{d}= \overline{I}\cdot V_{DD}= C_{L} V_{DD}^{2}\cdot f$$
>Inoltre, in alcune condizioni la corrente $I_{D}$ non è sempre nulla, quando abbiamo entrambi i MOSFET in saturazione: $$I_{D_{\max}}=k\left( \frac{V_{DD}}{2}-V_{T}\right)^{2}$$
>Approssimando l'area sottesa del grafico come dei triangoli di altezza $I_{D_{\max}}$ e base $\Delta t$, possiamo dire che: $$Q= \frac{1}{2}I_{D_{\max}}\cdot \Delta t$$
>Siccome in un periodo si hanno due picchi di corrente, la corrente media di cross conduzione di un periodo è: $$\overline{I}_{CC}= \frac{2Q}{T}= \frac{I_{D_{\max}}\cdot\Delta t}{T}$$
>E pertanto: $$P_{CC}= V_{DD}\cdot \overline{I}_{CC}= \frac{\Delta t}{T}\cdot I_{D_{\max}}\cdot V_{DD}$$

### Tempi di propagazione
>[!note]
>Il passaggio da uno stato logico ad un altro ha un tempo di propagazione. Questa può essere per difetto: $$t_{comm}= \frac{V_{DD}\cdot C_{L}}{2k(V_{DD}-V_{T})^{2}}$$
>Oppure per eccesso: $$t_{comm}= \frac{V_{DD}\cdot C_{L}}{k(V_{DD}-V_{T})^{2}}\cdot \ln(2)$$

La frequenza massima di funzionamento è: $$f_{\max}= \frac{1}{8\cdot t_{p}}$$
