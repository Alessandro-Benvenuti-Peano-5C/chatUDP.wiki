Welcome to the chatUDP wiki!

Quando è stata assegnata la realizzazione di questo progetto,sono partito inizialmente con le idee un po confuse,i concetti di partenza sui Client e sui Server erano chiari a livello logico ma meno chiari a livello teorico e progettuale,per questo motivo sono partito nel complesso abbastanza scoraggiato.

![](https://github.com/Alessandro-Benvenuti-Peano-5C/chatUDP/blob/master/Client-server-model.svg)

Come primo passo,secondo me fondamentale per una corretta esecuzione del lavoro,mi sono preoccupato di rivedere tutti gli appunti teorici spiegati e presi a lezione e ne ho studiati i concetti che ho deciso di inserire nelle righe sottostanti:

SOCKET: l'argomento spiegato in classe più volte,con lo scopo di farlo riuscire a comprendere al meglio a noi studenti è stato quello sulla teoria dei SOCKETS ;esso viene utilizzato per la realizzazione di una qualsiasi comunicazione UDP instaurata tra un Server e un Client per consentire l'invio e la ricezione di dati tra due o più Host comunicanti. Quando si parla di Socket,si fa riferimento ad un canale di comunicazione composto ai propri estremi da un indirizzo di porta(Port Address) e da un indirizzo Ip(IP address).  
![](https://github.com/Alessandro-Benvenuti-Peano-5C/chatUDP/blob/master/sockets.gif)

CLIENT: 

 Ma nonostante tutte le difficoltà riscontrate e soprattutto invogliato da una sorta di curiosità nel poter apprendere e conoscere il vero e proprio funzionamento di una chat,ho cominciato a guardare e ad analizzare i vari pezzi di codice forniti appositamente dai professori come fonti di esempi,grazie anche al loro aiuto e alla loro pazienza nel rispiegarmi più volte le cose,sono riuscito a realizzare in modo autonomo e soprattutto comprendendo ciò che stavo scrivendo la prima parte del lavoro,ovvero realizzare un progetto seguendo le loro orme e l'infarinatura dei concetti data,utilizzando come IDE di programmazione Netbeans e sfruttando le potenzialità del linguaggio di programmazione Java. Ho così creato una cartella iniziale di riferimento nominata come     " TpsChat " e al suo interno vi ho posto altre due cartelle molto importanti nominate come " ChatServer " e " ChatClient ", contenenti al loro interno il codice base del progetto.
- Cartella di partenza
![](https://github.com/Alessandro-Benvenuti-Peano-5C/chatUDP/blob/master/Cattura1.PNG)

- Cartelle al suo interno
![](https://github.com/Alessandro-Benvenuti-Peano-5C/chatUDP/blob/master/Cattura2.PNG)

Per una maggiore comodità,per avere inoltre un ordine logico e cronologico e per rendere più comprensibile la descrizione del lavoro da me eseguito ho suddiviso il lavoro in più fasi definite " Step " e ho fornito per ognuna di esse un'accurata documentazione del codice opportunamente modificato in base alle richieste ricevute.

1) L'obiettivo del Primo Step(1) del progetto era quello di modificare in modo opportuno l'esercitazione eseguita in precedenza,ovvero "ServerEcho" e renderla una chat dall'aspetto di base molto semplice ma con determinate caratteristiche fondamentali per l'adeguato funzionamento,il Client doveva quindi essere in grado di connettersi al Server e rimanere in ascolto,con la possibilità di poter ricevere messaggi da qualche altro utente in qualsiasi momento. Il Server doveva quindi essere in grado di inoltrare un messaggio ricevuto da un utente(client) a tutti gli utenti connessi alla Chat Client. Infine per poter verificare l'efficienza del lavoro eseguito,mi sono preoccupato di creare 5 coppie di Server-Client e verificarne la comunicazione tra loro attraverso l'invio e la ricezione di messaggi mediante la Chat.