In questa pagina sono spiegate le funzioni dell'applicazione (PAGINA DA LEGGERE CON ATTENZIONE E CRITICARE).

L'idea di base dell'applicazione è memorizzare una serie di date di nascita dei propri amici e "ricorda di inviare un messaggio suggerendo un template proprio".

v 0.5 indica la versione da portare all'esame

* 0.5 L'importazione principale dei propri amici la si fa da Facebook autenticandosi e recuperando la lista dei propri amici la prima volta che sia apre l'applicazione. (Importazione trimestrale da Facebook per scaricare gli amici) (pensare a qualcosa che una volta fatto l'import da Facebook non lo rifaccia ogni volta, ma solo alla richiesta dell'utente). Vedere se l'autenticazione su Facebook si può fare senza il button esplicito. Inserire popup che chiede di scaricare i compleanni dei propri amici.

* 0.5 Sarà sempre possibile inserire un amico non su Facebook e gestire tutti gli amici registrati.

* 0.5 La memorizzazione dei propri amici sarà fatta su PARSE, la memorizzazione degli utenti che usano l'app va fatta su PARSE (gestione login),

* 0.5 notifica di compleanno con apertura applicazione e visualizzazione randomica di un testo di augri da inviare

* 0.5 aggiungere [Google Analytics](http://www.google.com/analytics/mobile/)

v. 1.0

* 1.0  scaricare la lista forzata di tutti gli amici di Facebook ripristinando tutti quelli cancellati

* 1.0 notifica di invio automatico degli auguri se impostato nell'applicazione 



Inserire una lista di frasi, in modo da cambiare i messaggi di auguri a random (per non inviare solita frase). Ovviamente divisi per uomo, donna e utilizzabili per entrambi basandosi sul sesso. La memorizzazione avviene su Parse di questi messaggi

L'applicazione per ogni amico schedulerà una notifica all'utente che quando viene selezionata mostra il template del messaggio preparato e lo invia

il sito deve supportare l'italiano e l'inglese