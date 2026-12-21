>[!note]
>Lo schema elettrico di una porta NOR è:
>
>![[Pasted image 20261221193219.png|center]]

>[!tip] Reti di pull up e pull down
>Un circuito è costituito da due parti tra loro complementari, detti rete di pull-up e pull-down.
>
>La rete di pull-up è costituita solo da transistori pMOS e serve a forzare ad alto l'uscita, mentre la rete di pull-down è costituita solo da transistori nMOS e serve a forzare a basso l'uscita. Nel caso nella porta NOR:
>
>![[Pasted image 20261221193503.png|center]]

Per analizzare il circuito basta approssimare che se l'ingresso vale $0$ allora i nMOS possono essere approssimati ad un circuito aperto, altrimenti ad un circuito chiuso. Al contrario, se l'ingresso vale $0$ allora i pMOS possono essere approssimati ad un circuito chiuso, altrimenti ad un circuito aperto.

### Consumo di potenza
>[!note]
>La corrente che va dall'alimentazione alla massa è sempre nulla: $$P_{s}=0\text{ W}$$
>La potenza dinamica corrisponde a: $$P_{d}=C_{L}\cdot V_{DD}^{2}\cdot f$$

