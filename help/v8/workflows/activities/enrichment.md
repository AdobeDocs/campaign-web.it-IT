---
audience: end-user
title: Utilizzare l’attività Arricchimento nei flussi di lavoro
description: Scopri come utilizzare l’attività Arricchimento nei flussi di lavoro
exl-id: 02f30090-231f-4880-8cf7-77d57751e824
TQID: 'https://experienceleague.adobe.com/yYV7iC9u6wWwpJMEUUlwGRAPsuDiZkPvLD-cmw4IPf4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '2770'
ht-degree: 27%
---
# Arricchimento {#enrichment}

>[!CONTEXTUALHELP]
>id="acw_homepage_welcome_rn3"
>title="Arricchimento da database esterno"
>abstract="Ora puoi arricchire i dati da un database esterno nell’attività Arricchimento o Crea pubblico."
>additional-url="https://experienceleague.adobe.com/docs/campaign-web/v8/release-notes/release-notes.html?lang=it" text="Consulta le note sulla versione"

>[!CONTEXTUALHELP]
>id="acw_orchestration_enrichment"
>title="Attività Arricchimento"
>abstract="L’attività di **Arricchimento** consente di migliorare i dati mirati con informazioni aggiuntive provenienti dal database. Viene comunemente utilizzata in un flusso di lavoro dopo le attività di segmentazione."

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come aggiungere un&#39;attività di arricchimento, creare collegamenti tra tabelle di lavoro e record di database e incorporare campi di database esterni, in modo da migliorare le popolazioni mirate con informazioni aggiuntive per la segmentazione e la personalizzazione.

>[!ENDSHADEBOX]

L’attività **Arricchimento** è un’attività di **targeting**. Migliora i dati di destinazione con informazioni aggiuntive provenienti dal database. Viene comunemente utilizzata in un flusso di lavoro dopo le attività di segmentazione.

>[!NOTE]
>
>L&#39;attività **Genera pubblico** (tipo di query) supporta anche **dati di arricchimento**. Vedi [Ulteriori informazioni](build-audience.md#build-audience-configuration).

I dati di arricchimento possono provenire da:

* **La stessa tabella di lavoro** di quella di destinazione nel flusso di lavoro:
  * Esegui il targeting di un gruppo di clienti e aggiungi il campo &quot;Data di nascita&quot; alla tabella di lavoro corrente.

* **Altra tabella di lavoro**:
  * Eseguire il targeting di un gruppo di clienti e aggiungere i campi &quot;Importo&quot; e &quot;Tipo di prodotto&quot; dalla tabella &quot;Acquisto&quot;.

* **Un database esterno**: aggiungere campi da una tabella memorizzata in un database esterno. [Ulteriori informazioni](#external-data).

Una volta aggiunti al flusso di lavoro, i dati di arricchimento possono essere utilizzati nelle attività successive per segmentare i clienti in gruppi distinti in base a comportamenti, preferenze e esigenze. Può essere utilizzato anche per creare messaggi di marketing personalizzati e campagne che risuonano con il pubblico di destinazione.

Ad esempio, puoi aggiungere alla tabella del flusso di lavoro informazioni relative agli acquisti dei clienti e utilizzare questi dati per personalizzare le e-mail con il loro ultimo acquisto o l’importo speso per tali acquisti.

## Aggiungere un’attività Arricchimento {#enrichment-configuration}

Per configurare l’attività **Arricchimento** segui questi passaggi:

1. Aggiungi attività come **Crea pubblico** e **Combina**.
1. Aggiungi un’attività **Arricchimento**.
1. Se nel flusso di lavoro sono configurate più transizioni, utilizza il campo **[!UICONTROL Set principale]** per definire quale transizione deve essere utilizzata come set principale per l&#39;arricchimento.

## Aggiungi dati di arricchimento {#enrichment-add}

>[!CONTEXTUALHELP]
>id="acw_targetdata_personalization_enrichmentdata"
>title="Dati di arricchimento"
>abstract="Seleziona i dati da utilizzare per arricchire il flusso di lavoro. Puoi selezionare due tipi di dati di arricchimento: un attributo di arricchimento singolo dalla dimensione target oppure un collegamento raccolta, che è un collegamento con cardinalità 1-N tra le tabelle."

>[!CONTEXTUALHELP]
>id="acw_orchestration_enrichment_data"
>title="Attività Arricchimento"
>abstract="Una volta aggiunti al flusso di lavoro, i dati di arricchimento possono essere utilizzati nelle attività successive per segmentare la clientela in gruppi distinti in base a comportamenti, preferenze ed esigenze, o per creare messaggi e campagne di marketing personalizzati in grado suscitare interesse nel pubblico target."

La sezione **Dati di arricchimento** è disponibile nelle attività **Arricchimento** e **Genera pubblico** (tipo di query). Consente di migliorare i dati mirati con informazioni aggiuntive provenienti dal database, ad esempio riferimenti di contratto o abbonamenti a newsletter. I dati vengono memorizzati con il pubblico nella **tabella di lavoro** del flusso di lavoro e sono disponibili per le attività successive. Puoi aggiungere attributi di arricchimento singoli, collegamenti di raccolte o espressioni e accedere a opzioni avanzate.

Fare clic su **Aggiungi dati di arricchimento** e selezionare l&#39;attributo da utilizzare per l&#39;arricchimento. [Scopri come selezionare gli attributi e aggiungerli ai preferiti](../../get-started/attributes.md).

Puoi selezionare due tipi di dati di arricchimento: un singolo attributo di arricchimento dalla dimensione di destinazione o un collegamento di raccolta. Ogni tipo è descritto negli esempi seguenti:

* [Attributo di arricchimento singolo](#single-attribute)
* [Collegamento di raccolta](#collection-link)

>[!NOTE]
>
>Il pulsante **Modifica espressione** nella schermata di selezione degli attributi consente di creare espressioni avanzate per selezionare l&#39;attributo. [Scopri come utilizzare l&#39;editor espressioni](../../query/expression-editor.md).

![Schermata che mostra la schermata di selezione dei dati di arricchimento](../assets/workflow-enrichment1.png)

Dopo aver aggiunto almeno un attributo di arricchimento, fare clic su **[!UICONTROL Parametri avanzati]** per configurare la modalità di creazione dei dati di arricchimento, inclusi raggruppamento, deduplicazione, gestione della chiave primaria e dati evento in entrata. Queste opzioni rispecchiano la console client e sono destinate a scenari di flusso di lavoro avanzati.

![Schermata che mostra i parametri avanzati di arricchimento](../assets/workflow-query-advanced-parameters.png)

>[!NOTE]
>
>Le opzioni disponibili sono diverse tra le attività **Genera pubblico** e **Arricchisci**.

Per ogni attività sono disponibili le seguenti opzioni:

+++ Genera attività pubblico (tipo di query)

* **[!UICONTROL Mantieni tutti i dati aggiuntivi dal set principale]**: mantiene colonne aggiuntive dal set principale in entrata nella transizione di output.
* **[!UICONTROL Raggruppa i dati per elemento dimensione di destinazione]**: raggruppa il risultato in modo che ogni record di destinazione venga visualizzato una sola volta.
* **[!UICONTROL Rimuovi righe duplicate (DISTINCT)]**: rimuove le righe duplicate dal set di risultati.
* **[!UICONTROL Disattiva l&#39;aggiunta automatica delle chiavi primarie della dimensione di targeting]**: impedisce all&#39;attività di aggiungere automaticamente al risultato le chiavi primarie della dimensione di targeting.
* **[!UICONTROL Disabilita il filtro automatico di 0 record ID]**: mantiene i record il cui valore di identificatore è 0 invece di filtrarli automaticamente.
* **[!UICONTROL Utilizza dati evento in entrata]**: utilizza i dati della transizione in entrata come input di lavoro dell&#39;attività.

+++

+++ Attività Arricchimento

* **[!UICONTROL Raggruppa i dati per elemento dimensione di destinazione]**: raggruppa il risultato in modo che ogni record di destinazione venga visualizzato una sola volta.
* **[!UICONTROL Rimuovi righe duplicate (DISTINCT)]**: rimuove le righe duplicate dal set di risultati.
* **[!UICONTROL Disabilita il filtro automatico di 0 record ID]**: mantiene i record il cui valore di identificatore è 0 invece di filtrarli automaticamente.
* **[!UICONTROL Aggiungi un identificatore per ogni riga del risultato]**: aggiunge un identificatore univoco a ogni riga di output.

+++

## Creare collegamenti tra tabelle {#create-links}

>[!CONTEXTUALHELP]
>id="acw_orchestration_enrichment_simplejoin"
>title="Definizione dei collegamenti"
>abstract="Crea un collegamento tra i dati della tabella di lavoro e il database di Adobe Campaign. Ad esempio, se carichi i dati da un file che contiene il numero di account, il paese e l’e-mail dei destinatari, puoi creare un collegamento alla tabella del paese per aggiornare queste informazioni nei rispettivi profili."

La sezione **[!UICONTROL Definizione collegamento]** consente di creare un collegamento tra i dati della tabella di lavoro e il database di Adobe Campaign. Ad esempio, se carichi i dati da un file che contiene il numero di account, il paese e l’e-mail dei destinatari, puoi creare un collegamento alla tabella del paese per aggiornare queste informazioni nei rispettivi profili.

Sono disponibili diversi tipi di collegamenti:

* Collegamento semplice con cardinalità **[!UICONTROL 1]**: ogni record del set principale è associato a un solo record dei dati collegati.
* Collegamento semplice **[!UICONTROL 0 o 1 cardinalità]**: ogni record del set principale è associato a 0 o 1 record dei dati collegati, ma non a più di uno.
* **[!UICONTROL N collegamento raccolta cardinalità]**: ogni record del set principale è associato a 0, 1 o più record (N) dei dati collegati.

Per creare un collegamento, effettua le seguenti operazioni:

1. Nella sezione **[!UICONTROL Definizione collegamento]**, fare clic sul pulsante **[!UICONTROL Aggiungi collegamento]**.

   ![Schermata che mostra la sezione di definizione del collegamento](../assets/workflow-enrichment-link.png)

1. Nell&#39;elenco a discesa **Tipo di relazione**, scegliere il tipo di collegamento che si desidera creare.

1. Identifica la destinazione a cui vuoi collegare il set principale:

   * Per collegare una tabella esistente nel database, scegliere **[!UICONTROL Schema del database]** e selezionare la tabella desiderata dal campo **[!UICONTROL Schema di destinazione]**.
   * Per collegare i dati della transizione di input, scegliere **Schema temporaneo** e selezionare la transizione di cui si desidera utilizzare i dati.

1. Definisci i criteri di riconciliazione per far corrispondere i dati del set principale con lo schema collegato. Sono disponibili due tipi di join:

   * **Unione semplice**: Select un attributo specifico per far corrispondere i dati dei due schemi. Fai clic su **Aggiungi join** e seleziona gli attributi **Source** e **Destination** da utilizzare come criteri di riconciliazione.
   * **Advanced join**: crea un join utilizzando condizioni avanzate. Fai clic su **Aggiungi join** e sul pulsante **Crea condizione** per aprire Query Modeler.

Un esempio di flusso di lavoro che utilizza i collegamenti è disponibile nella sezione [Esempi](#link-example).

## Arricchire con i dati del database esterno {#external-data}

Le attività **Enrichment** e **Build audience** (tipo di query) consentono di aggiungere campi da una tabella archiviata in un database esterno, utilizzando un account esterno **[!UICONTROL Federated Data Access (FDA)]**. [Scopri come configurare un account esterno](../../administration/create-external-account.md).

>[!NOTE]
>
>Per la riconciliazione dei campi del database esterno è disponibile solo un join semplice. Le condizioni di unione avanzate non sono supportate per questo tipo di arricchimento.

Per aggiungere campi di database esterni, eseguire la procedura seguente:

1. Nella sezione **[!UICONTROL Dati di arricchimento]** del riquadro attività fare clic su **[!UICONTROL Aggiungi campo database esterno]**.
1. Select l’account esterno FDA da utilizzare, quindi sfoglia o immetti il nome della tabella che desideri utilizzare.
1. Select le colonne necessarie e fare clic su **Aggiungi**.

   ![Schermata che mostra il pulsante del database esterno](../assets/workflow-enrichment8.png)

1. Nella sezione **[!UICONTROL Criteri di riconciliazione]**, definisci l&#39;attributo **[!UICONTROL Source]** e la colonna esterna **[!UICONTROL Destination]** per riconciliare i dati. È possibile aggiungere più join facendo clic su **[!UICONTROL Aggiungi join]**.

1. Nell&#39;elenco a discesa **[!UICONTROL Dati raccolti]**, scegliere la modalità di raccolta delle righe corrispondenti:

   * **[!UICONTROL Raccogli tutte le righe]**: recupera ogni riga corrispondente.
   * **[!UICONTROL Limita il numero di righe]**: recupera fino a un numero di righe definito. Attiva **[!UICONTROL Abilita ordinamento]** per definire l&#39;ordine utilizzato per decidere quali righe mantenere.
   * **[!UICONTROL Riga singola (esperto)]**: ottimizza la query presupponendo una corrispondenza di riga singola. Se questo presupposto non è corretto, il risultato potrebbe essere errato (dati mancanti o duplicati).
   * **[!UICONTROL Righe aggregate]**: utilizzare questa opzione quando le colonne raccolte contengono già valori aggregati, ad esempio un conteggio o una media.
   * **[!UICONTROL Unisci]**: unisce le righe corrispondenti in un singolo risultato.

   >[!NOTE]
   >
   >Per le opzioni **[!UICONTROL Limita il numero di righe]** e **[!UICONTROL Unisci]**, puoi attivare **[!UICONTROL Abilita ordinamento]** per definire l&#39;ordine utilizzato per decidere quali righe mantenere o definire l&#39;ordine di unione.

1. Facoltativamente, fare clic su **[!UICONTROL Crea filtro]** per filtrare i dati esterni tramite Query Modeler. [Scopri come utilizzare Query Modeler](../../query/query-modeler-overview.md).

   ![Schermata che mostra la configurazione del database esterno](../assets/workflow-enrichment8.png)

I campi aggiunti vengono etichettati utilizzando il nome dell’attività e il nome della tabella.

## Riconciliazione dei dati {#reconciliation}

>[!CONTEXTUALHELP]
>id="acw_orchestration_enrichment_reconciliation"
>title="Riconciliazione"
>abstract="L’attività di **arricchimento** del flusso di lavoro può ora essere utilizzata per riconciliare i dati dallo schema del database di Campaign con i dati di un altro schema o con i dati provenienti da uno schema temporaneo, ad esempio i dati caricati tramite un’attività Carica file. Questo tipo di collegamento definisce una riconciliazione verso un record univoco. Adobe Campaign crea un collegamento a una tabella di destinazione aggiungendo una chiave esterna per la memorizzazione di un riferimento al record univoco."

L’attività di **arricchimento** del flusso di lavoro può ora essere utilizzata per riconciliare i dati dallo schema del database di Campaign con i dati di un altro schema o con i dati provenienti da uno schema temporaneo, ad esempio i dati caricati tramite un’attività Carica file. Questo tipo di collegamento definisce una riconciliazione verso un record univoco. Adobe Campaign crea un collegamento a una tabella di destinazione aggiungendo una chiave esterna per la memorizzazione di un riferimento al record univoco.

Ad esempio, puoi utilizzare questa opzione per riconciliare il paese di un profilo, specificato in un file caricato, con uno dei paesi disponibili nella tabella dedicata del database di Campaign.

Segui i passaggi per configurare un&#39;attività **Enrichment** con un collegamento di riconciliazione:

1. Fai clic sul pulsante **Aggiungi collegamento** nella sezione **Riconciliazione**.
1. Identifica i dati con cui desideri creare un collegamento di riconciliazione.

   * Per creare un collegamento di riconciliazione con i dati del database Campaign, selezionare **Schema del database** e scegliere lo schema in cui è memorizzata la destinazione.
   * Per creare un collegamento di riconciliazione con i dati provenienti dalla transizione di input, selezionare **Schema temporaneo** e scegliere la transizione del flusso di lavoro in cui vengono memorizzati i dati di destinazione.

1. I campi **Etichetta** e **Nome** vengono compilati automaticamente in base allo schema di destinazione selezionato. Se necessario, è possibile modificarne i valori.

1. Nella sezione **Criteri di riconciliazione** specificare la modalità di riconciliazione dei dati delle tabelle di origine e di destinazione:

   * **Unione semplice**: riconciliare un campo specifico della tabella di origine con un altro campo della tabella di destinazione. A tale scopo, fare clic sul pulsante **Aggiungi join** e specificare i campi **Source** e **Destination** da utilizzare per la riconciliazione.

     >[!NOTE]
     >
     >È possibile utilizzare uno o più criteri di **Unione semplice**, nel qual caso devono essere tutti verificati in modo che i dati possano essere collegati tra loro.

   * **Unione avanzata**: utilizza il modellatore di query per configurare i criteri di riconciliazione. A questo scopo, fai clic sul pulsante **Crea condizione**, quindi definisci i criteri di riconciliazione creando la tua regola utilizzando le operazioni AND e OR.

L&#39;esempio seguente mostra un flusso di lavoro configurato per creare un collegamento tra la tabella dei destinatari del database di Adobe Campaign e una tabella temporanea generata da un&#39;attività **Load file**. In questo esempio, l’attività Enrichment esegue la riconciliazione di entrambe le tabelle utilizzando l’indirizzo e-mail come criterio di riconciliazione.

![](../assets/enrichment-reconciliation.png)

## Aggiungere offerte {#add-offers}

>[!CONTEXTUALHELP]
>id="acw_orchestration_enrichment_offer_proposition"
>title="Proposta di offerta"
>abstract="L’attività Arricchimento ti consente di aggiungere offerte per ciascun profilo."

L&#39;attività **[!UICONTROL Enrichment]** ti consente di aggiungere offerte per ciascun profilo.

A tale scopo, segui la procedura per configurare un&#39;attività **[!UICONTROL Enrichment]** con un&#39;offerta:

1. Nell&#39;attività **[!UICONTROL Enrichment]**, nella sezione **[!UICONTROL Proposta di offerte]**, fare clic sul pulsante **[!UICONTROL Aggiungi offerta]**

   ![](../assets/enrichment-addoffer.png)

1. Sono disponibili due opzioni per la selezione dell’offerta:

   * **[!UICONTROL Cerca l&#39;offerta migliore nella categoria]**: seleziona questa opzione e specifica i parametri di chiamata del motore di offerta (spazio dell&#39;offerta, categoria o temi, data di contatto, numero di offerte da mantenere). Il motore calcolerà le offerte migliori da aggiungere in base a questi parametri. È consigliabile completare il campo Categoria o Tema, anziché entrambi contemporaneamente.

     ![](../assets/enrichment-bestoffer.png)

   * **[!UICONTROL Offerta predefinita]**: seleziona questa opzione e specifica uno spazio dell&#39;offerta, un&#39;offerta specifica e una data di contatto per configurare direttamente l&#39;offerta da aggiungere senza chiamare il motore delle offerte.

     ![](../assets/enrichment-predefinedoffer.png)

1. Dopo aver selezionato l&#39;offerta, fai clic sul pulsante **[!UICONTROL Conferma]**.

Ora puoi utilizzare l’offerta nell’attività di consegna.

### Utilizzo delle offerte dall’attività Enrichment

All’interno di un flusso di lavoro, se desideri utilizzare le offerte che ottieni da un’attività di arricchimento nella consegna, segui i passaggi seguenti:

1. Apri l’attività di consegna e vai nell’edizione dei contenuti. Fai clic sul pulsante **[!UICONTROL Impostazioni offerte]** e seleziona nell&#39;elenco a discesa lo spazio **[!UICONTROL Offerte]** corrispondente alla tua offerta.
Se si desidera visualizzare solo le offerte dell&#39;attività di arricchimento, impostare il numero di **[!UICONTROL proposte]** su 0 e salvare le modifiche.

   ![](../assets/offers-settings.png)

1. Nella finestra di progettazione e-mail, quando si aggiunge una personalizzazione con offerte, fare clic sull&#39;icona **[!UICONTROL Proposte]** per visualizzare le offerte ottenute dall&#39;attività **[!UICONTROL Arricchimento]**. Apri l’offerta da scegliere facendo clic su di essa.

   ![](../assets/offers-propositions.png)

   Accedi a **[!UICONTROL Funzioni di rendering]** e scegli **[!UICONTROL Rendering HTML]** o **[!UICONTROL Rendering testo]** in base alle tue esigenze.

   ![](../assets/offers-rendering.png)

>[!NOTE]
>
>Se scegli di avere più di un&#39;offerta nell&#39;attività **[!UICONTROL Arricchimento]** all&#39;opzione **[!UICONTROL Numero di offerte da mantenere]**, tutte le offerte vengono visualizzate quando si fa clic sull&#39;icona **[!UICONTROL Proposte]**.

## Esempi {#example}

### Attributo di arricchimento singolo {#single-attribute}

In questo caso, viene semplicemente aggiunto un attributo di arricchimento singolo, ad esempio, la data di nascita. Segui questi passaggi:

1. Fai clic all’interno del campo **Attributo**.
1. Seleziona un campo semplice dalla dimensione targeting, nel nostro esempio la data di nascita.
1. Fai clic su **Conferma**.

![](../assets/workflow-enrichment2.png)

### Collegamento di raccolta {#collection-link}

In questo caso d’uso più complesso, selezioneremo un collegamento di raccolta che è un collegamento con cardinalità 1-N tra le tabelle. Recuperiamo i tre ultimi acquisti che sono inferiori a 100 $. A questo scopo è necessario definire:

* un attributo di arricchimento: il campo **Prezzo**
* il numero di righe da recuperare: 3
* un filtro: per escludere gli articoli superiori a 100 $
* un ordinamento: ordinamento decrescente nel campo **Data ordine**.

#### Aggiungere l’attributo {#add-attribute}

Qui puoi selezionare il collegamento di raccolta da utilizzare come dati di arricchimento.

1. Fai clic all’interno del campo **Attributo**.
1. Fai clic su **Visualizza gli attributi avanzati**.
1. Select il campo **Prezzo** della tabella **Acquisti**.

<!-- ![](../assets/workflow-enrichment3.png) -->

#### Definire le impostazioni di raccolta{#collection-settings}

A questo punto, definisci come vengono raccolti i dati e quanti record recuperare.

1. Seleziona **Raccogli dati** nel menu a discesa **Seleziona la modalità di raccolta dei dati**.
1. Digita “3” nel campo **Righe da recuperare (colonne da creare)**.

![](../assets/workflow-enrichment4bis.png)

Se, ad esempio, desideri ottenere l’importo medio degli acquisti per un cliente, seleziona **Dati aggregati** e seleziona **Media** nel menu a discesa **Funzione di aggregazione**.

Utilizza i campi **Etichetta** e **Alias** del tuo attributo per renderlo più comprensibile, come illustrato di seguito.

![](../assets/workflow-enrichment5bis.png)

#### Definire i filtri{#collection-filters}

Ora puoi definire il valore massimo per l’attributo di arricchimento. Gli elementi superiori a 100$ vengono filtrati. [Scopri come utilizzare Query Modeler](../../query/query-modeler-overview.md)

1. Fai clic su **Crea filtri**.
1. Aggiungi i due seguenti filtri: **Il prezzo** esiste E **Il prezzo** è inferiore a 100. Il primo filtra i valori NULL, in quanto apparirebbero come il valore maggiore.
1. Fai clic su **Conferma**.

![](../assets/workflow-enrichment6bis.png)

#### Definire l’ordinamento{#collection-sorting}

Ora è necessario applicare l’ordinamento per recuperare i tre acquisti **più recenti**.

1. Attiva l’opzione **Abilita ordinamento**.
1. Fai clic all’interno del campo **Attributo**.
1. Seleziona il campo **Data ordine**.
1. Fai clic su **Conferma**.
1. Seleziona **Decrescente** nel menu a discesa **Ordina**.

![](../assets/workflow-enrichment7bis.png)

### Arricchimento con dati collegati {#link-example}

L’esempio seguente mostra un flusso di lavoro configurato per creare un collegamento tra due transizioni. Le prime transizioni eseguono il targeting dei dati del profilo utilizzando un&#39;attività **Query**, mentre la seconda transizione include i dati di acquisto memorizzati in un file caricato tramite un&#39;attività Load file.

![](../assets/enrichment-uc-link.png)

* La prima attività **Enrichment** collega il set principale (dati dell&#39;attività **Query**) allo schema dell&#39;attività **Load file**. Questo ci consente di far corrispondere ogni profilo target della query con i dati di acquisto corrispondenti.

  ![](../assets/enrichment-uc-link-purchases.png)

* È stata aggiunta una seconda attività **Enrichment** per arricchire i dati della tabella del flusso di lavoro con i dati di acquisto provenienti dall&#39;attività **Load file**. Questo ci consente di utilizzare tali dati in ulteriori attività, ad esempio per personalizzare i messaggi inviati ai clienti con le informazioni sul loro acquisto.

  ![](../assets/enrichment-uc-link-data.png)

