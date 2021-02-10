Il progetto QGIS, realizzato su Qgis 3.10, comprende tutti gli Strati, Temi e Classi previsti dalla Specifica (fascicolo 3), ordinati nella Table of Content (TOC) nello stesso modo (Fig.1).

![TOC](https://github.com/SITA-RegionePiemonte/USC2020/blob/main/immagini/help_TOC.gif "TOC di QGIS"|alt=octocat)
[[https://github.com/SITA-RegionePiemonte/USC2020/blob/main/immagini/USC.png|alt=octocat]]

_Fig. 1 - La TOC del progetto è organizzata in Strati, Temi e Classi come la specifica (Fascicolo 3)_

I vari livelli (corrispondenti alle classi della specifica) sono contenuti in un unico file (USC2020.gpkg), insieme alle tabelle contenenti i domini degli attributi.

Il formato geopackage, standard OGC, è letto dalla maggior parte dei software GIS moderni.

E’ presente una tabella METADATI (senza geometrie) in cui devono essere memorizzate alcune informazioni (tipologia di variante, fase procedimentale, numero e data della delibera di approvazione/adozione, professionista incaricato,…), da compilarsi per la consegna (Fig. 2).

Per ogni classe è stata realizzata una apposita maschera che facilita l’inserimento dei dati e l’interrogazione (Fig.3).

La compilazione del campo ISTAT (richiesto ad ogni inserimento di geometrie) avviene automaticamente, ma occorre compilare preventivamente la variabile di progetto ‘ISTAT’.

Per fare questo, aprire il progetto, andare sul menu Progetto, selezionare Proprietà, e quindi Variabili. Si troverà la variabile ‘ISTAT’ il cui valore dovrà essere settato al codice ISTAT del Comune in esame (Fig. 4). In questo modo, la compilazione del campo ISTAT per tutte le classi avverrà automaticamente.

Si rammenta che le vestizioni grafiche sono puramente indicative e devono essere riviste in base alle specificità del territorio comunale e del progetto di piano, in modo da garantire la leggibilità delle tavole e l'immediata riconducibilità degli oggetti grafici alla corrispondente normativa di attuazione.

Anche l’ordine di sovrapposizione dei livelli segue l’articolazione delle classi in specifica, e non è funzionale alla rappresentazione cartografica per gli allestimenti delle tavole. In tal senso si consiglia di utilizzare il pannello “Ordine Layer” per personalizzare l’ordine dei livelli senza modificarne la disposizione nella TOC e  lo strumento “Gestisci Temi Mappa” per impostare le viste dei diversi elaborati di consegna (fascicolo 2) con specifici livelli visualizzati.

Si rimane a disposizione per eventuali necessità di chiarimenti sugli aspetti tecnico-operativi attraverso gli uffici dei settori regionali competenti.

Il progetto presenta, inoltre, già precaricati alcuni servizi di mappa (WMS e WFS) che possono essere di utilità. Ulteriori servizi, maggiori informazioni e, se presenti, i dati in scarico sono recuperabili dal Geoportale Piemonte.


![esempio Metadati](/immagini/help_Metadati.gif "esempio Metadati")

_Fig. 2 - Tabella metadati. Sostituire il contenuto con le informazioni relative ai file di consegna. Ad ogni fase procedimentale corrisponde una versione dei file di consegna, e quindi la tabella conterrà sempre un solo record (riga)._




![esempio maschera data input1](/immagini/help_mask1.gif "esempio maschera data input1")


![esempio maschera data input2](/immagini/help_mask2.gif "esempio maschera data input2")


_Fig. 3 - Esempio di maschera per l’inserimento dei dati. Il tab “HELP” contiene indicazioni per la compilazione_





![impostazione variabili](/immagini/help_variabili.gif "impostazione variabili")

_Fig. 4 - Impostazione della variabile di progetto “ISTAT”._