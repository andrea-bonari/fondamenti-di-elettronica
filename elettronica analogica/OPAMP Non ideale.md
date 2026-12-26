>[!note]
>Un OPAMP non ideale ha:
>1. Guadagno $A_{d}(s)$ non infinito e dipendente dalla frequenza
>2. Limitazione di $V_\text{out}\in[V_{DD},0\text{ V}]$. Nello specifico quando l'OPAMP può raggiungere gli estremi si dice "rail to rail"
>3. Esistenza di una tensione $V_\text{offset}$, tale per cui per $V^{+}=V^{-}$: $$V^{+}=V^{-}\implies V_\text{out}=V_\text{offset}\cdot A_{d}\neq0\text{ V}$$
>4. Correnti di BIAS non nulle $I^{+}\simeq I^{-}\simeq I_{B}\neq0$. Queste sono costanti, uguali e entrambe uscenti o entranti.
>5. Corrente di offset $I_\text{offset}=I^{+}-I^{-}$, per cui: $$\begin{align*}
>I^{+}&= I_{B}+ \frac{I_\text{offset}}{2}\\
>I^{-}&= I_{B}- \frac{I_\text{offset}}{2}
>\end{align*}$$
>6. Resistenza di ingresso $R_\text{in}$ non infinita
>7. Resistenza in uscita $R_\text{out}\neq0$, per cui: $$V_\text{out}=(V^{+}-V^{-})A_{d} \frac{R_{L}}{R_{L}+R_\text{out}}$$
>8. Ha uno slew rate: $$SR= \frac{\text{d}V_\text{out}}{\text{d}t}\bigg|_{\max}$$
>9. Corrente di uscita limitata $I_\text{out}\in[I_\text{out,min},I_\text{out,max}]$. In caso di carico capacitivo si possono verificare fenomeni di slew rate esterno.

>[!tip] Effetto di $V_\text{offset}$ in un circuito retroazionato
>Consideriamo un OPAMP in configurazione non invertente, aggiungiamo un generatore $V_\text{offset}$ e si calcola il suo a $V_\text{out}$, spegnendo $V_\text{in}$.
>
>![[Pasted image 20261224144157.png|center]]
>
>$$V_\text{out}\bigg|_{V_\text{offset}}=-V_\text{offset} \left(1+ \frac{R_{2}}{R_{1}}\right)$$

>[!tip] Effetto di $I_{B}$ in un circuito retroazionato
>Consideriamo un OPAMP in configurazione non invertente, aggiungiamo due generatori $I_{B}$ e calcoliamo il loro contributo a $V_\text{out}$, spegnendo $V_\text{in}$.
>
>![[Pasted image 20261224145154.png|center]]
>
>$$\begin{align*}
>V_\text{out}\bigg|_{I_{B}}&= V_\text{out}\bigg|_{I_{B}^{+}}+V_\text{out}\bigg|_{I_{B}^{-}}\\
>&= \underbrace{0\text{ V}}_{V_\text{out}\bigg|_{I_{B}^{+}}}+\underbrace{-I_{B}R_{2}}_{V_\text{out}\bigg|_{I_{B}^{-}}}
>\end{align*}$$
>
>È possibile annullare questo effetto introducendo un resistore in serie all'altro morsetto $R_\text{in}$: $$V_\text{out}\bigg|_{I_{B}^{+}}=+I_{B}R_{\text{in}} \left(1+ \frac{R_{2}}{R_{1}}\right)$$
>Che: $$V_\text{out}\bigg|_{I_{B}^{+}}=0\text{ V}\iff R_\text{in}\left(1+ \frac{R_{2}}{R_{1}}\right)=R_{2}$$

>[!tip] Effetto di $I_\text{offset}$
>Consideriamo un OPAMP in configurazione non invertente, aggiungiamo due generatori $\frac{I_{offset}}{2}$ di segno arbitrario ma opposto e calcoliamo il loro contributo a $V_\text{out}$, spegnendo $V_\text{in}$.
>
>![[Pasted image 20261224152349.png|center]]
>
>$$\begin{align*}
>V_\text{out}\bigg|_{I_\text{offset}}&= V_\text{out}\bigg|_{\frac{I_{OS}}{2}^{+}}+V_\text{out}\bigg|_{\frac{I_{OS}}{2}^{-}}\\
>&= \pm\left[-\frac{I_{OS}}{2}R_{\text{in}} \left(1+ \frac{R_{2}}{R_{1}}\right)- \frac{I_{OS}}{2}R_{2}\right]
>\end{align*}$$

>[!tip] Effetto di $R_\text{in}$ in un circuito retroazionato
>Dato il circuito:
>![[Pasted image 20261224153532.png|center]]
>Calcoliamo $G_\text{id}$, in condizioni ideali $R_\text{in}\to \infty$: $$G_\text{id}= 1+ \frac{R_{2}}{R_{1}}$$
>Su $G_\text{loop}$ invece:
>![[Pasted image 20261224153914.png|center]]
>$$G_\text{loop}'= \frac{V^{+}-V^{-}}{V_\text{test}}$$
>$$V^{-}= V_\text{test} \frac{R_{1}\parallel(R_\text{in}+R_{3})}{[R_{1}\parallel(R_\text{in}+R_{3})]+R_{2}}\qquad V^{+}-V^{-}= -V^{-}\frac{R_\text{in}}{R_\text{in}+R_{3}}$$
>$$G'_\text{loop}= - \frac{R_\text{in}}{R_\text{in}+R_{3}}\cdot \frac{R_{1}\parallel(R_\text{in}+R_{3})}{[R_{1}\parallel(R_\text{in}+R_{3})]+R_{2}}$$

>[!tip] Effetto di $R_\text{out}$ su un circuito retroazionato
>Si consideri il circuito:
>![[Pasted image 20261224155444.png|center]]
>
>Calcoliamo $G_\text{id}$, in condizioni ideali $R_\text{out}= 0\space\ohm$: $$G_\text{id}= 1+ \frac{R_{2}}{R_{1}}$$
>Su $G_\text{loop}$ invece:
>![[Pasted image 20261224155848.png|center]]
>$$G_\text{loop}=- \frac{R_{1}}{R_{1}+R_{2}+R_\text{out}}A_{d}$$
