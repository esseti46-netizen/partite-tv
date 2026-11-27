PARTITE TV - progetto iniziale Samsung Tizen

Questo archivio contiene i file sorgente iniziali di una Web App Tizen:
- config.xml: configurazione dell'app per TV Samsung Tizen
- index.html: schermata di avvio e apertura diretta di https://partite.cc/

IMPORTANTE:
Questi sono i sorgenti, NON un pacchetto .wgt già installabile.
Per generare e firmare il .wgt servono gli strumenti Tizen e un certificato
di firma compatibile. La modalità sviluppatore della TV e l'installazione
si faranno in un secondo momento.

Nota tecnica:
L'app apre il sito tramite navigazione diretta, non tramite iframe, perché
alcuni siti impediscono di essere incorporati in una pagina esterna.
