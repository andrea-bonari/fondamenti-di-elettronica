>[!note]
>La porta NAND è definita come:
>![[Pasted image 20261221194009.png|center]]

>[!tip] Realizzazione di reti CMOS
>Per realizzare una rete CMOS a partire da una funzione logica: $$Y=f(A,B,\cdots)$$
>Possiamo procedere realizzando la sua rete di pull-up e ricavare da essa la rete di pull-down.
>
>Per ricavare la rete di pull-up basta considerare la funzione $\overline{Y}$ e considerare i singoli mintermini che la costituiscono. Per ciascuno di questi inseriamo tanto pMOS in parallelo quante sono le variabili che vi compaiono, aventi come ingressi quelle stesse variabili. Colleghiamo poi in serie tra loro le parti del circuito cosi ottenuto.
>
>Per ottenere la rete di pull-down scambiamo i collegamenti in serie con dei collegamenti in parallelo, e usiamo degli nMOS al posto dei pMOS.

