Simulazione di corsa di cavalli con Thread in Java
Descrizione del progetto

Questo programma realizza una simulazione di una corsa tra più cavalli, utilizzando i thread di Java per eseguire i movimenti dei cavalli in parallelo.
Ogni cavallo è rappresentato da un oggetto della classe Cavalli, che estende la classe Thread, e simula il proprio galoppo indipendentemente dagli altri.

Struttura del progetto

Il progetto è composto da due file principali:

Cavalli.java
Contiene la definizione della classe Cavalli, che rappresenta un singolo cavallo.
Ogni cavallo ha un nome (name) e una velocità (lentezza), che determina il tempo di pausa tra un passo e l’altro.
Il metodo run() viene eseguito quando il thread viene avviato, e stampa i progressi del cavallo durante la corsa.

Main.java
Contiene il metodo main che:

Richiede all’utente di inserire la lentezza per ciascun cavallo.

Crea cinque oggetti Cavalli (Fulmine, Lampo, Rose, Margherita e Rambo).

Avvia i thread corrispondenti per far partire la corsa in parallelo.

Funzionamento

L’utente inserisce da tastiera un valore di lentezza (in millisecondi) per ogni cavallo.

Ogni cavallo inizia la propria corsa e stampa su console i propri passi.

Poiché ogni cavallo è eseguito in un thread separato, i messaggi appaiono in ordine variabile, simulando l’esecuzione contemporanea.


