>[!note]
>Gli amplificatori operazionali (OPAMP) sono circuiti integrati in gradi di realizzare un guadagno di tensione molto elevato, dell'ordine del centinaio di decibel.
>
>![[Pasted image 20261222164522.png|center]]
>
>L'equazione caratteristica è: $$V_\text{out}= A_{d}\underbrace{(V^{+}_\text{in}-V^{-}_\text{in})}_{\text{Modo comune}}$$

>[!tip] OPAMP Ideale
>L'OPAMP ideale ha come caratteristiche:
>- $A_{d}$ infinito
>- Corrente di ingresso ai morsetti entranti $i_\text{in}$ nulla
>- Corrente di uscita $i_\text{out}$ qualsiasi
>- $V_\text{out}$ qualsiasi
>- Resistenza di ingresso $R_\text{in}$ infinita
>- Resistenza di uscita $R_\text{out}$ nulla

Idealmente, per $V_\text{in}^{+}=V_\text{in}^{-}$ allora $V_\text{out}=0$. Tuttavia un OPAMP non ideale ha $A_{cm}\neq0$.

### Sistema retroazionato
>[!note]
>Generalmente il sistema è retroazionato, vedendolo come diagramma a blocchi:
>![[Pasted image 20261222165755.png|center|532]]
>
>Da questi definiamo il guadagno ideale (guadagno del circuito calcolato per $A\cdot H\to\infty$): $$G_\text{id}= -\frac{1}{H}$$
>Il guadagno d'anello: $$G_\text{loop}=A\cdot H$$
>E il guadagno reale: $$G_\text{reale}= \frac{A}{1-G_\text{loop}}= \frac{A}{1-A\cdot H}$$
>Nel dominio delle frequenze: $$G_\text{reale}(s)= \frac{G_\text{id}(s)}{1- \frac{1}{G_\text{loop}(s)}}$$

Consideriamo in ingresso al blocco $A$ il segnale $\varepsilon$.

Se $\varepsilon\to 0$ si parla di retroazione negativa, mentre se $\varepsilon\to \infty$ si parla di retroazione positiva. In condizioni di idealità $\varepsilon=0$.

>[!tip] Collegamento in cascata
>Per il collegamento in cascata il guadagno diventa il prodotto dei guadagni delle singole configurazioni: $$G_\text{id}=G_{\text{id,1}}\times\cdots\times C_{\text{id},n}$$

>[!tip] Proprietà del diagramma di Bode del modulo
>Siano due punti $f_{1},|G_{1}|$ e $f_{2},|G_{2}|$ in un tratto qualsiasi del diagramma di Bode del modulo.
>
>In un tratto a pendenza $-20\space\frac{\text{dB}}{\text{dec}}$ si ha: $$|G_{1}|f_{1}=|G_{2}|f_{2}$$
>In un tratto a pendenza $20\space\frac{\text{dB}}{\text{dec}}$ si ha: $$\frac{|G_{1}|}{f_{1}}= \frac{|G_{2}|}{f_{2}}$$
>In un tratto a pendenza $-40\space\frac{\text{dB}}{\text{dec}}$ si ha: $$|G_{1}|f_{1}^{2}=|G_{2}|f_{2}^{2}$$
>In un tratto a pendenza $20\space\frac{\text{dB}}{\text{dec}}$ si ha: $$\frac{|G_{1}|}{f_{1}^{2}}= \frac{|G_{2}|}{f_{2}^{2}}$$

Si ha che per $|G_\text{loop}|>>1$: $$G_\text{reale}(s)\simeq G_\text{id}$$
Mentre, per $|G_\text{loop}|<<1$: $$G_\text{reale}(s)\simeq \underbrace{-G_\text{id}(s)G_\text{loop}(s)}_{G_\text{open}(s)}$$
>[!tip] Diagramma di Bode del modulo di $G_\text{reale}$
>È possibile trovare il diagramma di Bode del modulo di $G_\text{reale}$ tracciando quello di $G_\text{id}$ e $G_\text{open}$, tenere valido il grafico di $G_\text{id}$ e quando questo interseca $G_\text{open}$ (Quindi $G_\text{loop}=1$) allora seguiamo $G_\text{open}$.

### Calcolo del guadagno d'anello
>[!note]
>Per calcolare il guadagno d'anello ci basta seguire il seguente algoritmo:
>1. Si spengono tutti generatori indipendenti di tensione e di corrente
>2. Si taglia l'anello dopo l'uscita dell'OPAMP
>3. Si applica un un generatore di tensione $V_{T}$ (oppure $I_{T}$) al lato dell'anello tagliato non in uscita all'OPAMP
>4. Misuriamo $V_{T}'$ (oppure $I_{T}'$) all'uscita dell'OPAMP
>
>Dopo questo algoritmo si avrà che: $$G_\text{loop}= \frac{V_{T}'}{V_{T}}\qquad\text{oppure}\qquad G_\text{loop}= \frac{I_{T}'}{I_{T}}$$

Il segno di $G_\text{loop}$ ci permette di capire se la retroazione è negati va o positiva.

### Configurazione non invertente
>[!note]
>Consideriamo il seguente schema circuitale:
>![[Pasted image 20261222172131.png|center]]
>
>Questo ha guadagno ideale: $$G_\text{id}=1+ \frac{R_{1}}{R_{2}}$$

>[!example] Calcolo del guadagno reale
>Calcoliamo il guadagno reale $G_\text{reale}(s)$ dato $A_{d}(s)$.
>
>Il suo $G_{\text{id}}(s)$ è invariato: $$G_\text{id}(s)=1+ \frac{R_{2}}{R_{1}}$$
>Calcolando $G_\text{loop}$:
>![[Pasted image 20261223181650.png|center]]
>Abbiamo che: $$V^{+}-V^{-}=-V^{-}= - \frac{R_{1}}{R_{1}+R_{2}}V_{i,\text{test}}$$
>E quindi: $$G_\text{loop}'=- \frac{R_{1}}{R_{1}+R_{2}}\implies G_\text{loop}(s)= - \frac{R_{1}}{R_{1}+R_{2}}A_{d}(s)$$
>Di conseguenza: $$\begin{align*}
>G_\text{open}&= - \left(1+ \frac{R_{1}}{R_{2}}\right) \left(- \frac{R_{1}}{R_{1}+R_{2}}A_{d}(s)\right)\\
>&= A_{d}(s) 
>\end{align*}$$
>Da cui disegniamo il diagramma di Bode del modulo:
>![[Pasted image 20261223182412.png|center]]
>
>Per le proprietà del diagramma di Bode del modulo: $$f_{T}= \frac{A_{0}f_{0}}{A_{T}}= \frac{- \left(1+ \frac{R_{2}}{R_{1}}\right)f_{t}}{1+ \frac{R_{2}}{R_{1}}}$$
>Possiamo quindi dire che: $$G_\text{reale}(s)\simeq \left(1+ \frac{R_{2}}{R_{1}}\right)\cdot\frac{1}{1+ s\tau_{PR}}\qquad \tau_{PR}= \frac{1}{2\pi f_{T}}$$

>[!example] Risposta allo scalino
>Consideriamo un ingresso $V_\text{in}(t)=V_{x}\text{sca}(t)$.
>Dall'esempio precedente abbiamo che: $$G_\text{reale}(s)\simeq \left(1+ \frac{R_{2}}{R_{1}}\right)\cdot\frac{1}{1+ s\tau_{PR}}\qquad \tau_{PR}= \frac{1}{2\pi f_{T}}$$
>Possiamo approssimare il secondo blocco alla funzione di trasferimento di un semplice circuito RC:
>![[Pasted image 20261223184039.png|center]]
>$$G(s)= \frac{1}{1+sRC}\qquad \tau_{RC}=RC$$
>Possiamo semplicemente studiare questo circuito e scalarlo per $1+ \frac{R_{2}}{R_{1}}$ per ottenere che avremo $V_\text{out}(0)=0\text{ V}$ e $V_{\text{out},\infty}= V_{x}\left(1+ \frac{R_{2}}{R_{1}}\right)$

### Configurazione invertente
>[!note]
>Consideriamo il seguente circuito:
>![[Pasted image 20261222172848.png|center]]
>Questo ha guadagno ideale: $$G_\text{id}= - \frac{R_{2}}{R_{1}}$$
