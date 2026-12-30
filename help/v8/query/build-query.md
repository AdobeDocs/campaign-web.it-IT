---
audience: end-user
title: Creare la prima query utilizzando il query modeler
description: Scopri come creare la prima query nel query modeler di Adobe Campaign Web.
exl-id: efd762b5-a7ae-49b4-ab74-5b43da1e574d
TQID: https://experienceleague.adobe.com/s8cjbxjs-71srb0hufQBlBgqJhUxBHFSHhBsxIDgVWQ
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '3080'
ht-degree: 30%
---
# Creare la prima query {#build-query}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come controllare le distribuzioni dei valori dei campi nel modellatore di query, aggiungere componenti di filtro utilizzando condizioni personalizzate, tipi di pubblico o filtri predefiniti e ridisporre i componenti nell&#39;area di lavoro in modo da poter perfezionare la query e convalidarla.

>[!ENDSHADEBOX]

Per iniziare a creare una query, accedi al query modeler dalla posizione desiderata, a seconda dell’azione da eseguire. Il modellatore di query si apre con un’area di lavoro vuota. Fai clic sul pulsante **+** per configurare il primo nodo della query.

>[!IMPORTANT]
>
>È disponibile una nuova interfaccia per Query Modeler. Il nuovo generatore di regole consente di creare la query con maggiore facilità grazie alla sua interfaccia semplificata. Per passare a questa esperienza, premi il pulsante di attivazione nell’angolo in alto a destra. Per tornare al modellatore di query classico in qualsiasi momento, è sufficiente premere nuovamente il pulsante per disattivare la nuova interfaccia. In questa nuova interfaccia è possibile applicare gli stessi principi del modellatore di query.
>![Immagine che mostra l&#39;interruttore per la nuova interfaccia del generatore di regole](assets/query-modeler-toggle.png){zoomable="yes"}

Puoi aggiungere due tipi di elementi:

* **I componenti filtro** (condizione personalizzata, pubblico Select, filtro predefinito) ti consentono di creare regole personalizzate, selezionare un pubblico o utilizzare un filtro predefinito per perfezionare la query. Vengono aggiunte all’inizio della query e nelle transizioni punteggiate. [Scopri come utilizzare i componenti per il filtro](#filtering)

  Esempio: *Destinatari abbonati alla newsletter &quot;Sport&quot;*, *Destinatari residenti a New York*, *Destinatari residenti a San Francisco*

>[!BEGINTABS]

>[!TAB Modellatore di query classico]

![Esempio di aggiunta di componenti di filtro a una query.](assets/query-add-component.png){zoomable="yes"}


>[!TAB Nuovo generatore di regole]

![Esempio di aggiunta di componenti di filtro a una query.](assets/ruleb-1.png){zoomable="yes"}

>[!ENDTABS]



* **Gli operatori di gruppo** (AND, OR, EXCEPT) consentono di raggruppare i componenti di filtro nel diagramma. Vengono aggiunte alle transizioni esistenti prima di un componente di filtro. [Scopri come utilizzare gli operatori](#filtering)

  Esempio: *Destinatari che sono VIP Super VIP **AND** per premiare **OR** Demo VIP, **ECCETTO** destinatari di età inferiore a 21 anni e superiore a 45.

>[!BEGINTABS]

>[!TAB Modellatore di query classico]

![Descrizione: esempio di aggiunta di operatori di gruppo a una query.](assets/ruleb-13.png){zoomable="yes"}

>[!TAB Nuovo generatore di regole]

![Esempio di aggiunta di componenti di filtro a una query.](assets/ruleb-14.png){zoomable="yes"}

>[!ENDTABS]


## Distribuzione dei valori in una query {#distribution-values-query}

La distribuzione dei valori mostra la percentuale di ciascun valore di un campo all’interno di una tabella, in base ai parametri di query correnti. Conoscere la distribuzione dei valori all’interno di una query aiuta a perfezionare la segmentazione.

Per accedere a questa opzione, nella query fai clic sul pulsante di selezione dell’attributo come mostrato di seguito. Quindi, fai clic sull&#39;icona **[!UICONTROL Informazioni]** accanto all&#39;attributo selezionato. Puoi accedere al pulsante **[!UICONTROL Distribuzione di valori]**.

![Descrizione: accesso all&#39;opzione di distribuzione dei valori in una query.](assets/values_query.png){zoomable="yes"}

>[!NOTE]
>
>* Per i campi con molti valori, vengono visualizzati solo i primi venti valori. In questi casi, un avviso di notifica **[!UICONTROL Carico parziale]** ti avvisa.
>* L&#39;opzione **[!UICONTROL Distribuzione dei valori]** è accessibile in ogni selettore di attributi. [Scopri come selezionare gli attributi](../get-started/attributes.md)
>* Puoi aggiungere condizioni ai risultati utilizzando **[ !Afiltri avanzati]**. [Ulteriori informazioni](../get-started/work-with-folders.md#filter-values).

## Aggiungere i componenti per il filtro {#filtering}

I componenti per il filtro consentono di perfezionare la query utilizzando:

* **[Condizioni personalizzate](#custom-condition)**: per filtrare la query creando la tua condizione personalizzata con gli attributi dal database e le espressioni avanzate.
* **[Tipi di pubblico](#audiences)**: per filtrare la query utilizzando un pubblico esistente.
* **[Filtro predefinito](#predefined-filters)**: per filtrare la query utilizzando filtri preimpostati esistenti.

### Configurare una condizione personalizzata {#custom-condition}

>[!CONTEXTUALHELP]
>id="acw_orchestration_querymodeler_customcondition"
>title="Condizione personalizzata"
>abstract="Le condizioni personalizzate sono componenti di filtraggio che consentono di filtrare la query creando la propria condizione con attributi provenienti dal database ed espressioni avanzate."

Per filtrare la query utilizzando una condizione personalizzata, effettua le seguenti operazioni:

1. Fai clic sul pulsante **+** sul nodo desiderato e seleziona **[!UICONTROL Condizione personalizzata]**. Il riquadro delle proprietà della condizione personalizzata viene visualizzato sul lato destro.

1. Nel campo **Attributo** selezionare l&#39;attributo dal database che si desidera utilizzare per creare la condizione. L’elenco degli attributi include tutti gli attributi del database di Campaign, inclusi quelli delle tabelle collegate. [Scopri come selezionare gli attributi e aggiungerli ai preferiti](../get-started/attributes.md)

   ![Selezione degli attributi per una condizione personalizzata in una query.](assets/query-custom-condition-fields.png){zoomable="yes"}

   >[!NOTE]
   >
   >Il pulsante **Modifica espressione** consente di utilizzare l&#39;editor espressioni Web di Campaign per definire manualmente un&#39;espressione utilizzando i campi delle funzioni di supporto e del database. [Scopri come modificare le espressioni](expression-editor.md)

1. Seleziona l’operatore da applicare dall’elenco a discesa. Sono disponibili diversi operatori da utilizzare. Gli operatori disponibili nell’elenco a discesa dipendono dal tipo di dati dell’attributo.

   +++Elenco degli operatori disponibili

   | Operatore | Scopo | Esempio |
   |---|---|---|
   | Uguale a | Restituisce un risultato identico ai dati immessi nella seconda colonna Valore. | Il cognome (@lastName) uguale a &quot;Jones&quot; restituirà solo i destinatari il cui cognome è Jones. |
   | Non uguale a | Restituisce tutti i valori non identici al valore inserito. | Lingua (@language) non uguale a &#39;Inglese&#39;. |
   | Maggiore di | Restituisce un valore maggiore del valore immesso. | L&#39;età (@age) maggiore di 50 restituirà tutti i valori maggiori di &#39;50&#39;, ad esempio &#39;51&#39;, &#39;52&#39;. |
   | Minore di | Restituisce un valore minore del valore immesso. | La data di creazione (@created) prima di &#39;DaysAgo(100)&#39; restituirà tutti i destinatari creati meno di 100 giorni fa. |
   | Maggiore o uguale a | Restituisce tutti i valori uguali o maggiori del valore immesso. | L’età (@age) maggiore o uguale a &quot;30&quot; restituirà tutti i destinatari di età pari o superiore a 30 anni. |
   | Minore o uguale a | Restituisce tutti i valori uguali o inferiori al valore immesso. | L’età (@age) inferiore o uguale a &quot;60&quot; restituirà tutti i destinatari di età pari o inferiore a 60 anni. |
   | Incluso in | Restituisce i risultati inclusi nei valori indicati. Questi valori devono essere separati da una virgola. | La data di nascita (@birthDate) è inclusa in &quot;12/10/1979,12/10/1984&quot; per restituire i destinatari nati tra queste date. |
   | Non in | Funziona come l’operatore Incluso in. In questo caso, i destinatari vengono esclusi in base ai valori immessi. | La data di nascita (@birthDate) non è inclusa in “10/12/1979,10/12/1984”. I destinatari nati in queste date non verranno restituiti. |
   | È vuoto | Restituisce risultati che corrispondono a un valore vuoto nella seconda colonna Valore. | Cellulare (@mobilePhone) è vuoto restituisce tutti i destinatari che non hanno un numero di cellulare. |
   | Non è vuoto | Funziona in modo inverso rispetto all’operatore È vuoto. Non è necessario immettere dati nella seconda colonna Valore. | Il campo E-mail (@email) non è vuoto. |
   | Inizia con | Restituisce i risultati che iniziano con il valore inserito. | Account # (@account) inizia con “32010”. |
   | Non inizia con | Restituisce i risultati che non iniziano con il valore inserito. | Il numero account (@account) non inizia con &quot;20&quot;. |
   | Contiene | Restituisce risultati contenenti almeno il valore inserito. | Il dominio e-mail (@domain) contiene &#39;mail&#39; restituirà tutti i nomi di dominio che contengono &#39;mail&#39;, ad esempio &#39;gmail.com&#39;. |
   | Non contiene | Restituisce risultati che non contengono il valore immesso. | Il dominio e-mail (@domain) non contiene &#39;vo&#39;. I nomi di dominio contenenti &#39;vo&#39;, ad esempio &#39;voilà.fr&#39;, non verranno visualizzati nei risultati. |
   | Simile a | Simile all&#39;operatore Contains, consente di inserire un carattere jolly % nel valore. | Cognome (@lastName) simile a “Jon%s”. Il carattere jolly funge da &quot;jolly&quot; per trovare nomi come &quot;Jones&quot;. |
   | Diverso da | Simile all&#39;operatore Contains, consente di inserire un carattere jolly % nel valore. | Cognome (@lastName) diverso da “Smi%h”. I destinatari il cui cognome è &quot;Smith&quot; non verranno restituiti. |

   +++

1. Nel campo **Valore**, definisci il valore previsto. È inoltre possibile utilizzare l’editor di espressioni web di Campaign per definire manualmente un’espressione utilizzando i campi delle funzioni di supporto e di database. A tale scopo, fare clic sul pulsante **Modifica espressione**. [Scopri come modificare le espressioni](expression-editor.md)

   *Esempio di query che restituisce tutti i profili di età pari o superiore a 21 anni:*

>[!BEGINTABS]

>[!TAB Modellatore di query classico]

![Esempio di query per il targeting di profili di età pari o superiore a 21 anni.](assets/query-custom-condition.png){zoomable="yes"}

>[!TAB Nuovo generatore di regole]

![Esempio di query per il targeting di profili di età pari o superiore a 21 anni.](assets/ruleb-3.png){zoomable="yes"}

>[!ENDTABS]

Per gli attributi di tipo data, i valori predefiniti sono disponibili utilizzando l&#39;opzione **[!UICONTROL Predefiniti]**.

>[!BEGINTABS]

>[!TAB Modellatore di query classico]

![Esempio di utilizzo di predefiniti di data in una query.](assets/date-presets.png){zoomable="yes"}

>[!TAB Nuovo generatore di regole]

![Esempio di utilizzo di predefiniti di data in una query.](assets/ruleb-4.png){zoomable="yes"}

>[!ENDTABS]

### Condizioni personalizzate sulle tabelle collegate (collegamenti 1-1 e 1-N){#links}

Le condizioni personalizzate consentono di eseguire query sulle tabelle collegate alla tabella attualmente utilizzata dalla regola. Questo include tabelle con un collegamento di cardinalità 1-1 o tabelle di raccolta (collegamento 1-N).

#### Collegamento 1-1

Per un collegamento **1-1**, passare alla tabella collegata, selezionare l&#39;attributo desiderato e definire il valore previsto.

Puoi anche selezionare direttamente un collegamento alla tabella nel selettore **Valore** e confermare. In tal caso, i valori disponibili per la tabella selezionata devono essere selezionati utilizzando un selettore dedicato, come illustrato nell’esempio seguente.

+++Esempio di query

In questo caso, la query esegue il targeting dei brand la cui etichetta è &quot;in esecuzione&quot;.

1. Naviga nella tabella **Brand** e seleziona l&#39;attributo **Label**.

   ![Schermata della tabella dei marchi](assets/rule-builder-1-1-attribute.png){zoomable="yes"}{width="85%" align="center"}

1. Definisci il valore previsto per l’attributo.

   ![Schermata della tabella dei marchi](assets/rule-builder-1-1-attribute-value.png){zoomable="yes"}{width="85%" align="center"}

Di seguito è riportato un esempio di query in cui è stato selezionato direttamente un collegamento di tabella. I valori disponibili per questa tabella devono essere selezionati da un selettore dedicato.

![Schermata della tabella dei marchi](assets/rule-builder-1-1-attribute-table.png){zoomable="yes"}{width="85%" align="center"}

+++ 

#### Collegamento 1-N

Per un collegamento **1-N**, è possibile definire le condizioni in due modi:

* **Select la raccolta stessa**, ad esempio **Acquisti**. Viene creata una condizione **[!UICONTROL exists, ad esempio]**, in cui è possibile aggiungere condizioni secondarie.

  +++Esempio di query

  In questo caso, la query è destinata a destinatari che hanno effettuato acquisti relativi al prodotto BrewMaster, per più di 100$.

  1. Select la tabella **Acquisti** e confermare.

  1. Fare clic su **[!UICONTROL Aggiungi condizione]** per definire le condizioni secondarie da applicare alla tabella selezionata.

     ![Schermata della tabella Acquisti](assets/rule-builder-1-n-purchase.png){zoomable="yes"}{width="85%" align="center"}

  1. Aggiungi condizioni secondarie in base alle tue esigenze.

     ![Schermata della tabella Acquisti](assets/rule-builder-1-n-collection.png){zoomable="yes"}{width="85%" align="center"}

  +++

* **Select è un attributo della raccolta**, ad esempio **Prezzo** in **Acquisti**. Sono disponibili tre opzioni per definire la condizione.

  ![Schermata che mostra le opzioni della condizione della raccolta](assets/rule-builder-collection.png){zoomable="yes"}{width="85%" align="center"}

  * **[!UICONTROL Predefinito]**: opzione consigliata per la maggior parte dei casi d&#39;uso. Crea automaticamente una condizione **[!UICONTROL esistente, ad esempio]**, per la raccolta. Equivale a selezionare la raccolta direttamente con il metodo descritto sopra e produce lo stesso risultato. Se ad esempio si seleziona l&#39;attributo **Prezzo** da **Acquisti**, viene creata una condizione **Acquisti esistenti, ad esempio**. È quindi possibile impostare l&#39;operatore e il valore, ad esempio **uguale a** `0`.

  * **[!UICONTROL Aggregato]**: applica una funzione di aggregazione all&#39;attributo di raccolta selezionato. Selezionare ad esempio **Conteggio** per creare una condizione come **Conteggio(Prezzo) uguale a 0**. È possibile utilizzare la condizione aggiuntiva per perfezionare i record inclusi nell’aggregazione.

  * **[!UICONTROL Avanzate]**: utilizza un join diretto all&#39;elemento della raccolta. L&#39;attributo selezionato viene valutato direttamente, ad esempio **Prezzo (acquisti/@price)**. Utilizzare questa opzione per una singola condizione sull&#39;elemento di raccolta.

  L&#39;opzione **[!UICONTROL Default]** è selezionata per impostazione predefinita. Utilizza **[!UICONTROL Aggregate]** quando devi contare o aggregare i record della raccolta oppure **[!UICONTROL Advanced]** quando devi eseguire un join diretto a un attributo della raccolta.

### Selezionare un pubblico {#audiences}

>[!CONTEXTUALHELP]
>id="acw_orchestration_querymodeler_selectaudience"
>title="Selezionare il tipo di pubblico"
>abstract="Utilizzando l’opzione **Seleziona pubblico**, puoi scegliere il pubblico da utilizzare per filtrare la query."

Per filtrare la query utilizzando un pubblico esistente, effettua le seguenti operazioni:

>[!BEGINTABS]

>[!TAB Modellatore di query classico]

1. Fai clic sul pulsante **+** sul nodo desiderato e scegli **[!UICONTROL Seleziona pubblico]**.

1. Il pannello delle proprietà **Seleziona pubblico** si apre sul lato destro. Scegli il pubblico che desideri utilizzare per filtrare la query.

   *Esempio di query che restituisce tutti i profili appartenenti al pubblico “Partecipanti al festival”:*

   ![Schermata di un esempio di query](assets/query-audience.png){zoomable="yes"}

>[!TAB Nuovo generatore di regole]

1. Fai clic sul pulsante **Espandi** accanto al pulsante **[!UICONTROL Aggiungi condizione]** e scegli **[!UICONTROL Pubblico Select]**.

1. Il pannello delle proprietà **Seleziona pubblico** si apre sul lato destro. Scegli il pubblico che desideri utilizzare per filtrare la query.

   *Esempio di query che restituisce tutti i profili appartenenti al pubblico &quot;Coffee Works&quot;:*

   ![Schermata di un esempio di query](assets/ruleb-7.png){zoomable="yes"}

>[!ENDTABS]

### Utilizzare un filtro preimpostato {#predefined-filters}

>[!CONTEXTUALHELP]
>id="acw_orchestration_querymodeler_predefinedfilter"
>title="Filtro preimpostato"
>abstract="Con l’opzione **Filtro preimpostato** puoi selezionare un filtro preimpostato dall’elenco dei filtri personalizzati o dai preferiti."

Per filtrare la query utilizzando un filtro preimpostato, effettua le seguenti operazioni:

>[!BEGINTABS]

>[!TAB Modellatore di query classico]

1. Fai clic sul pulsante **+** sul nodo desiderato e seleziona **[!UICONTROL Filtro preimpostato]**.

1. Il pannello delle proprietà **Filtro preimpostato** si apre sul lato destro. Seleziona un filtro preimpostato dall’elenco dei filtri personalizzati o dai preferiti.

   *Esempio di query che restituisce tutti i profili corrispondenti al filtro preimpostato “Clienti inattivi”:*

   ![Schermata di un esempio di query](assets/query-predefined-filter.png){zoomable="yes"}

>[!TAB Nuovo generatore di regole]

1. Fai clic sul pulsante **Espandi** accanto al pulsante **[!UICONTROL Aggiungi condizione]** e seleziona **[!UICONTROL Filtro predefinito]**.

1. Il pannello delle proprietà **Filtro preimpostato** si apre sul lato destro. Seleziona un filtro preimpostato dall’elenco dei filtri personalizzati o dai preferiti.

   *Esempio di query che restituisce tutti i profili corrispondenti al filtro preimpostato “Clienti inattivi”:*

   ![Schermata di un esempio di query](assets/ruleb-8.png){zoomable="yes"}

>[!ENDTABS]

### Copiare e incollare componenti {#copy}

Query Modeler consente di copiare uno o più componenti di filtro e incollarli al termine di una transizione. Questa operazione può essere eseguita nell’area di lavoro query corrente o in qualsiasi area di lavoro all’interno dell’istanza.

>[!NOTE]
>
>La selezione copiata viene mantenuta per tutto il tempo in cui si lavora nell’istanza. Se si disconnette e si effettua nuovamente l&#39;accesso, la selezione non sarà più disponibile per l&#39;incollamento.

>[!IMPORTANT]
>
>Al momento è impossibile copiare e incollare componenti nell’esperienza del nuovo generatore di regole. Per eseguire i passaggi successivi, fare clic sull&#39;interruttore **[!UICONTROL Torna all&#39;esperienza classica]** nella parte superiore per utilizzare il modello di query classico.


Per copiare e incollare i componenti di filtro, effettua le seguenti operazioni:

1. Select il componente filtro che desideri copiare facendo clic su di esso nell’area di lavoro della query. Per selezionare più componenti, utilizza lo strumento per la selezione multipla disponibile nella barra degli strumenti situata nell’angolo superiore destro dell’area di lavoro.

1. Se hai selezionato più componenti, fai clic sul pulsante **[!UICONTROL Copia]** nel riquadro delle proprietà del componente o sulla barra multifunzione blu nella parte inferiore dello schermo.

   | Copiare un singolo componente | Copiare più componenti |
   |  ---  |  ---  |
   | ![](assets/copy-single-component.png){zoomable="yes"}{width="200" align="center" zoomable="yes"} | ![](assets/copy-multiple-components.png){zoomable="yes"}{width="200" align="center" zoomable="yes"} |

1. Per incollare i componenti, fai clic sul pulsante + alla fine della transizione desiderata e seleziona **Incolla n elementi**.

   ![Esempio di incollamento dei componenti](assets/copy-paste.png){zoomable="yes"}

## Trascinare i componenti {#drag-and-drop}

>[!IMPORTANT]
>
>Questa funzione è disponibile solo per la nuova esperienza di generatore di regole.

Quando aggiungi componenti alla query, puoi spostarli verso l’alto o il basso utilizzando la funzione di trascinamento della selezione.

A sinistra di ogni componente, puoi fare clic sui punti e tenerli premuti per trascinare il componente verso l’alto o il basso, a seconda di dove desideri inserire e raggruppare i componenti.

![Gif che mostra come trascinare i componenti nel nuovo generatore di regole](assets/ruleb-drag.gif){zoomable="yes"}

## Combinare componenti di filtraggio con operatori {#operators}

>[!CONTEXTUALHELP]
>id="acw_orchestration_querymodeler_group"
>title="Gruppo"
>abstract="In questo riquadro, puoi modificare l’operatore utilizzato per collegare insieme più condizioni di filtro."

Ogni volta che si aggiunge un nuovo componente di filtro alla query, questo viene automaticamente collegato all&#39;altro componente da un operatore **AND**. Ciò significa che i risultati dei due componenti di filtraggio sono combinati.

In questo esempio, è stato aggiunto un nuovo componente di filtraggio per il tipo di pubblico alla seconda transizione. Il componente è collegato alla condizione di filtro predefinita con un operatore **AND**, il che significa che i risultati della query includono i destinatari interessati dal filtro predefinito &quot;Abbonati newsletter - MADRID&quot; E appartenenti al pubblico &quot;Acquirenti (in qualsiasi momento)&quot;.

>[!BEGINTABS]

>[!TAB Modellatore di query classico]

![Esempio di query](assets/query-operator.png){zoomable="yes"}

Per modificare l&#39;operatore utilizzato per collegare insieme le condizioni di filtro, fare clic su di esso e selezionare l&#39;operatore desiderato nel riquadro **Gruppo** visualizzato sul lato destro.

Gli operatori disponibili sono:

* **AND (intersezione)**: combina i risultati che corrispondono a tutti i componenti di filtraggio nelle transizioni in uscita.
* **OR (Unione)**: include i risultati che corrispondono ad almeno uno dei componenti di filtraggio nelle transizioni in uscita.
* **ECCETTO (esclusione)**: esclude i risultati che corrispondono a tutti i componenti di filtraggio nella transizione in uscita.

![Esempio di query](assets/query-operator-change.png){zoomable="yes"}

È inoltre possibile creare gruppi intermedi di componenti raggruppando i componenti in uno stesso gruppo e collegandoli tra loro. In questo modo, l’operatore AND viene inserito per impostazione predefinita e puoi quindi modificarlo nell’operatore desiderato.

>[!TAB Nuovo generatore di regole]

![Esempio di query](assets/ruleb-9.png){zoomable="yes"}

Per cambiare l’operatore utilizzato per collegare insieme le condizioni di filtro, fai clic su di esso, cambierà in O, ECCETTO, quindi di nuovo in E, e seleziona l’operatore desiderato.

Gli operatori disponibili sono:

* **AND (intersezione)**: combina i risultati che corrispondono a tutti i componenti di filtraggio nelle transizioni in uscita.
* **OR (Unione)**: include i risultati che corrispondono ad almeno uno dei componenti di filtraggio nelle transizioni in uscita.
* **ECCETTO (esclusione)**: esclude i risultati che corrispondono a tutti i componenti di filtraggio nella transizione in uscita.

![Esempio di query](assets/ruleb-10.gif){zoomable="yes"}

>[!ENDTABS]

Nell’esempio seguente, abbiamo creato un gruppo intermedio per includere i risultati del pubblico &quot;VIP to reward&quot; (Da a ricompensare) o &quot;Super VIP&quot; (Super).

>[!BEGINTABS]

>[!TAB Modellatore di query classico]

![Esempio di query](assets/query-intermediate-group.png){zoomable="yes"}

>[!TAB Nuovo generatore di regole]

![Esempio di query nel nuovo generatore di regole](assets/ruleb-11.png){zoomable="yes"}

>[!ENDTABS]

## Controllare e convalidare la query

>[!CONTEXTUALHELP]
>id="acw_orchestration_querymodeler_ruleproperties"
>title="Proprietà delle regole"
>abstract="Dopo aver creato la query nell’area di lavoro, puoi verificarla utilizzando il riquadro **Proprietà delle regole** sul lato destro.<br/>Questo riquadro consente di visualizzare i dati risultanti, recuperare una versione del codice SQL della query e verificare il numero di record target.<br/>Utilizza il pulsante **Seleziona o salva il filtro** per salvare la query come filtro preimpostato o sostituisci il contenuto dell’area di lavoro con un filtro esistente."

Dopo aver creato la query nell&#39;area di lavoro, puoi controllarla utilizzando il riquadro **Proprietà regola** situato sul lato destro. Questo riquadro viene visualizzato quando si crea una query per creare un pubblico. Le operazioni disponibili sono:

* **Visualizza risultati:** visualizza i dati risultanti dalla query.
* **Vista codice**: visualizza una versione della query basata su codice in SQL.
* **Calcola**: aggiorna e visualizza il numero di record interessati dalla query.
* **Selezionare o salvare il filtro**: scegli un filtro preimpostato esistente da utilizzare nell’area di lavoro oppure salva la query come filtro preimpostato per riutilizzarla in futuro. [Scopri come utilizzare i filtri preimpostati](../get-started/predefined-filters.md)

  >[!IMPORTANT]
  >
  >La selezione di un filtro preimpostato dal pannello Proprietà regole sostituisce la query creata nell’area di lavoro con il filtro selezionato.

Quando utilizzi la nuova esperienza di Generatore di regole, puoi visualizzare la popolazione target direttamente su ogni condizione e gruppo:

* Fai clic sull&#39;icona **Calcola la condizione** sulla condizione o sul gruppo desiderato per calcolare e visualizzare il numero di record interessati dalla query.
* Fare clic sul numero di risultati per visualizzare l&#39;elenco dettagliato dei record.

![Visualizzazione popolazione e risultati](assets/ruleb-11bis.png){zoomable="yes"}

Quando la query è pronta, fai clic sul pulsante **[!UICONTROL Conferma]** nell&#39;angolo superiore destro per salvarla.


>[!BEGINTABS]

>[!TAB Modellatore di query classico]

Puoi modificare la query in qualsiasi momento aprendola. Tenere presente che all&#39;apertura di una query esistente, questa viene visualizzata in una visualizzazione semplificata senza la visibilità di **+** pulsanti. Per aggiungere nuovi elementi alla query, selezionare un componente o un operatore nell&#39;area di lavoro per visualizzare i pulsanti **+**.

![Esempio di query](assets/edit-audience.png){zoomable="yes"}

>[!TAB Nuovo generatore di regole]

Puoi modificare la query in qualsiasi momento aprendola e facendo clic sul pulsante **[!UICONTROL Aggiungi condizione]** nell&#39;angolo in alto a sinistra.

![Esempio di query nel nuovo generatore di regole](assets/ruleb-11.png){zoomable="yes"}

>[!ENDTABS]
