>[!note]
>La porta di trasmissione consente di risolvere lo stesso problema degli inverter tri-state utilizzando il numero di MOSFET ridotto, a patto di accettare dei compromessi.

### Porta di trasmissione ad un solo MOSFET
>[!note]
>Lo schema elettrico di una porta di trasmissione ad un solo MOSFET è:
>![[Pasted image 20261221194959.png|center]]

In questa, se $E=1$ l'uscita assume il valore che assume l'ingresso, alternativamente la porta è nello stato ad alta impedenza.

Tuttavia questa ha un margine d'errore più alto. Infatti la tensione di uscita $Y$ non potrà mai superare il valore $V_{DD}-V_{T}$ quando è allo stato alto.

### Porta di trasmissione a due MOSFET
>[!note]
>Lo schema elettrico di una porta di trasmissione a due MOSFET è:
>![[Pasted image 20261221195239.png|center]]

In questa, se $E=1$ l'uscita assume il valore che assume l'ingresso, alternativamente la porta è nello stato ad alta impedenza.
