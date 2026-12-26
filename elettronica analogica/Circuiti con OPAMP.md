### Buffer
>[!note]
>Un buffer è un circuito amplificatore con guadagno unitario $G=1$. Questo ha il seguente schema elettrico:
>![[Pasted image 20261223151007.png|center]]

### Integratore ideale
>[!note]
>Dato il circuito rappresentato in figura:
>![[Pasted image 20261224162319.png|center]]
>Si ha che: $$G_\text{id}(s)=- \frac{1}{sRC}\implies V_\text{out}(t)= - \frac{1}{RC}\int V_\text{in}(t)\text{ d}t$$

>[!tip] Effetto delle correnti di bias e integratore non ideale
>Analizziamo il contributo delle correnti di bias $I_{B}$:
>![[Pasted image 20261225173318.png|center]]
>
>La corrente $I_{B}$ passa per il condensatore, e vista la sua equazione costitutiva: $$I_{B}= C \frac{\text{d}V_{C}}{\text{d}t}$$
>E quindi, supponendo che il condensatore sia inizialmente scarico: $$V_\text{out}(t)\bigg|_{I_{B}}=-C\int I_{B}\text{ d}t$$
>In condizioni non ideali raggiungeremo il minimo di tensione dell'alimentazione dell'operazionale $V_{SS}$, e una volta raggiunto la retroazione non riuscirà più ad essere efficace. Questo avverrà dopo: $$\Delta t= |V_{SS}| \frac{C}{I_{C}}$$
>
>Consideriamo ora il circuito:
>![[Pasted image 20261225175237.png|center]]
>
>Avremo che: $$V_{R_{2}}= I_{B}R_{2}\implies V_\text{out}=- I_{B}R_{2}$$
>
>Verifichiamo ora la sua funzione di trasferimento. Abbiamo che: $$G_\text{id}(s)= -\frac{R_{2}\parallel \frac{1}{sC}}{R_{1}}= - \frac{R_{2}}{R_{1}}\frac{1}{1+s CR_{2}}$$

### Trigger di Schmitt
 >[!note]
 >Si consideri il circuito in figura:
 >![[Pasted image 20261225191214.png|center]]
 >Si ha che: $$\begin{align*}
>\varepsilon>0&\implies V_\text{out}\to +\infty\implies V_\text{out}=V_{DD}\\
>\varepsilon<0&\implies V_\text{out}\to -\infty\implies V_\text{out}=V_{SS}
>\end{align*}$$
>Inoltre: $$G_\text{loop}= \frac{R_{1}}{R_{1}+R_{2}}A_{d}$$

>[!tip] Caratteristica statica del circuito
>La tensione di uscita potrà assumere solamente i valori $V_{DD}$ e $V_{SS}$. Possiamo dire che: $$V^{+}=V_\text{out} \frac{R_{1}}{R_{1}+R_{2}}$$
>Che vista la natura binaria di $V_\text{out}$ può assumere solo due valori possibili. Avremo dunque che la caratteristica statica assieme i seguenti valori:
>![[Pasted image 20261225192053.png|center]]

### Comparatore
>[!note]
>Dato lo schema circuitale:
>![[Pasted image 20261225200601.png|center]]
>Questo ha: $$V_\text{out}=(V_\text{in}-V_\text{REF})A_{d}$$
>E quindi:
>![[Pasted image 20261225200720.png|center]]

Purtroppo però sulla tensione di ingresso avremo un rumore, e pertanto la sua tensione d'uscita è influenzato anche da essa:

![[Pasted image 20261225200943.png|center]]

### Multivibratore astabile
>[!note]
>Il multivibratore astabile è un circuito che vibra tra due condizioni senza mai raggiungere uno stato stabile. Permette di generare un onda quadra, ed è realizzato tramite il seguente schema elettrico:
>![[Pasted image 20261225201230.png|center]]

>[!tip] Caratteristica del circuito
>![[Pasted image 20261225202426.png|center]]

 Questa ha frequenza di oscillazione: $$f_\text{osc}= \frac{1}{T}\qquad T= 2RC\ln\left( \frac{2R_{1}+R_{2}}{R_{2}}\right)$$