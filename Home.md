Welcome to the chatUDP wiki!

Quando è stata assegnata la realizzazione di questo progetto,sono partito inizialmente con le idee un po confuse,i concetti di partenza sui Client e sui Server erano chiari a livello logico ma meno chiari a livello teorico e progettuale,per questo motivo sono partito nel complesso abbastanza scoraggiato.
Come primo passo,secondo me fondamentale per una corretta esecuzione del lavoro,mi sono preoccupato di rivedere tutti gli appunti teorici spiegati e presi a lezione e ne ho studiati i concetti che ho deciso di inserire nelle righe sottostanti:

SOCKET: l'argomento spiegato in classe più volte,con lo scopo di farlo riuscire a comprendere al meglio a noi studenti è stato quello sulla teoria dei SOCKETS ;esso viene utilizzato per la realizzazione di una qualsiasi comunicazione UDP instaurata tra un Server e un Client per consentire l'invio e la ricezione di dati tra due o più Host comunicanti. Quando si parla di Socket,si fa riferimento ad un canale di comunicazione composto ai propri estremi da un indirizzo di porta(Port Address) e da un indirizzo Ip(IP address).  
![](https://github.com/Alessandro-Benvenuti-Peano-5C/chatUDP/blob/master/sockets.gif)

CLIENT: 
SERVER
Come abbiamo già detto il Server rimane sempre in ascolto e ha bisogno di un solo thread (necessario per la connessione). La riga di codice utilizzata per far partire il thread è: thread.start(); ma dobbiamo ricordarci che il metodo associato nel thread è public void run().

Nella thread viene creata una classe CLIENTS che memorizza l'indirizzo e la porta di tutti i clients che si collegano al server e servirà per poter inviare a tutti i client connessi i messaggi ricevuti da un client. Nel metodo run() creo un buffer che contenga il messaggio ricevuto o da inviare e, usando la classe DatagramPacket, creo un datagramma usando il buffer.

CODICE: DatagramPacket request = new DatagramPacket(buffer, buffer.length);

Dopo l'inizializzazione delle vari classi, il Server si metterà in attesa di ricevere messaggi e di conseguenza dopo aver salvato indirizzo e porta del client creerà una stringa (composta dal messaggio ricevuto) e lo invierà come risposta a tutti i client connessi.

!! Se il messaggio che si riceve è "quit", il client viene rimosso dalla chat e si scollega dal server. !!

CLIENT
Nel creare una chat siamo partiti studiando il ClientEcho e su esso abbiamo riportato modifiche fino a farlo diventare una ClientChat. La differenza tra i due Client è:

il ClientEcho dopo l'invio del messaggio non rimaneva più in ascolto mentre il ClientChat rimane sempre in ascolto anche se non invia nulla perché può ricevere altri messaggi (come gia detto prima).
Il progetto client è composto da tre classi (un main e due thread). Il main si occupa di:

inizializzare l'indirizzo IP (127.0.0.1 ---> localhost) e la porta;
dopo aver creato un socket, avvia i due thread.
I due thread sono rispettivamente SendUserInputToServer e ReceiveFromServerAndPrint . Il primo thread si occupa (come gia dice il nome) di prendere il messaggio del Client e inviarlo al Server. Crea un buffer nel quale, dopo averlo convertito in byte, inserisce il messaggio che l'utente ha inserito e in seguito crea un datagramma (con la classe DatagramPacket) inserendo come parametri il buffer, la sua lunghezza, l'indirizzo e la porta).

CODICE: userDatagram = new DatagramPacket(buffer, buffer.length, address, UDP_port);

Infine invia tutto il pacchetto al server.

Il secondo thread si occupa invece della ricezione dei messaggi dal server. Inizialmente crea un buffer ([100]) e un datagramma (contenente il buffer) nel quale verrà poi inserito il messaggio ricevuto. Infine il messaggio verrà trasformato in stringa e stampato in output.
 Ma nonostante tutte le difficoltà riscontrate e soprattutto invogliato da una sorta di curiosità nel poter apprendere e conoscere il vero e proprio funzionamento di una chat,ho cominciato a guardare e ad analizzare i vari pezzi di codice forniti appositamente dai professori come fonti di esempi,grazie anche al loro aiuto e alla loro pazienza nel rispiegarmi più volte le cose,sono riuscito a realizzare in modo autonomo e soprattutto comprendendo ciò che stavo scrivendo la prima parte del lavoro,ovvero realizzare un progetto seguendo le loro orme e l'infarinatura dei concetti data,utilizzando come IDE di programmazione Netbeans e sfruttando le potenzialità del linguaggio di programmazione Java. Ho così creato una cartella iniziale di riferimento nominata come     " TpsChat " e al suo interno vi ho posto altre due cartelle molto importanti nominate come " ChatServer " e " ChatClient ", contenenti al loro interno il codice base del progetto.
- Cartella di partenza
![](https://github.com/Alessandro-Benvenuti-Peano-5C/chatUDP/blob/master/Cattura1.PNG)

- Cartelle al suo interno
![](https://github.com/Alessandro-Benvenuti-Peano-5C/chatUDP/blob/master/Cattura2.PNG)

Per una maggiore comodità,per avere inoltre un ordine logico e cronologico e per rendere più comprensibile la descrizione del lavoro da me eseguito ho suddiviso il lavoro in più fasi definite " Step " e ho fornito per ognuna di esse un'accurata documentazione del codice opportunamente modificato in base alle richieste ricevute.

1) L'obiettivo del Primo Step(1) del progetto era quello di modificare in modo opportuno l'esercitazione eseguita in precedenza,ovvero "ServerEcho" e renderla una chat dall'aspetto di base molto semplice ma con determinate caratteristiche fondamentali per l'adeguato funzionamento,il Client doveva quindi essere in grado di connettersi al Server e rimanere in ascolto,con la possibilità di poter ricevere messaggi da qualche altro utente in qualsiasi momento. Il Server doveva quindi essere in grado di inoltrare un messaggio ricevuto da un utente(client) a tutti gli utenti connessi alla Chat Client. Infine per poter verificare l'efficienza del lavoro eseguito,mi sono preoccupato di creare 5 coppie di Server-Client e verificarne la comunicazione tra loro attraverso l'invio e la ricezione di messaggi mediante la Chat.