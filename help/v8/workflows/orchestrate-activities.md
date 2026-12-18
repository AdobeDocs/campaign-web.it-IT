---
audience: end-user
title: Creare flussi di lavoro con Adobe Campaign Web
description: Scopri come creare flussi di lavoro con Adobe Campaign Web
exl-id: 0c8e2158-518c-4620-9971-00ed2eccdd4f
TQID: 'https://experienceleague.adobe.com/D9lkZe8AvBCas-wt-Fe6GLaAoBR-JJNfAHSrRrpkP-w'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '1862'
ht-degree: 20%
---
# Orchestrare le attività {#orchestrate}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come aggiungere e connettere attività nell&#39;area di lavoro del flusso di lavoro visivo, utilizzare la barra degli strumenti per spostarti e manipolare il diagramma e salvare o eliminare le modifiche per mantenere organizzato il flusso di lavoro.

>[!ENDSHADEBOX]

Dopo aver [creato un flusso di lavoro](create-workflow.md), dal menu del flusso di lavoro o all&#39;interno di una campagna, puoi iniziare a orchestrare le diverse attività che esegue. A questo scopo, viene fornita un’area di lavoro visiva che consente di creare un diagramma del flusso di lavoro. All’interno di questo diagramma, puoi aggiungere varie attività e collegarle in ordine sequenziale. Attorno all’area di lavoro vengono visualizzate barre di scorrimento orizzontali e verticali, che consentono di spostarsi tra flussi di lavoro di grandi dimensioni trascinando direttamente l’area da visualizzare.

## Aggiungere attività {#add}

In questa fase della configurazione, il diagramma viene visualizzato con un’icona di avvio che rappresenta l’inizio del flusso di lavoro. Per aggiungere la prima attività, fare clic sul pulsante **+** connesso all&#39;icona Start.

Viene visualizzato un elenco di attività che possono essere aggiunte al diagramma. Le attività disponibili dipendono dalla posizione all’interno del diagramma del flusso di lavoro. Ad esempio, quando aggiungi la prima attività, puoi avviare il flusso di lavoro eseguendo il targeting di un pubblico, suddividendo il percorso del flusso di lavoro o impostando un&#39;attività **Attendi** per ritardare l&#39;esecuzione del flusso di lavoro. Dopo un&#39;attività di **Generazione pubblico**, puoi perfezionare il target con le attività di targeting, inviare una consegna al pubblico con le attività del canale o organizzare il processo di flusso di lavoro con le attività di controllo del flusso.

![Icona di avvio del flusso di lavoro e opzioni attività](assets/workflow-start.png){zoomable="yes"}

Una volta aggiunta un’attività al diagramma, viene visualizzato un riquadro a destra che consente di configurare l’attività appena aggiunta con impostazioni specifiche. Informazioni dettagliate su come configurare ogni attività sono disponibili in [questa sezione](activities/about-activities.md).

![Pannello di configurazione attività](assets/workflow-configure-activities.png){zoomable="yes"}

Ripeti questo processo per aggiungere tutte le attività necessarie, a seconda delle attività eseguite dal flusso di lavoro. Puoi anche inserire una nuova attività tra due attività. A tale scopo, fare clic sul pulsante **+** sulla transizione tra le attività, selezionare l&#39;attività desiderata e configurarla nel riquadro di destra.

Per rimuovere un&#39;attività, selezionarla nell&#39;area di lavoro e fare clic sull&#39;icona **Elimina** nelle proprietà dell&#39;attività. Per informazioni sulle opzioni disponibili, vedere [Attività di eliminazione e disconnessione](#delete).

>[!TIP]
>
>Puoi personalizzare il nome delle transizioni tra ciascuna attività. A questo scopo, seleziona la transizione e modifica la relativa etichetta nel riquadro a destra.

## Barra degli strumenti {#toolbar}

La barra degli strumenti, situata nell’angolo superiore destro dell’area di lavoro, offre opzioni per manipolare facilmente le attività e navigare all’interno dell’area di lavoro.

* **Modalità di selezione multipla**: Select più attività per eliminarle tutte contemporaneamente o copiarle e incollarle. Consulta [questa sezione](#copy).
* **Aggiungi ramo**: fai clic sul pulsante **+** nella barra degli strumenti per creare un ramo di esecuzione separato nell&#39;area di lavoro. Il risultato equivale a utilizzare un [fork](activities/fork.md) per i percorsi paralleli, ma il diagramma è più chiaro dal punto di vista grafico.
* **Ruota**: cambia l&#39;area di lavoro verticalmente.
* **Adatta allo schermo**: adatta il livello di zoom dell&#39;area di lavoro allo schermo.
* **Zoom indietro** / **Zoom avanti**: Zoom indietro o nell&#39;area di lavoro.
* **Mappa di visualizzazione**: apri uno snapshot dell&#39;area di lavoro che mostra la posizione.

![Opzioni della barra degli strumenti per l&#39;area di lavoro del flusso di lavoro](assets/workflow-toolbar.png){zoomable="yes"}{width="50%"}

## Salva o elimina le modifiche {#save-cancel}

Utilizza il pulsante **[!UICONTROL Salva]**, nella parte superiore dello schermo, per salvare le modifiche apportate al flusso di lavoro.

Non appena apporti una modifica, diventa disponibile anche un pulsante **[!UICONTROL Annulla]** accanto a **[!UICONTROL Salva]**. Fai clic su di esso per eliminare tutte le modifiche non salvate e ripristinare il flusso di lavoro all’ultima versione salvata. Poiché questa azione non può essere annullata, viene visualizzato un messaggio di conferma prima che le modifiche vengano eliminate.

## Gestire le attività {#manage}

Quando si aggiungono attività, nel riquadro delle proprietà sono disponibili pulsanti di azione che consentono di eseguire più operazioni.

![Pulsanti azione attività](assets/activity-action.png){zoomable="yes"}

Puoi eseguire le seguenti azioni:

* **Elimina** l’attività dall’area di lavoro. Consulta [questa sezione](#delete-activity).
* **Disabilita/Abilita** l’attività. Durante l’esecuzione del flusso di lavoro, le attività disabilitate e le attività seguenti sullo stesso percorso non vengono eseguite e il flusso di lavoro si interrompe.
* **Pausa/Riprendi** l’attività. Durante l’esecuzione, il flusso di lavoro viene messo in pausa in corrispondenza dell’attività in pausa. L&#39;attività corrispondente, così come tutte quelle che la seguono nello stesso percorso, non vengono eseguite.
* **Copia** l’attività. Consulta [questa sezione](#copy).
* **Sposta** un&#39;attività e tutti i relativi nodi figlio in un&#39;altra transizione. Consulta [questa sezione](#move).
* Accedi alle **opzioni di esecuzione** dell&#39;attività.
* Accedi a **Registri e attività**.

>[!NOTE]
>
>Un’attività disabilitata non produce dati, pertanto non puoi avviare il flusso di lavoro se un’attività abilitata necessita di tali dati, anche con altre attività intermedie. Per interrompere il flusso di lavoro in un’attività, sospendi l’attività.

Diverse attività di **targeting**, ad esempio **Combina** o **Deduplicazione**, ti consentono di elaborare il gruppo rimanente e di includerlo in un&#39;ulteriore transizione in uscita. Ad esempio, se utilizzi un&#39;attività **Split**, il complemento è costituito dal gruppo che non corrisponde a nessuno dei sottoinsiemi definiti in precedenza. Per utilizzare questa funzionalità, attivare l&#39;opzione **Genera complemento**.

![Dividi attività con opzione complemento](assets/workflow-split-complement.png)

## Spostare o copiare attività {#move-copy}

### Attività di copia e incolla {#copy}

Puoi copiare le attività del flusso di lavoro e incollarle in qualsiasi flusso di lavoro. Il flusso di lavoro di destinazione può trovarsi in una scheda del browser diversa.

Per copiare le attività, puoi scegliere tra due opzioni:

* Copia un’attività utilizzando il pulsante di azione.

  ![Copia pulsante attività singola](assets/workflow-copy.png){zoomable="yes"}{width="70%"}

* Copia più attività utilizzando il pulsante della barra degli strumenti.

  ![Pulsante Copia più attività](assets/workflow-copy-2.png){zoomable="yes"}{width="70%"}

Per incollare le attività copiate, fare clic sul pulsante **+** su una transizione e selezionare &quot;Incolla attività X&quot;.

![Opzione Incolla attività copiate](assets/workflow-copy-3.png){zoomable="yes"}{width="50%"}

### Spostare le attività e i relativi nodi figlio {#move}

Journey Optimizer consente di spostare un’attività, insieme all’intero contenuto dei relativi nodi secondari (incluse tutte le transizioni e le attività al suo interno), alla fine di un’altra transizione all’interno dello stesso flusso di lavoro.

Questo processo disconnette l’attività e tutto ciò che si trova nella sua transizione in uscita dalla posizione iniziale, spostandola nella nuova transizione di destinazione.

Per spostare un’attività:

1. Select l’attività da spostare.
1. Nel riquadro delle proprietà dell&#39;attività fare clic sul pulsante **Sposta**.
1. Select la transizione in cui desideri inserire l’attività e la relativa transizione in uscita, quindi conferma.

![Sposta attività e nodi figlio](assets/activity-move.png)

## Eliminare e disconnettere le attività {#delete}

### Eliminare un’attività {#delete-activity}

Per eliminare un&#39;attività, selezionala nell&#39;area di lavoro e fai clic sull&#39;icona **Elimina** nelle proprietà dell&#39;attività. Viene visualizzata una finestra di dialogo di conferma.

* Se l’attività non è connessa ad altre attività, conferma l’eliminazione.

  ![Elimina attività semplice](assets/workflow-delete.png)

* Se l’attività è connessa a una o più attività successive, scegli come gestirle:

  ![Elimina attività più](assets/workflow-delete2.png)

  * **Elimina tutte le attività successive**: rimuove l&#39;attività e tutte le attività che la seguono nello stesso percorso.
  * **Elimina solo questa attività**: rimuove solo l&#39;attività selezionata e riconnette il percorso rimanente. Questa opzione è disponibile solo quando l’attività ha un singolo successore.
  * **Elimina e crea un nuovo ramo**: rimuove l&#39;attività selezionata ma mantiene le attività successive, spostandole in un nuovo ramo separato.

Fai clic su **Elimina** per confermare la scelta oppure su **Annulla** per chiudere la finestra di dialogo senza eliminare nulla.

### Disconnettere una transizione {#disconnect-transition}

Puoi disconnettere due attività senza eliminarle una. Le attività posizionate dopo la transizione disconnessa non vengono eliminate: vengono spostate in un nuovo ramo separato del flusso di lavoro.

Questo consente di riorganizzare un diagramma del flusso di lavoro, ad esempio per mettere temporaneamente da parte un gruppo di attività che desideri conservare, senza doverle eliminare e ricreare.

Puoi eseguire questa operazione su una singola transizione:

1. Selezionare la transizione da disconnettere.

1. Fai clic sull&#39;icona **Disconnetti** nelle proprietà della transizione.

   ![Icona Disconnetti nel riquadro proprietà transizione](assets/workflow-transition.png)

   Questa icona è disponibile solo quando la transizione porta a un’attività a valle. Viene visualizzata una finestra di dialogo di conferma.

1. Fai clic su **Disconnetti** per confermare o su **Annulla** per chiudere la finestra di dialogo senza disconnettere nulla.

   ![Finestra di dialogo di conferma della disconnessione](assets/workflow-transition2.png)

Se l&#39;attività di origine ha più transizioni in uscita (ad esempio, un&#39;attività **Dividi** con diversi rami di risultati o un&#39;attività **Dividi**), puoi rimuoverne una sola dal riquadro delle proprietà dell&#39;attività:

1. Seleziona l&#39;attività, quindi individua la transizione da rimuovere nella sezione **Segmento**.

1. Fai clic sull’icona del cestino accanto a tale transizione. Viene visualizzata una finestra di dialogo di conferma.

   ![Icona Cestino accanto al risultato di un segmento](assets/workflow-transition3.png)

1. Fai clic su **Rimuovi** per confermare o su **Annulla** per chiudere la finestra di dialogo senza rimuovere nulla.

   ![Finestra di dialogo di conferma rimozione transizione](assets/workflow-transition4.png)

## Execution options {#execution}

Tutte le attività ti consentono di gestire le relative opzioni di esecuzione. Selezionare un&#39;attività e fare clic sul pulsante **Opzioni di esecuzione**. Questo consente di definire la modalità di esecuzione dell’attività e il comportamento in caso di errori.

![Pannello delle opzioni di esecuzione](assets/workflow-execution-options.png){zoomable="yes"}{width="70%"}

### Proprietà {#properties}

>[!CONTEXTUALHELP]
>id="acw_workflow_activity_execution_options_properties"
>title="Proprietà attività"
>abstract="Questa sezione consente di configurare le impostazioni di esecuzione per un’attività, tra cui l’azione da eseguire, la durata massima, il fuso orario, l’affinità tra computer e il comportamento asincrono."

Il campo **Esecuzione** consente di definire l&#39;azione da eseguire all&#39;avvio dell&#39;attività.

Il campo **Durata massima esecuzione** consente di specificare una durata, ad esempio &quot;30s&quot; o &quot;1h&quot;. Se l’attività non viene completata dopo la durata specificata, viene attivato un avviso. Questo non ha alcun impatto sul funzionamento del flusso di lavoro.

Il campo **Fuso orario** consente di selezionare il fuso orario dell&#39;attività. Adobe Campaign gestisce le differenze di tempo tra più paesi nella stessa istanza. L’impostazione applicata viene configurata al momento della creazione dell’istanza.

Il campo **Affinità** consente di forzare l&#39;esecuzione di un flusso di lavoro o di un&#39;attività del flusso di lavoro in un computer specifico. A questo scopo, specifica una o più affinità per il flusso di lavoro o l’attività in questione.

Il campo **Comportamento** consente di definire la procedura da seguire se vengono utilizzate attività asincrone.

### Gestione degli errori {#execution-options}

>[!CONTEXTUALHELP]
>id="acw_workflow_activity_execution_options_error"
>title="Script di inizializzazione"
>abstract="Questa sezione consente di definire cosa accade se un’attività non riesce. Puoi scegliere azioni quali l’arresto del flusso di lavoro, il passaggio all’attività successiva o l’attivazione di un processo personalizzato di gestione degli errori."

Il campo **In caso di errore** consente di specificare l&#39;azione da eseguire se l&#39;attività rileva un errore. Consulta questa [sezione](workflow-settings.md#error-settings).

### Script di inizializzazione {#initialization-options}

>[!CONTEXTUALHELP]
>id="acw_workflow_activity_execution_options_initialization"
>title="Script di inizializzazione"
>abstract="Questa sezione ti consente di aggiungere JavaScript che viene eseguito all’avvio dell’attività. Utilizzala per inizializzare le variabili, impostare parametri o preparare dati specifici per l’esecuzione di tale attività."

Lo script di inizializzazione **&#x200B;**&#x200B;consente di inizializzare le variabili o modificare le proprietà dell&#39;attività. Fare clic sul pulsante **Modifica codice** e digitare il frammento di codice da eseguire. Lo script viene chiamato durante l’esecuzione dell’attività. Consulta la sezione relativa a [variabili evento](../workflows/event-variables.md).

## Esempio {#example}

Di seguito è riportato un esempio di flusso di lavoro progettato per inviare un’e-mail ai clienti (diversi da clienti VIP) che hanno un’email e sono interessati alle macchine da caffè.

![Diagramma di esempio del flusso di lavoro](assets/workflow-example.png){zoomable="yes"}

A questo scopo, sono state aggiunte le seguenti attività:

* Un&#39;attività **[!UICONTROL Fork]** che divide il flusso di lavoro in tre percorsi (uno per ogni set di clienti),
* Attività **[!UICONTROL Creazione del pubblico]** per eseguire il targeting dei tre set clienti:
  * Clienti con un’e-mail,
  * Clienti appartenenti al pubblico preesistente &quot;Interessed in Coffee Machine(s)&quot;,
  * Clienti appartenenti al pubblico &quot;VIP to reward&quot; preesistente.
* Un’attività **[!UICONTROL Combina]** che raggruppa i clienti con un’e-mail e quelli interessati alle macchine da caffè,
* Un’attività **[!UICONTROL Combina]** che esclude clienti VIP,
* Un’attività **[!UICONTROL Consegna e-mail]** che invia un’e-mail ai clienti risultanti.

Dopo aver completato il flusso di lavoro, aggiungi un&#39;attività **[!UICONTROL Fine]** alla fine del diagramma. Questa attività contrassegna visivamente la fine di un flusso di lavoro e non ha alcun impatto funzionale.

Dopo aver progettato correttamente il diagramma del flusso di lavoro, eseguilo e tieni traccia dell’avanzamento delle varie attività. [Scopri come avviare un flusso di lavoro e monitorarne l&#39;esecuzione](start-monitor-workflows.md).