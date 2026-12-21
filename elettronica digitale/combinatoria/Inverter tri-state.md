>[!note]
>Quando più porte logiche sono connesse in modo da creare conflitti (per esempio più porte collegate ad un bus che cercano di forzare valori diversi in uno stesso stante) si possono creare dei comportamenti non determinati.
>
>Per evitare questo tipo di inconvenienza si utilizza l'inverter tri-state, il quale può avere oltre allo stato logico alto e basso, uno stato logico ad alta impedenza, comportandosi come un circuito aperto.
>
>Il suo schema elettrico è:
>
>![[Pasted image 20261221194642.png|center]]
>
>Dove $E$ è l'ingresso di attivazione, se esso vale uno la porta è nello stato di alta impedenza, altrimenti non lo è.

