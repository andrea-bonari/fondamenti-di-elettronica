>[!note]
>I semiconduttori sono dei materiali che hanno proprietà intermedie tra i conduttori e gli isolanti.

Consideriamo il silicio (Si), questo appartiene al quarto gruppo della tavola periodica e quindi ha $4$ elettroni di valenza, e ha numero atomico $Z=14$ e quindi ha $14$ elettroni e $14$ protoni.

Gli atomi di silicio possono formare dei legami covalenti, siccome atomi diversi condividono tra loro gli elettroni di valenza che possiedono.

![[Pasted image 20261209173754.png|center|248]]

Tuttavia questo legame va a rompersi in temperature superiori a $20\text{ K}$, lasciando delle coppie di elettroni liberi, dette lacune. Quest'ultime possono essere viste come cariche positive, mentre gli elettroni come cariche negative.

### Drogaggio
>[!note]
>Il drogaggio di un semiconduttore è un operazione che permette di aggiungere un certo numero di cariche positive oppure negative al silicio puro. In questo modo viene modificata la concentrazione di carica in alcune zone del materiale e vengono cosi alterate le proprietà del silicio stesso.
>
>Esistono due tipi di drograggio, di tipo N e di tipo P.

>[!tip] Drogaggio di tipo N
>Il drogaggio di tipo N consente di produrre un eccesso di elettroni mediante l'aggiunta di donori all'interno del silicio. Questi sono elementi del quinto gruppo della tavola periodica, tipicamente si usa il fosforo (P).
>
>Dei 5 elettroni dell'atomo di fosforo, 4 instaureranno un legame covalente con altrettanti atomi di silicio. Il restante atomo però non potrà legarsi con nessun altro atomo, e perciò, se possiede l'energia termica necessaria, tale elettrone può allontanarsi dall'atomo al quale appartiene.
>
>Se abbiamo $N_{D}$ atomi donori e $n$ elettroni liberi, possiamo quindi affermare che: $$n\simeq N_{D}$$
>![[Pasted image 20261209182123.png|center]]
>
>Applicando una certa tensione $V$ su una certa lunghezza di silicio drogato $L$ si creerà un campo elettrico uniforme all'interno all'interno del silicio drogato tale che:
>$$V=E\cdot L$$
>Quest'ultimo eserciterà una forza sugli elettroni liberi data dalla relazione: $$\vec{F}=q\cdot \vec{E}$$
>Vista la natura del reticolo però gli elettroni non si muoveranno con un moto rettilineo uniformemente accelerato, tuttavia possiamo affermare che mediamente: $$\vec{v_{e}}=\mu_{e}\cdot \vec{E}$$
>Dove $\mu_{e}$ è detto coefficiente di mobilità, che nel caso del drogaggio di tipo N è: $$\mu_{N}\simeq 1300\space\frac{\text{cm}^{2}}{\text{V}\cdot \text{s}}$$
>Se teniamo conto del fatto che in un intervallo di tempo $\text{dt}$ potranno attraversare la sezione $S$ di silicio tutti e soli gli elettroni che si trovano ad una distanza da $S$ non superiore a $v_{e}\cdot \text{dt}$, e per $n\simeq N_{d}$, possiamo affermare: $$\text{d}Q=v_{e}\cdot\text{d}t\cdot S\cdot N_{D}\cdot q$$
>E quindi:
>$$\begin{align*}
>I= \frac{\text{d}Q}{\text{d}t}&=v_{e}\cdot S\cdot N_{D}\cdot q\\
>&= \mu_{e}\cdot S\cdot E\cdot N_{D}\cdot q\\
>&= \mu_{e}\cdot S\cdot \frac{V}{L}\cdot N_{D}\cdot q\\
>&= \left(\mu_{e}\cdot N_{D}\cdot q\cdot \frac{S}{L} \right)\cdot V
>\end{align*}$$
>Di conseguenza, il silicio drogato N si comporta con un semplice resistore con resistenza: $$R=\frac{1}
>{\mu_{e}\cdot N_{D}\cdot q\cdot \frac{S}{L}}$$

>[!tip] Drogaggio di tipo P
>Il drogaggio di tipo P consente di produrre un eccesso di elettroni mediante l'aggiunta di accettori all'interno del silicio. Questi sono elementi del terzo gruppo della tavola periodica, tipicamente si usa il boro (B).
>
>Dei 3 elettroni dell'atomo di boro, altrettanti instaureranno un legame covalente con altrettanti atomi di silicio. Il restante atomo dell'atomo di silicio però non potrà legarsi con nessun altro atomo, e perciò, se possiede l'energia termica necessaria, tale elettrone può allontanarsi dall'atomo al quale appartiene, lasciando quindi una lacuna.
>
>Quando l'atomo in movimento urta un altro atomo in un legame si crea un ulteriore lacuna, mentre quanto questo viene sostituito la lacuna torna neutra, pertanto le lacune sono continuamente mobili
>
>Se abbiamo $N_{A}$ atomi accettori e $p$ lacune, possiamo quindi affermare che: $$p\simeq N_{A}$$
>Utilizzando la stessa analisi del silicio drogato di tipo N, ma usando il coefficiente di mobilità delle lacune: $$\mu_{p}\simeq 400\space\frac{\text{cm}^{2}}{\text{V}\cdot\text{s}}$$
>Otteniamo: $$I=\left(\mu_{p}\cdot N_{A}\cdot q\cdot \frac{S}{L}\right)\cdot V$$
>Di conseguenza, il silicio drogato N si comporta con un semplice resistore con resistenza: $$R=\frac{1}
>{\mu_{p}\cdot N_{A}\cdot q\cdot \frac{S}{L}}$$

Si osserva che anche nel drogaggio di silicio $P$ esistono elettroni liberi, per essendo in quantità molto inferiore alle lacune e, viceversa, nel silicio drogato N si ha una certa concentrazione di lacune. In particolare, la relazione matematica tra la concentrazione di lacune e quella di elettroni liberi è: $$n\cdot p= 10^{20}\space\text{cm}^{-6}$$
### Giunzione P-N
>[!note]
>Chiamiamo la giunzione P-N il materiale che otteniamo unendo tra loro uno strato di silicio drogato di tipo P ed uno strato di silicio drogato di tipo N.
>![[Pasted image 20261209184533.png|center]]
>
>In questa situazione, gli elettroni in eccesso nella zona N tenderanno a spostarsi nella zona P, e viceversa le lacune in eccesso della zona P entreranno nella zona N. Tale fenomeno da origine ad una corrente che prende il nome di corrente di diffusione, con valore: $$I_\text{diff}=q\cdot A\cdot D_{n} \frac{\text{d}n(x)}{\text{d}x}$$
>Quest'ultima porta alla creazione di un campo elettrico interno detto di built-in: $$\vec{E_{BI}}=V_{\gamma}=0.7\text{ V}$$
>![[Pasted image 20261209192201.png|center]]
>
>La zona della giunzione nei pressi della quale avviene il contatto tra la zona P e la zona N prende il nome di zona svuotata (depleted zone), dove non può passare corrente. La dimensione di questa è data da:
>$$x_{D}=\sqrt{\frac{2\varepsilon}{q}\left( \frac{1}{N_{A}}+ \frac{1}{N_{D}} \right)V_{\gamma}}$$
>

![[Pasted image 20261209192859.png|center]]

Applicando una tensione inversa $V_\text{ext}$ rispetto alla giunzione P-N, la dimensione dell'area svuotata diventa: $$x_{D}=\sqrt{\frac{2\varepsilon}{q}\left( \frac{1}{N_{A}}+ \frac{1}{N_{D}} \right)(V_{\gamma}+V_\text{ext})}$$
![[Pasted image 20261209193124.png|center]]

Al contrario, applicando una tensione diretta $V_\text{ext}$ rispetto alla giunzione P-N, la dimensione dell'area svuotata diventa: $$x_{D}=\sqrt{\frac{2\varepsilon}{q}\left( \frac{1}{N_{A}}+ \frac{1}{N_{D}} \right)(V_{\gamma}-V_\text{ext})}\qquad V_{\text{ext}}\leq V_\gamma$$
Si ha quindi che per $V_{\text{ext}}=V_{\gamma}$ allora $x_{D}=0$.