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

Consideriamo in ingresso al blocco $A$ il segnale $\varepsilon$.

Se $\varepsilon\to 0$ si parla di retroazione negativa, mentre se $\varepsilon\to \infty$ si parla di retroazione positiva. In condizioni di idealità $\varepsilon=0$.

>[!tip] Collegamento in cascata
>Per il collegamento in cascata il guadagno diventa il prodotto dei guadagni delle singole configurazioni: $$G_\text{id}=G_{\text{id,1}}\times\cdots\times C_{\text{id},n}$$

### Configurazione non invertente
>[!note]
>Consideriamo il seguente schema circuitale:
>![[Pasted image 20261222172131.png|center]]
>
>Questo ha guadagno ideale: $$G_\text{id}=1+ \frac{R_{1}}{R_{2}}$$

### Configurazione invertente
>[!note]
>Consideriamo il seguente circuito:
>![[Pasted image 20261222172848.png|center]]
>Questo ha guadagno ideale: $$G_\text{id}= - \frac{R_{2}}{R_{1}}$$

### Calcolo del guadagno d'anello
>[!note]
>Per calcolare il guadagno d'anello ci basta seguire il seguente algoritmo:
>1. Si spengono tutti generatori indipendenti di tensione e di corrente
>2. Si taglia l'anello dopo l'uscita dell'OPAMP
>3. Si applica un un generatore di tensione $V_{T}$ (oppure $I_{T}$) al lato dell'anello tagliato non in uscita all'OPAMP
>4. Misuriamo $V_{T}'$ (oppure $I_{T}'$) all'uscita dell'OPAMP
>
>Dopo questo algoritmo si avrà che: $$G_\text{loop}= \frac{V_{T}'}{V_{T}}\qquad\text{oppure}\qquad G_\text{loop}= \frac{I_{T}'}{I_{T}}$$

Il segno di $G_\text{loop}$ ci permette di capire se la retroazione è negativa o positiva.