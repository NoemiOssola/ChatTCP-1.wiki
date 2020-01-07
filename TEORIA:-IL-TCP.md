Come abbiamo visto nella scorsa esercitazione([CLICCA QUI](https://github.com/NoemiOssola/chatUDP) ) esistono due protocolli di rete: l' UDP e il **TCP**.

***

# IL TCP

![1](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR4DE0bRyljqo49r8FnS5AaNcrzKYyuWdmGpKHtpfI0cWXJtSuH&s)

Il TCP(_Transmission Control Protocol_) è un protocollo di rete a pacchetto di livello di trasporto, appartenente alla suite di protocolli Internet, che si occupa di controllo della trasmissione ovvero rendere affidabile la comunicazione dati in rete tra mittente e destinatario.


Esso offre un servizio di trasporto a circuito virtuale, gestisce le eventuali ritrasmissioni delle unità non ricevute, ed effettua il riordino dei pacchetti fuori sequenza. 


Nel TCP, esiste una fase precedente alla comunicazione vera e propria, mediante la quale su entrambi gli estremi vengono predisposti dei buffer, e viene inizializzata una informazione di stato presso i due terminali, che tiene traccia dei pacchetti inviati e ricevuti.

## **CARATTERISTICHE PRINCIPALI:**

### IL TCP:

* è un _protocollo orientato alla connessione_ ovvero prima di poter trasmettere dati deve stabilire la comunicazione, negoziando una connessione tra mittente e destinatario, che rimane attiva anche in assenza di scambio di dati e viene esplicitamente chiusa quando non più necessaria. Esso quindi possiede le funzionalità per creare, mantenere e chiudere una connessione.


*  è un _protocollo affidabile_: garantisce la consegna dei segmenti a destinazione attraverso il meccanismo degli acknowledgements.


* garantisce che i _dati trasmessi_, se giungono a destinazione, lo facciano in _ordine e una volta sola _.


* offre funzionalità di _controllo di errore sui pacchetti_ pervenuti grazie al campo checksum contenuto nella sua PDU.


* possiede funzionalità di _controllo di flusso_ tra terminali in comunicazione e controllo della congestione sulla connessione, attraverso il meccanismo della finestra scorrevole. Questo permette di ottimizzare l'utilizzo dei buffer di ricezione/invio sui due end devices (controllo di flusso) e di diminuire il numero di segmenti inviati in caso di congestione della rete.


* fornisce un _servizio di multiplazione delle connessioni_ su un host, attraverso il meccanismo dei numeri di porta del mittente.

***

# **Come avviene la comunicazione?**


Prima ancora del trasferimento dei dati su canale di comunicazione e delle operazioni di controllo di trasmissione sul flusso dei dati in ricezione, in trasmissione TCP si occupa di instaurare la connessione agli estremi tra i processi applicativi dei terminali in comunicazione attraverso la definizione del socket ovvero coppia indirizzo IP, porta sia del mittente che del destinatario. 

Si ricorda invece che la commutazione interna nei nodi della rete di trasporto dati segue invece tipicamente la commutazione di pacchetto ovvero senza circuito o connessione fissa dedicata tipica invece della commutazione di circuito.

Il fine della connessione TCP è in ogni caso il riservamento di risorse tra processi applicativi che si scambiano informazioni o servizi tra loro (es. server e client). Al termine della connessione, TCP attua la fase dell'abbattimento della connessione. Le due procedure sono distinte e descritte a seguito. 
L'implementazione di applicazioni di connessione di rete a pacchetto ricade nell'ambito della cosiddetta programmazione socket.

![2](https://upload.wikimedia.org/wikipedia/commons/thumb/b/bb/TCP-Chiusura-a-4-vie.png/640px-TCP-Chiusura-a-4-vie.png)


