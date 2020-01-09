**Spiegazione del codice per il realizzamento di una chat TCP**

![1](http://blog.keliweb.it/wp-content/uploads/2013/11/client-server.gif)

***


# _IL SERVER_

Il server ha il compito di ricevere i vari messaggi dai Client e inoltrarli a tutti, in modo tale che essi possano essere ricevuti da tutti.


## Cosa bisognare fare?


### **_1) CREARE IL SERVER_**

>  ServerSocket server = new ServerSocket(numeroPorta);
System.out.println("Server è stato creato ed è in esecuzione");


Per garantire il funzionamento bisogna specificare il numero di porta, esso identificherà quale servizio il Server mette a disposizione. 

> int numeroPorta = 8888;
 //in questo caso il numero di porta è 8888

A tal punto, il Client quando deve accedere accedere ad un determinato servizio dovrà specificarlo.

### **_2) ATTENDERE LE RICHIESTE DI CONNESSIONI DAI VARI CLIENTS._**

> System.out.println("Sono in esecuzione, accetto la connessione e aspetto che mi arrivi qualcosa...");                
> SocketWorker w  = new SocketWorker(server.accept());
> w.registrazioneRicezioni(ricettore);
> ricettore.addListener(w);

Per la gestione è necessario utilizzare un meccanismo di MultiThread,in modo tale da riuscire a gestire tutti i client che vogliono utilizzare la chat e in conseguenza, inviare messaggi. 

> Thread t = new Thread(w);
> t.start();


***

**_Cosa servono i Thread?_**

Il thread che si occupa di ricevere le connessioni dei client dunque, ha compito di rimanere in ascolto su una determinata porta in attesa di connessioni da parte di un client; il server, a ogni nuova connessione, provvede a istanziare un nuovo oggetto dedicato con il compito di mantenere la connessione client-server per tutta la durata del suo collegamento e di occuparsi di ricevere e spedire i messaggi.


***

**_Cosa serve il SocketWorker?_**


Il SocketWorker ha il compito di gestire la connessione di un Client al Server,elaborando il testo ricevuto dai vari Client e inoltrandolo a tutti coloro che sono connessi al Server.

> class SocketWorker implements Runnable, ascoltatoreEventi, > > EventoPublisher {
>     private Socket client;
>     private PrintWriter out = null;
>     EventoReceiver receiver;
> 
>     SocketWorker(Socket client) {
>         this.client = client;
>        System.out.println("Connesso con: " + client);
>    }

Il SocketWorker è l' oggetto che si occupa di servire il client che si è connesso.
 Verrà generato un Worker per ogni client e successivamente verrà eseguito il Thread personale di ognuno di esso.
Qunado un Thread viene generato viene lanciato con esso la funzione run() che, dopo essersi connessio mediante il socket può inoltrare il messaggio e aspettare che gli altri lo possano ricevere.

> public void run(){
>         
>         BufferedReader inputBR = null;
>         try{
>           inputBR = new BufferedReader(new InputStreamReader(client.getInputStream()));
>           out = new PrintWriter(client.getOutputStream(), true);
>         } catch (IOException e) {
>           System.out.println("Errore:");
>           System.exit(-1);
>         }

>         String stringa = "";
>         int portaClient = client.getPort(); 
>         while(stringa != null){
>           try{
>             stringa = inputBR.readLine();
>             receiver.setNewMessaggio(stringa);
>             System.out.println(portaClient + ">> " + stringa);
>            } catch (IOException e) {
>             System.out.println("lettura da socket fallito");
>             System.exit(-1);
>            }
>         }
>         try {
>             client.close();
>             System.out.println("connessione con client: " + client + " terminata!");
>         } catch (IOException e) {
>             System.out.println("Errore connessione con client: " + client);
>         }
>     }



NotaBene: E' necessario che ogni Workers vengano registrati in una lista.

> public void registrazioneRicezioni(EventoReceiver r) {
>         this.receiver = r;
>     }


### **_3) RICEVERE MESSAGGI E INVIARLI_**

Per far ciò devo richiedere l'invio a tutti i workers di inviare il messaggio al proprio client.

> public void messaggioRicevuti(String m) {
>         this.receiver.setNewMessaggio(m);
>     }

Grazie a questo potranno leggere i vari messaggi.

> public void registrazioneRicezioni(EventoReceiver r) {
>         this.receiver = r;
>     }



***

***


# _IL CLIENT_

Il client ha solamente il compito di connettersi con il server, di rimanere in attesa di messaggi inviati dal server e, su richiesta dell’utente, deve inviare nuovi messaggi verso il server.

Per far questo è obbligato a conoscere il numero di porta del server a cui vuole collegarsi, connettersi al socket e inviare il messaggio.

>  String indirizzoStringa = "localhost";
>         int numeroPorta = 8888;


 E' possibile inoltre chiudere la connessione.

> System.out.println("Usa Ctrl-C per terminare, ENTER per spedire la linea di testo.\n");

## Come funziona il ricevimento?
 
Per la ricezione è necessario utilizzare un ascoltatore

> Ascoltatore l = new Ascoltatore(clientSocket);
>                 Thread t = new Thread(l);
>                 t.start();

Per il ricevimento è necessario utilizzare una classe "runnable". Il Client ricevendo il messaggio, lo scriverà sul terminale.

> class Ascoltatore implements Runnable {
> private Socket client;

>     Ascoltatore(Socket client) {
>         this.client = client;
>         System.out.println("In ascolto con: " + client);
>     }

>     public void run() {

>         BufferedReader inputSR = null;
>         try {
>             inputSR = new BufferedReader(new InputStreamReader(client.getInputStream()));
>         } catch (IOException e) {
>             System.out.println("IO Error!!!");
>             System.exit(-1);
>         }

>         String testoS = "";
>         try {
>             while ((testoS = inputSR.readLine()) != null) {
>                 System.out.println(testoS);
>                 if (testoS.contains("-")) {
>                     client.close();
>                     System.exit(0);
>                     break;
>                 }
>             }
>         } catch (IOException e) {
>             try {
>                 System.out.println("Connessione terminata dal Server");
>                 client.close();
>                 System.exit(-1);
>             } catch (IOException ex) {
>                 System.out.println("Errore");
>                 System.exit(-1);
>             }
>         }
>     }
> }

Grazie ad esso, si potrà vedere in output tutto ciò che gli altri utenti ci vogliono inviare e in conseguenza, rispondere.

> PrintWriter output = new PrintWriter(clientSocket.getOutputStream(), true);

>             BufferedReader inputSR = new BufferedReader(new InputStreamReader(System.in));
>             String userInput;

>             System.out.print(">");
>             while ((userInput = inputSR.readLine()) != null) {
>                 output.println(userInput);
>                 System.out.println("Messaggio spedito al server: " + userInput);
>                 System.out.print(">");
>             }
