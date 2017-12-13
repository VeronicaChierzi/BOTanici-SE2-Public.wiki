# Release notes
## Version - 1.0
La prima versione è al pari con la milestone v1. Tutte le features previste sono state implementate con successo.
E' stata data più importanza al back-end sin dall'inizio poichè molto più complicato e articolato. Il front-end si occupa infatti di mostrare le risposte ricevute dalle api e di fare loro richieste in base all'input dell'utente.
Gli eventi sono catalogati a partire dal giorno ordierno per i successivi 15 giorni.
Vengono memorizzati in un database e aggiornati con una frequenza di 6 ore (limite imposto dalle api gratuite). Gli eventi vengono presi da alcune pagine facebook attinenti a Trento e dal sito crushsite.it.

### Installazione
Dalla cartella Server:  
`npm install --save weather.js node-fetch express body-parser apiai mongoose fbgraph querystring uuid cheerio request`  
Per avviare:  
`node index.js`  


### Test
Dalla cartella Server:  
`npm test`  

### Comandi disponibili
Per chiedere un evento:
> Cosa fanno domani?
> Eventi sabato  
> Domani a Trento

Per chiedere il meteo:
> Meteo oggi  
> Porto l'ombrello alla cena di natale?

Eventi da un organizzatore:
> Cosa organizza Asi Leonardo?

### Known issues  
1. DialogFlow non capisce sempre nel modo corretto cosa l'utente ha chiesto.  



Torna alla [home](https://github.com/VeronicaChierzi/BOTanici-SE2-Public/wiki)