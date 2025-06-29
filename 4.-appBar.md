## appBar
-   **`AppBar`**
    -   Permette di definire la barra superiore dell'applicazione con titolo, icone e azioni.
    -   **Attributi (Proprietà Dirette):**
    -   `backgroundColor`: Colore di sfondo (es. `#2196F3`, `red`).
    -   `elevation`: Altezza dell'ombra sotto l'AppBar, per un effetto di profondità (es. `4.0`).
    -   `centerTitle`: Allinea il titolo al centro (`true`/`false`).
    -   `toolbarHeight`: Altezza fissa della toolbar (es. `65.0`).
    -   **Elementi Figli (Contenuti):**
    -   **Titolo (`Text`):**
    -   Un tag `Text` con le sue proprietà, posizionato come primo figlio.
    -   Esempio: `<Text text="Mio Titolo" fontSize="20" color="#FFFFFF" />`
    -   **Widget Principale (`leading`):**
      -   Contenitore per un singolo widget a sinistra (es. icona menu, pulsante indietro).
        -   Esempio:
    ```xml
    <leading>
      <Icon icon="Icons.menu" color="#FFFFFF" size="24" />
    </leading>
    ```
    -   **Azioni (`actions`):**
    -   Contenitore per una lista di widget a destra (es. pulsanti icona).
    -   Esempio:
    ```xml
    <actions>
      <IconButton icon="Icons.search" iconColor="#FFFFFF" size="24" onPressed="doNothing" />
      <IconButton icon="Icons.more_vert" iconColor="#FFFFFF" size="24" onPressed="doNothing" />
    </actions>
    ```
    -   **Esempio XML Completo:**
    ```xml
    <appBar backgroundColor="#1E88E5" elevation="8.0" centerTitle="true" toolbarHeight="65.0">
      <Text text="La Mia App Dinamica" fontSize="22" color="#FFFFFF" fontWeight="bold" />
      <leading>
        <Icon icon="Icons.menu" color="#FFFFFF" size="28" />
      </leading>
      <actions>
        <IconButton icon="Icons.notifications" iconColor="#FFFFFF" size="26" onPressed="doNothing" />
        <IconButton icon="Icons.settings" iconColor="#FFFFFF" size="26" onPressed="doNothing" />
      </actions>
    </appBar>
    ```