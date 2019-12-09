 
***
In questa lezione abbiamo imparato i comandi di rete, il primo comando, che fa visualizzare le impostazioni di rete, è:
# ifconfig;
 i comandi succesivi sono legati alla comunicazione; il professore ci ha insegnato la comunicazione tra server e  client.
il server deve creare un canale di comuicazione:
# es.: nc -l -p 1234
Dopodichè l'utente deve entrare nel comando di comunicazione, utilizzando sia l'inirizzo IP , che i comandi del canale di comunicazione:
# es.: nc 10.100.3.27 1234
Da qui in poi i due computer sono connessi e possono comunicare tra loro. 

Successivamente il professore ci ha insegnato un nuovo stile di scrittura, una texture diversa.
Il primo passo è stato quello di scaricare FIGLET che sarebbe il comando da utilizzare per riuscire a utilizzare la texture:
# es.: figlet ciao
in questo modo il comando fa apparire il testo o la parola (in questo caso la parola utilizzata è CIAO) con la texture.
L'ultima cosa che abbiamo imparato è stato utilizzare questa texture nella comunicazione usando il pipe, in questo modo:
# es.: figlet ciao| nc 10.100.3.27 1234

