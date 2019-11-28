Welcome to the chatUDP wiki!

Quando è stata assegnata la realizzazione di questo progetto,sono partito inizialmente con le idee un po confuse,i concetti di partenza sui Client e sui Server erano chiari a livello logico ma meno chiari a livello teorico e progettuale,per questo motivo sono partito nel complesso abbastanza scoraggiato.

![](https://github.com/Alessandro-Benvenuti-Peano-5C/chatUDP/blob/master/Client-server-model.svg)

Come primo passo,secondo me fondamentale per una corretta esecuzione del lavoro,mi sono preoccupato di rivedere tutti gli appunti teorici spiegati e presi a lezione e ne ho studiati i concetti che ho deciso di inserire nelle righe sottostanti:

PROTOCOLLO UDP: lo User Datagram Protocol, abbreviato UDP, è un protocollo che consente l’invio senza connessione di datagrammi nelle reti basate su IP. Per raggiungere i servizi desiderati sugli host di destinazione, il protocollo ricorre alle porte elencate come uno dei componenti principali nell’intestazione UDP. Come molti altri protocolli di rete, UDP rientra nella famiglia di protocolli Internet, sebbene questo vada classificato nel livello di trasporto e quindi come istanza intermediaria tra il livello di rete e quello di applicazione. Con lo User Datagram Protocol un’applicazione può inviare delle informazioni molto velocemente, in quanto non occorre creare una connessione con il destinatario né attendere una risposta. Tuttavia, non vi sono garanzie che i pacchetti arrivino interi e nella stessa sequenza in cui sono stati inviati. Inoltre, questo protocollo è esposto a manipolazioni o accessi di terzi. I pacchetti difettosi sono riconoscibili da una checksum (somma di controllo).

![](https://github.com/Alessandro-Benvenuti-Peano-5C/chatUDP/blob/master/light04.png)

SOCKET: l'argomento spiegato in classe più volte,con lo scopo di farlo riuscire a comprendere al meglio a noi studenti è stato quello sulla teoria dei SOCKETS ;esso viene utilizzato per la realizzazione di una qualsiasi comunicazione UDP instaurata tra un Server e un Client per consentire l'invio e la ricezione di dati tra due o più Host comunicanti. Quando si parla di Socket,si fa riferimento ad un canale di comunicazione composto ai propri estremi da un indirizzo di porta(Port Address) e da un indirizzo Ip(IP address).  
![](https://github.com/Alessandro-Benvenuti-Peano-5C/chatUDP/blob/master/sockets.gif)

CLIENT: attraverso questo termine si fa riferimento a tutti i componenti hardware o software che sono in grado di accedere alle risorse o ai servizi erogati da un’altra componente, detta Server. Ad esempio, un computer che, tramite una rete informatica, richiede uno o più servizi ad un server mediante uno o più protocolli di rete, è un client hardware.
In poche parole, un client può essere considerato sia un dispositivo hardware, come un computer, uno smartphone o un tablet, sia un classico software, come un browser o un programma di posta elettronica. Esistono comunque anche dei software particolari, come il Web, la stampa in rete o i database, che a loro volta sono divisi in una parte client ed in una parte server: la parte client è residente ed in esecuzione su un comune PC mentre la parte server è invece residente ed in esecuzione direttamente sul server. Esistono inoltre dei casi in cui sia il client che il server si trovano sullo stesso dispositivo.

SERVER: attraverso questo termine si fa riferimento a tutti i componenti hardware o software che forniscono i dati richiesti da una o più componenti, dette Client. Non è altro che un computer e/o un programma in grado di rispondere alle richieste fatte da altri computer e/o da altri programmi. Ad esempio, un Server di posta elettronica potrebbe essere visto come una sorta di ufficio postale dove i vari utenti, ossia i Client, si recano per svolgere le proprie mansioni.
A differenza di un Client, un Server deve però essere capace di gestire tutti gli accessi, le risorse e i dati che gli vengono chiesti, per cui deve avere sia la potenza necessaria per assolvere a questi compiti, sia essere sempre in funzione, in modo tale da poter soddisfare di volta in volta le varie richieste dei Client.

![](https://github.com/Alessandro-Benvenuti-Peano-5C/chatUDP/blob/master/DQL-QAK-IHD-EMB_7f000001_22398300_a786c437_fig_1.jpg)

Nonostante tutte le difficoltà riscontrate e soprattutto invogliato da una sorta di curiosità nel poter apprendere e conoscere il vero e proprio funzionamento di una chat,ho cominciato a guardare e ad analizzare i vari pezzi di codice forniti appositamente dai professori come fonti di esempi,grazie anche al loro aiuto e alla loro pazienza nel rispiegarmi più volte le cose,sono riuscito a realizzare in modo autonomo e soprattutto comprendendo ciò che stavo scrivendo la prima parte del lavoro,ovvero realizzare un progetto seguendo le loro orme e l'infarinatura dei concetti data,utilizzando come IDE di programmazione Netbeans e sfruttando le potenzialità del linguaggio di programmazione Java. Ho così creato una cartella iniziale di riferimento nominata come     " TpsChat " e al suo interno vi ho posto altre due cartelle molto importanti nominate come " ChatServer " e " ChatClient ", contenenti al loro interno il codice base del progetto.
- Cartella di partenza
![](https://github.com/Alessandro-Benvenuti-Peano-5C/chatUDP/blob/master/Cattura1.PNG)

- Cartelle al suo interno
![](https://github.com/Alessandro-Benvenuti-Peano-5C/chatUDP/blob/master/Cattura2.PNG)

Per una maggiore comodità,per avere inoltre un ordine logico e cronologico e per rendere più comprensibile la descrizione del lavoro da me eseguito ho suddiviso il lavoro in più fasi definite " Step " e ho fornito per ognuna di esse un'accurata documentazione del codice opportunamente modificato in base alle richieste ricevute.

1) L'obiettivo del Primo Step(1) del progetto era quello di modificare in modo opportuno l'esercitazione eseguita in precedenza,ovvero "ServerEcho" e renderla una chat dall'aspetto di base molto semplice ma con determinate caratteristiche fondamentali per l'adeguato funzionamento,il Client doveva quindi essere in grado di connettersi al Server e rimanere in ascolto,con la possibilità di poter ricevere messaggi da qualche altro utente in qualsiasi momento. Il Server doveva quindi essere in grado di inoltrare un messaggio ricevuto da un utente(Client) a tutti gli utenti connessi alla Chat Client. Infine per poter verificare l'efficienza del lavoro eseguito,mi sono preoccupato di creare 5 coppie di Server-Client e verificarne la comunicazione tra loro attraverso l'invio e la ricezione di messaggi mediante la chat.

![](https://github.com/Alessandro-Benvenuti-Peano-5C/chatUDP/blob/master/5.PNG)

![](https://github.com/Alessandro-Benvenuti-Peano-5C/chatUDP/blob/master/verifica1.PNG)

2) L'obiettivo del Secondo Step(2) del progetto era quello di modificare in modo opportuno il codice Java(Client,SendUserInputToServer.java) dell'esercitazione eseguita per far si che durante l'esecuzione del Client e del Server venisse richiesto di inserire il nome utente del mittente del messaggio in modo tale da poter inviare un messaggio all'interno della chat consentendo di poter fare riferimento al suo nome.

Quella riportata qui sotto è la modifica del codice eseguita sulla classe " SendUserInputToServer.java " del Client:

![](https://github.com/Alessandro-Benvenuti-Peano-5C/chatUDP/blob/master/utenteCode.PNG)

Questo è invece il test della modifica apportata al codice:

![](https://github.com/Alessandro-Benvenuti-Peano-5C/chatUDP/blob/master/utente.PNG)

3) L'obiettivo del Terzo Step(3) del  progetto era quello di rendere più facile l'iterazione tra il codice e l'utente,proprio per questo,è stata creata ed inserita un'interfaccia grafica utilizzando le potenzialità di Java all'interno del Client. Mi sono servito dell'utilizzo della classe JFrame,che mi ha consentito di poter svolgere la progettazione in modo più efficace e allo stesso tempo semplice,soprattutto attraverso uno stile di creazione  dell'interfaccia da me stabilito. L'interfaccia,strutturata similmente ad una vera e propria chat di Whatsapp,consente all'utente che la utilizza di poter inserire il proprio Username,scrivere una parte di testo nell'apposito campo e di poterla inoltrare al Server,che dopo averla ricevuta,si occuperà di stamparla a video. 

Queste sono le funzionalità messe a disposizione dalla classe JFrame per la progettazione di un' Interfaccia Grafica:

![](https://github.com/Alessandro-Benvenuti-Peano-5C/chatUDP/blob/master/Gui.PNG)

Questo è invece il test della modifica apportata al codice attraverso l'aggiunta dell'Interfaccia Grafica:

![](https://github.com/Alessandro-Benvenuti-Peano-5C/chatUDP/blob/master/Gui2.PNG)

4) L'obiettivo del Quarto Step(4) del  progetto era quello di apportare una modifica al Server(UDPEcho.java) per consentirgli di inviare ad un nuovo utente appena entrato a far parte della chat gli ultimi 10 messaggi mandati da uno o più utenti e di consentirgli inoltre di prendere visione dei loro Username. Per far si che il codice eseguisse queste operazioni,mi sono fornito dell'utilizzo di una LinkedList(si occupa del salvataggio dei messaggi inviati dagli utenti),dove tramite un contatore(for) e delle operazioni di controllo(if-else),mi sono accertato del funzionamento del progetto. 

-Se ci sono 10 o meno messaggi all'interno della Chat ed un Client fa richiesta al Server per poter entrare a far parte di essa,il Server si occuperà di mostrare al nuovo utente gli ultimi 10(o <10) messaggi con i relativi Username dei mittenti.

-Se ci sono 10 o più messaggi all'interno della Chat ed un Client fa richiesta al Server per poter entrare a far parte di essa,il Server si occuperà di mostrare al nuovo utente gli ultimi 10 messaggi mandati in ordine cronologico all'interno della Chat con i relativi Username dei mittenti(scartando quindi i messaggi in eccesso dalla coda della lista).  

![](https://github.com/Alessandro-Benvenuti-Peano-5C/chatUDP/blob/master/Fine1.PNG)

Ho eseguito l'ultimo Test di questa esercitazione,ho riscontrato un risultato decisamente positivo e tutto funziona a dovere. Mi da sollievo essere riuscito a completare questo progetto,mi rende ancora più sereno e sicuro di me il fatto che ci sia stata una collaborazione tra me e i miei compagni nell'aiutarci a vicenda,nel poter comprendere al meglio gli argomenti che devo dire non sono stati cosi tanto scontati e banali e nel poter riuscire a giungere tutti insieme ad un obbiettivo comune!



