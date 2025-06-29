# **Guida ai Tag XML per Dynamic Widget Builder**

Questa sezione illustra i tag XML supportati da DynamicWidgetBuilder e i loro attributi principali. Ogni tag XML corrisponde a un widget Flutter specifico, permettendoti di costruire interfacce utente dinamiche.

## **Widget Principali**

Questi sono i blocchi costruttivi fondamentali per creare le tue interfacce utente dinamiche.

### **Container**

* **Descrizione:** Un widget versatile che combina funzionalità di layout, pittura, posizionamento e dimensionamento. È ideale come contenitore generico per altri widget o per aggiungere stili.  
* **Attributi (Proprietà Dirette):**  
  * padding (stringa): Spazi interni. Puoi usare un singolo valore per tutti i lati (es. "16") o quattro valori left,top,right,bottom (es. "10,20,10,20").  
  * margin (stringa): Spazi esterni. Stesso formato di padding.  
  * color (stringa): Colore di sfondo in formato esadecimale (es. "\#FFCC80", "\#2196F3").  
  * borderRadius (stringa): Raggio degli angoli, per bordi arrotondati (es. "12", "30").  
  * height (numero): Altezza fissa del contenitore.  
  * width (numero): Larghezza fissa del contenitore.  
  * alignment (stringa): Allineamento del contenuto all'interno del contenitore (es. "center", "topLeft", "bottomRight").  
* **Contenuto (Figlio):** Un singolo widget (opzionale).  
* **Esempio XML:**  
  \<Container padding="16,16,16,16" color="\#2196F3" borderRadius="8"\>  
    \<Center\>  
      \<Text text="Dynamic Flutter App" fontSize="17" color="\#FFFFFF" fontWeight="bold" /\>  
    \</Center\>  
  \</Container\>

### **Column**

* **Descrizione:** Un widget che dispone i suoi figli in una singola colonna verticale.  
* **Attributi (Proprietà Dirette):**  
  * mainAxisAlignment (stringa): Come allineare i figli lungo l'asse principale (verticale). Valori comuni: "start", "center", "end", "spaceBetween", "spaceAround", "spaceEvenly".  
  * crossAxisAlignment (stringa): Come allineare i figli lungo l'asse trasversale (orizzontale). Valori comuni: "start", "center", "end", "stretch".  
* **Contenuto (Figli):** Qualsiasi numero di widget.  
* **Esempio XML:**  
  \<Column mainAxisAlignment="center" crossAxisAlignment="start"\>  
    \<Text text="Primo elemento" /\>  
    \<SizedBox height="10"/\>  
    \<Text text="Secondo elemento" /\>  
  \</Column\>

### **Row**

* **Descrizione:** Un widget che dispone i suoi figli in una singola riga orizzontale.  
* **Attributi (Proprietà Dirette):**  
  * mainAxisAlignment (stringa): Come allineare i figli lungo l'asse principale (orizzontale). Valori comuni: "start", "center", "end", "spaceBetween", "spaceAround", "spaceEvenly".  
  * crossAxisAlignment (stringa): Come allineare i figli lungo l'asse trasversale (verticale). Valori comuni: "start", "center", "end", "stretch".  
* **Contenuto (Figli):** Qualsiasi numero di widget.  
* **Esempio XML:**  
  \<Row mainAxisAlignment="spaceAround" padding="8,8,8,8"\>  
    \<Text text="Item A" /\>  
    \<Text text="Item B" /\>  
    \<Icon icon="Icons.star" size="20" /\>  
  \</Row\>

### **Text**

* **Descrizione:** Un widget che visualizza una stringa di testo.  
* **Attributi (Proprietà Dirette):**  
  * text (stringa, **richiesto**): Il contenuto testuale da visualizzare.  
  * color (stringa): Colore del testo (es. "\#000000" per nero, "\#FFFFFF" per bianco).  
  * fontSize (numero): Dimensione del font (es. "16", "24").  
  * fontWeight (stringa): Spessore del font. Valori comuni: "bold", "normal".  
  * textAlign (stringa): Allineamento orizzontale del testo all'interno del proprio box. Valori: "left", "center", "right".  
* **Esempio XML:**  
  \<Text text="Hello, Flutter Enthusiast" fontSize="16" color="\#FFFFFF" fontWeight="bold" /\>

### **Center**

* **Descrizione:** Un widget che centra il suo singolo figlio all'interno dello spazio disponibile.  
* **Contenuto (Figlio):** Un singolo widget.  
* **Esempio XML:**  
  \<Center\>  
    \<Text text="Questo testo è centrato." /\>  
  \</Center\>

### **SizedBox**

* **Descrizione:** Un widget che impone dimensioni fisse al suo figlio o crea semplicemente uno spazio vuoto.  
* **Attributi (Proprietà Dirette):**  
  * width (numero): Larghezza fissa.  
  * height (numero): Altezza fissa.  
* **Contenuto (Figlio):** Un singolo widget (opzionale, se usato solo per spazio).  
* **Esempio XML (per spazio):**  
  \<SizedBox height="10"/\>

* **Esempio XML (per dimensione fissa):**  
  \<SizedBox width="150" height="50"\>  
    \<Container color="\#FF5722"\>  
      \<Center\>\<Text text="Box di dimensione fissa" color="\#FFFFFF"/\>\</Center\>  
    \</Container\>  
  \</SizedBox\>

### **Icon**

* **Descrizione:** Un widget che visualizza un'icona dal set di icone di Material Design.  
* **Attributi (Proprietà Dirette):**  
  * icon (stringa, **richiesto**): Il nome dell'icona, usando il formato Icons.nomeIcona (es. "Icons.person", "Icons.copy", "Icons.add").  
  * size (numero): Dimensione dell'icona in pixel.  
  * color (stringa): Colore dell'icona in formato esadecimale.  
* **Esempio XML:**  
  \<Icon icon="Icons.shopping\_cart" size="30" color="\#FFFFFF"/\>

### **Expanded**

* **Descrizione:** Utilizzato all'interno di Row, Column o Flex per espandere un figlio in modo che riempia lo spazio disponibile sull'asse principale.  
* **Attributi (Proprietà Dirette):**  
  * flex (numero, opzionale): Il fattore flessibile. Se più Expanded sono presenti, lo spazio viene distribuito in proporzione al loro valore flex. Default: 1\.  
* **Contenuto (Figlio):** Un singolo widget.  
* **Esempio XML:**  
  \<Row\>  
    \<Expanded flex="1"\>  
      \<Container color="\#FF0000"\>  
        \<Text text="Item Espanso 1" color="\#FFFFFF"/\>  
      \</Container\>  
    \</Expanded\>  
    \<SizedBox width="10"/\>  
    \<Expanded flex="2"\>  
      \<Container color="\#00FF00"\>  
        \<Text text="Item Espanso 2 (più grande)" color="\#000000"/\>  
      \</Container\>  
    \</Expanded\>  
  \</Row\>

### **Stack**

* **Descrizione:** Un widget che sovrappone una lista di children uno sopra l'altro. I children possono essere posizionati in modo specifico usando il widget Positioned.  
* **Contenuto (Figli):** Qualsiasi numero di widget.  
* **Esempio XML:**  
  \<Stack\>  
    \<Container color="\#9E9E9E" width="100" height="100"\>  
      \<Text text="Base Container" color="\#000000"/\>  
    \</Container\>  
    \<Positioned left="30" top="30"\>  
      \<Container color="\#E91E63" width="50" height="50"\>  
        \<Text text="Overlay" color="\#FFFFFF"/\>  
      \</Container\>  
    \</Positioned\>  
  \</Stack\>

### **Positioned**

* **Descrizione:** Utilizzato esclusivamente all'interno di uno Stack per controllare la posizione di un figlio in modo esatto.  
* **Attributi (Proprietà Dirette):**  
  * left, top, right, bottom (numero): Coordinate di posizionamento dal bordo corrispondente dello Stack.  
  * width (numero, opzionale): Larghezza fissa del figlio posizionato.  
  * height (numero, opzionale): Altezza fissa del figlio posizionato.  
* **Contenuto (Figlio):** Un singolo widget.  
* **Esempio XML:**  
  \<Positioned right="10" bottom="10"\>  
    \<Container color="\#03A9F4" width="30" height="30"\>  
      \<Text text="In basso a destra" color="\#FFFFFF" fontSize="8"/\>  
    \</Container\>  
  \</Positioned\>

### **GridView**

* **Descrizione:** Un widget che visualizza gli elementi in una griglia scrollabile. Ottimo per layout con elementi ripetuti.  
* **Attributi (Proprietà Dirette):**  
  * crossAxisCount (numero intero, **richiesto**): Il numero di colonne (o righe, se scrollDirection è orizzontale) nella griglia.  
  * mainAxisSpacing (numero, opzionale): Spaziatura tra gli elementi lungo l'asse principale.  
  * crossAxisSpacing (numero, opzionale): Spaziatura tra gli elementi lungo l'asse trasversale.  
  * childAspectRatio (numero, opzionale): Il rapporto d'aspetto (larghezza / altezza) di ogni elemento della griglia. Default: 1.0 (quadrato).  
  * height (numero, opzionale): Altezza fissa della GridView. Se non specificata, tenterà di occupare lo spazio disponibile.  
  * shrinkWrap (booleano, opzionale): Se true, la GridView occuperà solo lo spazio necessario ai suoi figli. Utile se la GridView è all'interno di una Column o Row. Default: false.  
* **Contenuto (Figli):** Una lista di widget.  
* **Esempio XML:**  
  \<GridView crossAxisCount="3" mainAxisSpacing="10" crossAxisSpacing="10" childAspectRatio="1" height="300"\>  
    \<Container color="\#FFEB3B" padding="10,10,10,10"\>  
      \<Center\>\<Text text="Grid Item 1" color="\#000000"/\>\</Center\>  
    \</Container\>  
    \<Container color="\#FF5722" padding="10,10,10,10"\>  
      \<Center\>\<Text text="Grid Item 2" color="\#FFFFFF"/\>\</Center\>  
    \</Container\>  
    \<Container color="\#4CAF50" padding="10,10,10,10"\>  
      \<Center\>\<Text text="Grid Item 3" color="\#FFFFFF"/\>\</Center\>  
    \</Container\>  
  \</GridView\>

### **ListView**

* **Descrizione:** Un widget che visualizza gli elementi in una lista scrollabile. È l'ideale per mostrare un numero elevato di elementi in modo efficiente.  
* **Attributi (Proprietà Dirette):**  
  * padding (stringa): Spazi interni della ListView. Formato left,top,right,bottom (es. "0,0,0,0").  
  * scrollDirection (stringa): La direzione di scorrimento. Valori: "vertical" (default) o "horizontal".  
  * shrinkWrap (booleano, opzionale): Se true, la ListView occuperà solo lo spazio necessario ai suoi figli. Utile quando annidata in una Column o Row. Default: false.  
  * height (numero, opzionale): Altezza fissa della ListView. Utile se shrinkWrap è true o se la lista ha un'altezza definita nel layout.  
* **Contenuto (Figli):** Una lista di widget.  
* **Esempio XML:**  
  \<ListView padding="10,20,10,20" height="200"\>  
    \<Container color="\#F5F5F5" padding="10,10,10,10" margin="0,0,5,0"\>  
      \<Text text="List Item 1" /\>  
    \</Container\>  
    \<Container color="\#E0E0E0" padding="10,10,10,10" margin="0,0,5,0"\>  
      \<Text text="List Item 2" /\>  
    \</Container\>  
    \<Container color="\#C0C0C0" padding="10,10,10,10" margin="0,0,5,0"\>  
      \<Text text="List Item 3" /\>  
    \</Container\>  
  \</ListView\>

### **Image**

* **Descrizione:** Un widget per visualizzare immagini. Supporta immagini da asset locali o da URL di rete.  
* **Attributi (Proprietà Dirette):**  
  * src (stringa, **richiesto**): Il percorso dell'immagine. Può essere un URL (es. "https://example.com/image.png") o un percorso asset (es. "assets/my\_image.jpg").  
  * width (numero, opzionale): Larghezza dell'immagine.  
  * height (numero, opzionale): Altezza dell'immagine.  
  * fit (stringa, opzionale): Come l'immagine dovrebbe riempire il suo spazio. Valori comuni: "cover", "fill", "contain", "fitWidth", "fitHeight".  
* **Esempio XML (da URL):**  
  \<Image src="https://via.placeholder.com/150" width="150" height="150" fit="cover"/\>

* **Esempio XML (da asset locale):**  
  \<Image src="assets/my\_local\_image.png" width="100" height="100"/\>

### **Spacer**

* **Descrizione:** Un widget che crea uno spazio flessibile all'interno di Row o Column, utile per spingere i widget l'uno lontano dall'altro.  
* **Attributi (Proprietà Dirette):**  
  * flex (numero, opzionale): Il fattore flessibile. Default: 1\.  
* **Contenuto:** Nessun figlio.  
* **Esempio XML:**  
  \<Row\>  
    \<Text text="Sinistra"/\>  
    \<Spacer flex="1"/\>  
    \<Text text="Destra"/\>  
  \</Row\>

### **Divider**

* **Descrizione:** Un widget che crea una linea orizzontale sottile, utile per separare il contenuto.  
* **Attributi (Proprietà Dirette):**  
  * height (numero, opzionale): L'altezza della linea (include lo spazio vuoto sopra e sotto).  
  * thickness (numero, opzionale): Lo spessore effettivo della linea.  
  * color (stringa, opzionale): Colore della linea in formato esadecimale.  
* **Contenuto:** Nessun figlio.  
* **Esempio XML:**  
  \<Divider height="20" thickness="1" color="\#CCCCCC"/\>

### **Scaffold**

* **Descrizione:** Implementa la struttura di base del Material Design. È il punto di partenza per la maggior parte delle schermate Flutter, fornendo una barra dell'app, un corpo e altri componenti standard.  
* **Attributi (Proprietà Dirette):**  
  * appBarTitle (stringa, opzionale): Il testo del titolo per la barra dell'applicazione.  
  * backgroundColor (stringa, opzionale): Il colore di sfondo del corpo dello Scaffold.  
* **Contenuto (Figlio):** Generalmente contiene un singolo widget che rappresenta il corpo della schermata (es. Column, ListView).  
* **Esempio XML:**  
  \<Scaffold appBarTitle="La Mia App Dinamica" backgroundColor="\#F5F5F5"\>  
    \<Column mainAxisAlignment="center" crossAxisAlignment="center"\>  
      \<Text text="Benvenuto nella tua app generata dinamicamente\!" fontSize="18"/\>  
      \<SizedBox height="20"/\>  
      \<Container padding="10,10,10,10" color="\#4CAF50" borderRadius="5"\>  
        \<Text text="Questo è un container dentro uno Scaffold" color="\#FFFFFF"/\>  
      \</Container\>  
    \</Column\>  
  \</Scaffold\>

### **Padding**

* **Descrizione:** Un widget che aggiunge un padding (spazio interno) al suo singolo figlio.  
* **Attributi (Proprietà Dirette):**  
  * padding (stringa, **richiesto**): I valori di padding. Stesso formato del Container: un singolo valore (es. "16") o quattro valori left,top,right,bottom (es. "10,20,10,20").  
* **Contenuto (Figlio):** Un singolo widget.  
* **Esempio XML:**  
  \<Padding padding="20,10,20,10"\>  
    \<Container color="\#FFC107"\>  
      \<Text text="Testo con padding extra" color="\#000000"/\>  
    \</Container\>  
  \</Padding\>

### **Flexible**

* **Descrizione:** Simile a Expanded, ma meno rigido. Flexible consente al suo figlio di essere dimensionato entro i vincoli dello spazio disponibile, ma non lo forza a riempirlo completamente. Utile in Row o Column.  
* **Attributi (Proprietà Dirette):**  
  * flex (numero, opzionale): Il fattore flessibile. Default: 1\.  
  * fit (stringa, opzionale): Come il figlio dovrebbe riempire lo spazio flessibile. Valori: "loose" (figlio può essere più piccolo del massimo) o "tight" (figlio deve riempire lo spazio massimo). Default: "loose".  
* **Contenuto (Figlio):** Un singolo widget.  
* **Esempio XML:**  
  \<Row\>  
    \<Flexible flex="1" fit="loose"\>  
      \<Container color="\#9C27B0" height="50"\>  
        \<Text text="Flexible Loose" color="\#FFFFFF"/\>  
      \</Container\>  
    \</Flexible\>  
    \<Flexible flex="1" fit="tight"\>  
      \<Container color="\#FF9800" height="50"\>  
        \<Text text="Flexible Tight" color="\#000000"/\>  
      \</Container\>  
    \</Flexible\>  
  \</Row\>

### **CircleAvatar**

* **Descrizione:** Un widget che crea un'immagine circolare, tipicamente usata per avatar utente o per icone con sfondo circolare.  
* **Attributi (Proprietà Dirette):**  
  * radius (numero, opzionale): Il raggio dell'avatar. Default: 20\.  
  * backgroundImage (stringa, opzionale): URL o percorso asset dell'immagine da usare come sfondo.  
  * backgroundColor (stringa, opzionale): Colore di sfondo se non c'è backgroundImage.  
  * child (stringa, opzionale): Un singolo widget da visualizzare al centro (es. Icon, Text).  
* **Esempio XML (con immagine):**  
  \<CircleAvatar radius="40" backgroundImage="https://via.placeholder.com/150/0000FF/FFFFFF?text=User"/\>

* **Esempio XML (con icona):**  
  \<CircleAvatar radius="30" backgroundColor="\#2196F3"\>  
    \<Icon icon="Icons.person" color="\#FFFFFF" size="30"/\>  
  \</CircleAvatar\>

### **Card**

* **Descrizione:** Un pannello Material Design usato per presentare le informazioni correlate in un modo flessibile e facile da comprendere. Appare come un foglio di materiale con elevazione.  
* **Attributi (Proprietà Dirette):**  
  * elevation (numero, opzionale): L'altezza della Card, che determina l'ombra sotto di essa. Default: 1.0.  
  * color (stringa, opzionale): Il colore di sfondo della Card.  
  * margin (stringa, opzionale): Spazi esterni della Card. Stesso formato di Container.  
  * borderRadius (stringa, opzionale): Raggio degli angoli. Stesso formato di Container.  
* **Contenuto (Figlio):** Un singolo widget (tipicamente Column o Row per organizzare il contenuto).  
* **Esempio XML:**  
  \<Card elevation="4" color="\#FFFFFF" margin="10,10,10,10" borderRadius="8"\>  
    \<Column padding="15,15,15,15"\>  
      \<Text text="Titolo della Card" fontSize="18" fontWeight="bold"/\>  
      \<SizedBox height="10"/\>  
      \<Text text="Questo è il contenuto del corpo della Card. Qui puoi inserire qualsiasi testo o altri widget."/\>  
    \</Column\>  
  \</Card\>

### **Switch**

* **Descrizione:** Un widget Material Design che permette all'utente di attivare o disattivare un'opzione.  
* **Attributi (Proprietà Dirette):**  
  * value (booleano, **richiesto**): Lo stato attuale dell'interruttore ("true" o "false").  
  * onChanged (stringa, **richiesto**): Il nome di una funzione JavaScript globale da chiamare quando lo stato cambia. La funzione riceverà il nuovo valore booleano come argomento.  
  * activeColor (stringa, opzionale): Colore dell'interruttore quando è attivo.  
  * inactiveThumbColor (stringa, opzionale): Colore del "pollice" (il cerchio mobile) quando è inattivo.  
* **Esempio XML:**  
  \<Switch value="true" onChanged="onSwitchChanged" activeColor="\#4CAF50" inactiveThumbColor="\#9E9E9E"/\>

  **Esempio di funzione JavaScript (nel tuo WebView, se Flutter espone queste funzioni):**  
  function onSwitchChanged(newValue) {  
      console.log("Switch value changed to: " \+ newValue);  
      // Puoi inviare questo valore all'applicazione nativa se necessario  
      // ad esempio, tramite Flutter's MethodChannel o WebView.postMessage  
  }

### **Slider**

* **Descrizione:** Un widget che permette all'utente di selezionare un valore da un intervallo continuo o discreto.  
* **Attributi (Proprietà Dirette):**  
  * value (numero, **richiesto**): Il valore attuale del slider.  
  * min (numero, opzionale): Il valore minimo del slider. Default: 0.0.  
  * max (numero, opzionale): Il valore massimo del slider. Default: 1.0.  
  * divisions (numero intero, opzionale): Il numero di divisioni discrete lungo il slider. Se impostato, il slider "si aggancerà" a questi punti.  
  * onChanged (stringa, **richiesto**): Il nome di una funzione JavaScript globale da chiamare quando il valore cambia. La funzione riceverà il nuovo valore numerico come argomento.  
  * activeColor (stringa, opzionale): Colore della parte attiva del slider.  
  * inactiveColor (stringa, opzionale): Colore della parte inattiva del slider.  
* **Esempio XML:**  
  \<Slider value="0.5" min="0" max="1" divisions="10" onChanged="onSliderChanged" activeColor="\#FF9800"/\>

  **Esempio di funzione JavaScript (nel tuo WebView):**  
  function onSliderChanged(newValue) {  
      console.log("Slider value changed to: " \+ newValue.toFixed(2));  
  }

### **TextField**

* **Descrizione:** Un campo di input di testo per l'utente.  
* **Attributi (Proprietà Dirette):**  
  * hintText (stringa, opzionale): Testo placeholder che appare quando il campo è vuoto.  
  * labelText (stringa, opzionale): Etichetta che fluttua sopra il campo quando è attivo.  
  * obscureText (booleano, opzionale): Se true, nasconde il testo (utile per password). Default: false.  
  * keyboardType (stringa, opzionale): Tipo di tastiera da mostrare. Valori: "text", "number", "email", "phone", "multiline", "url". Default: "text".  
  * onChanged (stringa, opzionale): Il nome di una funzione JavaScript globale da chiamare ogni volta che il testo cambia. La funzione riceverà la stringa del testo attuale come argomento.  
  * onSubmitted (stringa, opzionale): Il nome di una funzione JavaScript globale da chiamare quando l'utente preme "Invio" sulla tastiera. La funzione riceverà la stringa del testo come argomento.  
  * readOnly (booleano, opzionale): Se true, il campo non è modificabile. Default: false.  
  * initialValue (stringa, opzionale): Il valore iniziale del campo di testo.  
  * textColor (stringa, opzionale): Colore del testo inserito.  
  * fontSize (numero, opzionale): Dimensione del font del testo inserito.  
  * borderColor (stringa, opzionale): Colore del bordo del campo di testo.  
  * borderRadius (stringa, opzionale): Raggio degli angoli del bordo.  
* **Esempio XML:**  
  \<TextField hintText="Inserisci il tuo nome" labelText="Nome Utente" keyboardType="text" onChanged="onNameChanged" onSubmitted="onNameSubmitted" borderColor="\#007BFF" borderRadius="5"/\>

  **Esempi di funzioni JavaScript (nel tuo WebView):**  
  function onNameChanged(text) {  
      console.log("Testo cambiato: " \+ text);  
  }  
  function onNameSubmitted(text) {  
      console.log("Testo inviato: " \+ text);  
  }

### **CheckBox**

* **Descrizione:** Un widget che consente all'utente di selezionare o deselezionare un'opzione.  
* **Attributi (Proprietà Dirette):**  
  * value (booleano, **richiesto**): Lo stato attuale della checkbox ("true" o "false").  
  * onChanged (stringa, **richiesto**): Il nome di una funzione JavaScript globale da chiamare quando lo stato cambia. La funzione riceverà il nuovo valore booleano come argomento.  
  * activeColor (stringa, opzionale): Colore della checkbox quando è selezionata.  
* **Esempio XML:**  
  \<CheckBox value="true" onChanged="onAcceptTerms" activeColor="\#1976D2"/\>

  **Esempio di funzione JavaScript (nel tuo WebView):**  
  function onAcceptTerms(newValue) {  
      console.log("Termini accettati: " \+ newValue);  
  }

## **Tipi di Pulsanti Interattivi**

Questi widget sono pensati per l'interazione dell'utente e supportano la proprietà onPressed per attivare le WidgetAction definite.

### **FloatingActionButton**

* **Descrizione:** Un pulsante circolare flottante che rappresenta l'azione primaria su una schermata.  
* **Attributi (Proprietà Dirette):**  
  * onPressed (stringa, **richiesto**): L'azione da eseguire (un WidgetAction o una stringa contenente codice Dart complesso).  
  * backgroundColor (stringa): Colore di sfondo del pulsante.  
  * icon (stringa, opzionale): Il nome dell'icona da visualizzare sul pulsante.  
  * child (Widget XML, opzionale): Un widget figlio se non viene specificata icon.  
* **Esempio XML (con icona e azione semplice):**  
  \<FloatingActionButton onPressed="showAlert" backgroundColor="\#FFFF4081" icon="Icons.add" /\>

* **Esempio XML (con azione complessa Dart inline \- da usare con cautela):**  
  \<FloatingActionButton  
    onPressed="showModalBottomSheet(context: context, builder: (BuildContext context) \=\> Container(padding: EdgeInsets.all(16), child: Column(mainAxisSize: MainAxisSize.min, children: \[ListTile(leading: Icon(Icons.add), title: Text('Add New'), onTap: () { print('Add New pressed'); Navigator.pop(context); }), ListTile(leading: Icon(Icons.edit), title: Text('Edit'), onTap: () { print('Edit pressed'); Navigator.pop(context); }), \])));"  
    backgroundColor="\#FFFF4081"  
  /\>

  **Nota:** L'uso di codice Dart complesso direttamente nell'attributo onPressed è possibile ma rende l'XML meno leggibile e più propenso a errori. Si raccomanda di utilizzare WidgetAction e actionParams quando possibile.

### **TextButton**

* **Descrizione:** Un pulsante testuale piatto senza elevazione. Adatto per azioni secondarie.  
* **Attributi (Proprietà Dirette):**  
  * onPressed (stringa, **richiesto**): L'azione da eseguire.  
  * text (stringa, **richiesto**): Il testo da visualizzare sul pulsante.  
  * textColor (stringa): Colore del testo del pulsante.  
  * fontSize (numero): Dimensione del font del testo.  
* **Esempio XML:**  
  \<TextButton onPressed="showAlert" text="Click Me" textColor="\#0000FF" fontSize="16" /\>

### **ElevatedButton**

* **Descrizione:** Un pulsante con elevazione (ombra), che lo fa apparire "sollevato" dalla superficie. Ideale per azioni primarie o importanti.  
* **Attributi (Proprietà Dirette):**  
  * onPressed (stringa, **richiesto**): L'azione da eseguire.  
  * text (stringa, **richiesto**): Il testo del pulsante.  
  * backgroundColor (stringa): Colore di sfondo del pulsante.  
  * textColor (stringa): Colore del testo.  
  * fontSize (numero): Dimensione del font.  
  * borderRadius (stringa): Raggio degli angoli.  
  * elevation (numero): Altezza dell'ombra.  
* **Esempio XML:**  
  \<ElevatedButton onPressed="navigate" text="Go to Details" backgroundColor="\#FF9800" textColor="\#FFFFFF" fontSize="18" borderRadius="8" elevation="4" /\>

### **OutlinedButton**

* **Descrizione:** Un pulsante con un bordo, ma senza elevazione o riempimento di sfondo. Utile per azioni meno enfatiche o per indicare un'azione secondaria.  
* **Attributi (Proprietà Dirette):**  
  * onPressed (stringa, **richiesto**): L'azione da eseguire.  
  * text (stringa, **richiesto**): Il testo del pulsante.  
  * textColor (stringa): Colore del testo.  
  * fontSize (numero): Dimensione del font.  
  * borderRadius (stringa): Raggio degli angoli.  
* **Esempio XML:**  
  \<OutlinedButton onPressed="printMessage" text="Press Me" textColor="\#000000" fontSize="16" borderRadius="8" /\>

### **IconButton**

* **Descrizione:** Un pulsante che visualizza solo un'icona e risponde ai tocchi. Tipicamente usato in AppBar o BottomNavigationBar.  
* **Attributi (Proprietà Dirette):**  
  * onPressed (stringa, **richiesto**): L'azione da eseguire.  
  * icon (stringa, **richiesto**): Il nome dell'icona (es. "Icons.home").  
  * iconColor (stringa): Colore dell'icona (es. "\#FFFFFF").  
  * size (numero): Dimensione dell'icona.  
  * actionParams (stringa JSON, opzionale): Parametri aggiuntivi per l'azione. (Vedi sezione "L'Attributo actionParams").  
* **Esempio XML:**  
  \<IconButton onPressed="showSnackBar" icon="Icons.home" iconColor="\#FFFFFF" size="24" actionParams='{"message": "IconButton pressed\!"}' /\>

## **Gestione degli Eventi e Interazione (Eventi JavaScript)**

DynamicWidgetBuilder supporta l'interazione attraverso chiamate a funzioni JavaScript globali definite nel contesto del tuo WebView (o tramite un canale di comunicazione se implementato).

### **onClick (su Button, Container, Text, Icon, Image, Card, CircleAvatar)**

* **Descrizione:** Consente di definire il nome di una funzione JavaScript globale da eseguire quando l'utente tocca o clicca sul widget.  
* **Attributi (Proprietà Dirette):**  
  * onClick (stringa): Il nome della funzione JavaScript da chiamare. La funzione verrà eseguita senza argomenti.  
* **Esempio XML (su TextButton):**  
  \<TextButton text="Cliccami per Alert\!" onClick="myJsAlertFunction"/\>

* **Esempio XML (su Container):**  
  \<Container padding="10,10,10,10" color="\#FFCC80" onClick="logMessageInConsole"\>  
    \<Text text="Questo è un container cliccabile"/\>  
  \</Container\>

* **Esempio di funzione JavaScript (da definire nel tuo WebView o contesto JS):**  
  function myJsAlertFunction() {  
      alert("Hai cliccato il pulsante dal JS\!"); // O una funzione che chiama il nativo  
  }

  function logMessageInConsole() {  
      console.log("Il container è stato cliccato tramite onClick\!");  
  }

  **Nota:** L'integrazione di onClick con JavaScript richiede che il tuo ambiente Flutter (es. un WebView) esponga un'interfaccia JavaScript per ricevere queste chiamate o che queste funzioni siano definite globalmente nel contesto JS della WebView.

## **Funzioni JavaScript Predefinite (Utilità Nnative)**

DynamicWidgetBuilder può essere configurato per fornire alcune funzioni JavaScript globali predefinite che puoi richiamare direttamente dai tuoi eventi XML o dal tuo JavaScript personalizzato. Queste funzioni fungono da ponte per attivare funzionalità native dell'applicazione Flutter.

### **navigate(routeName)**

* **Descrizione:** Naviga verso una nuova rotta (schermata) nell'applicazione Flutter.  
* **Parametri:**  
  * routeName (stringa, **richiesto**): Il nome della rotta a cui navigare. Questo nome deve corrispondere a una rotta definita nel tuo MaterialApp di Flutter.  
* **Esempio XML (usato con onClick o onPressed):**  
  \<TextButton text="Vai a Schermata Dettaglio" onClick="navigate('detailScreen')"/\>

  **Esempio JavaScript (se chiami da JS):**  
  function goToDetailScreen() {  
      navigate('detailScreen');  
  }

### **showToast(message)**

* **Descrizione:** Mostra un breve messaggio "toast" (una notifica effimera) sulla schermata.  
* **Parametri:**  
  * message (stringa, **richiesto**): Il testo da visualizzare nel toast.  
* **Esempio XML:**  
  \<IconButton icon="Icons.check\_circle" onPressed="showToast" actionParams='{"message": "Operazione completata\!"}' /\>

  **Esempio JavaScript:**  
  function showSuccessToast() {  
      showToast('Dati salvati con successo\!');  
  }

### **showSnackbar(message, \[actionText\], \[onActionClick\])**

* **Descrizione:** Mostra una "snackbar" (una barra di notifica temporanea più complessa) nella parte inferiore dello schermo, con la possibilità di includere un pulsante di azione.  
* **Parametri:**  
  * message (stringa, **richiesto**): Il testo da visualizzare nella snackbar.  
  * actionText (stringa, opzionale): Testo per un pulsante di azione opzionale nella snackbar (es. "Annulla").  
  * onActionClick (stringa, opzionale): Il nome di una funzione JavaScript globale da chiamare se l'utente clicca sul pulsante di azione della snackbar.  
* **Esempio XML (solo messaggio):**  
  \<IconButton onPressed="showSnackbar" actionParams='{"message": "Elemento aggiunto al carrello."}' /\>

* **Esempio XML (con azione):**  
  \<IconButton onPressed="showSnackbar" actionParams='{"message": "Elemento eliminato.", "actionText": "Annulla", "onActionClick": "undoLastAction"}' /\>

  **Esempio JavaScript:**  
  function undoLastAction() {  
      console.log("Azione di annullamento eseguita\!");  
      showToast("Eliminazione annullata.");  
  }

### **setAppbarTitle(title)**

* **Descrizione:** Aggiorna dinamicamente il titolo della barra dell'applicazione (AppBar) dello Scaffold attuale.  
* **Parametri:**  
  * title (stringa, **richiesto**): Il nuovo titolo da impostare per l'AppBar.  
* **Esempio XML:**  
  \<IconButton onPressed="setAppbarTitle" actionParams='{"title": "Dettagli Utente"}' /\>

  **Esempio JavaScript:**  
  function updateAppTitle() {  
      setAppbarTitle('Profilo Aggiornato');  
  }