---
title: Utilizzare i codici JavaScript
description: Scopri come utilizzare i codici JavaScript.
exl-id: 4f3b7fce-0373-4db1-8239-64b1bda0f14c
TQID: 'https://experienceleague.adobe.com/MEB6-W3pMbt97vozcG7sKjyFLHzLqTs3D0B9JjU44hw'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '570'
ht-degree: 12%
---
# Utilizzare i codici JavaScript {#javascript-codes}

>[!CONTEXTUALHELP]
>id="acw_javascript_codes_list"
>title="Codici JavaScript"
>abstract="I codici JavaScript sono funzioni riutilizzabili che possono essere adoperate in tutti i flussi di lavoro, in modo simile a una libreria. Da questo elenco puoi creare, modificare, duplicare o eliminare un codice JavaScript."

>[!CONTEXTUALHELP]
>id="acw_javascript_codes_create"
>title="Creare codice JavaScript"
>abstract="Definisci uno spazio dei nomi, un nome e un’etichetta per il codice JavaScript, quindi scrivine il contenuto utilizzando le funzioni predefinite disponibili per le condizioni e la formattazione della data. Una volta creati, lo spazio dei nomi e il nome non possono essere modificati."

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come utilizzare i codici JavaScript come funzioni riutilizzabili, creare un codice con il relativo spazio dei nomi e contenuto e caricare librerie e funzioni di riferimento nei flussi di lavoro, in modo da poter riutilizzare la logica tra i flussi di lavoro.

>[!ENDSHADEBOX]

## Informazioni sui codici JavaScript {#about}

I codici JavaScript ti consentono di creare funzioni riutilizzabili che possono essere utilizzate in tutti i flussi di lavoro, in modo simile a una libreria. Queste funzioni sono memorizzate nel menu **[!UICONTROL Amministrazione]** > **[!UICONTROL Codici JavaScript]** nel riquadro di navigazione a sinistra.

![Interfaccia elenco codici JavaScript con le opzioni disponibili](assets/javascript-list.png)

Nell&#39;elenco Codici di JavaScript è possibile:

* **Duplicare o eliminare un codice**: fare clic sul pulsante con i puntini di sospensione e selezionare l&#39;azione desiderata.
* **Modifica un codice**: fai clic sul nome di un codice per aprirne le proprietà, apportare le modifiche e salvare.
* **Crea un nuovo codice JavaScript**: fare clic sul pulsante **[!UICONTROL Crea codice JavaScript]**.

>[!NOTE]
>
>Sebbene la posizione del menu dei codici di JavaScript differisca tra la console di Adobe Campaign e l’interfaccia utente Web, l’elenco è identico e funziona come un mirror.

## Creare un codice JavaScript {#create}

Per creare un codice JavaScript, effettua le seguenti operazioni:

1. Passare al menu **[!UICONTROL Codici JavaScript]** e fare clic sul pulsante **[!UICONTROL Crea codice JavaScript]**.

1. Definisci le proprietà del codice:

   * **[!UICONTROL Spazio dei nomi]**: specifica lo spazio dei nomi relativo alle risorse personalizzate. Per impostazione predefinita, lo spazio dei nomi è &quot;cus&quot;, ma può variare a seconda dell’implementazione.
   * **[!UICONTROL Nome]**: identificatore univoco utilizzato per fare riferimento al codice.
   * **[!UICONTROL Etichetta]**: etichetta descrittiva visualizzata nell&#39;elenco dei codici di JavaScript.

   ![Interfaccia di creazione codice JavaScript con spazio dei nomi, nome ed etichetta dei campi](assets/javascript-create.png)

   >[!NOTE]
   >
   >Una volta creati, i campi **[!UICONTROL Spazio dei nomi]** e **[!UICONTROL Nome]** non possono essere modificati. Per apportare modifiche, duplica il codice e aggiornalo in base alle esigenze.
   >
   >Nella console Campaign, il nome del codice JavaScript viene visualizzato come una concatenazione di questi due campi.

1. Fai clic sul pulsante **[!UICONTROL Crea codice]** per definire il codice JavaScript. Il riquadro a sinistra include due menu che consentono di utilizzare funzioni predefinite relative alle condizioni e alla formattazione della data.

   ![Interfaccia dell&#39;editor di codice JavaScript con funzioni predefinite](assets/javascript-code.png)

1. Fai clic su **[!UICONTROL Conferma]** per salvare il codice.

1. Quando il codice JavaScript è pronto, fai clic su **[!UICONTROL Crea]**. Il codice JavaScript è ora disponibile per l’utilizzo in tutti i flussi di lavoro.

## Utilizzare un codice JavaScript da un flusso di lavoro {#workflow}

### Caricare librerie di codice di JavaScript {#library}

Puoi fare riferimento ai codici JavaScript nei flussi di lavoro per evitare di riscrivere il codice per attività ripetitive. Per utilizzare questi codici, carica la libreria corrispondente nello script di inizializzazione del flusso di lavoro. Ciò ti consente di caricare tutte le librerie contenenti le funzioni che desideri utilizzare nel flusso di lavoro una sola volta.

Per caricare una libreria, effettua le seguenti operazioni:

1. Apri un flusso di lavoro e fai clic sul pulsante **[!UICONTROL Impostazioni]**.
1. Passare alla sezione **[!UICONTROL Script di inizializzazione]** e fare clic su **[!UICONTROL Crea codice]**.

   ![L&#39;interfaccia dello script di inizializzazione del flusso di lavoro mostra l&#39;opzione di creazione del codice](assets/javascript-initialization.png)

1. Utilizza la sintassi seguente nel codice per caricare una libreria:

   ```
   loadLibrary("/<namespace>/<name>")
   ```

   * Sostituisci `<namespace>` con lo spazio dei nomi specificato durante la creazione del codice JavaScript.
   * Sostituisci `<name>` con il nome del codice JavaScript.

1. Fai clic su **[!UICONTROL Conferma]** e salva le impostazioni.

### Funzioni di riferimento nei flussi di lavoro {#reference}

Una volta caricata la libreria JavaScript, puoi fare riferimento alle funzioni definite nel codice JavaScript direttamente all&#39;interno del flusso di lavoro, in genere utilizzando un&#39;attività **[!UICONTROL Codice JavaScript]**.

![Interfaccia del flusso di lavoro che mostra l&#39;utilizzo delle funzioni di JavaScript](assets/javascript-function.png)