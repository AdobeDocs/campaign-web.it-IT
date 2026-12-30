---
audience: end-user
title: Creare una consegna del call center
description: Scopri come creare una consegna di call center con Adobe Campaign Web
exl-id: fe8d4773-2271-46ec-9b2e-f50311a4ccf3
TQID: 'https://experienceleague.adobe.com/ZzmvZqFd6YxjWRtXC5BdWR8yKOYot2l6CNxBOZs6--4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '795'
ht-degree: 4%
---
# Creare e inviare una consegna call center {#create-call-center}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come creare una consegna di call center autonoma, definirne il pubblico, modificare il contenuto, quindi visualizzarlo in anteprima, testarlo e inviarlo in modo da poter generare il file di estrazione per il tuo contact center.

>[!ENDSHADEBOX]

Puoi creare una consegna di call center indipendente o nel contesto di un flusso di lavoro della campagna. I passaggi seguenti descrivono la procedura per una consegna autonoma (una tantum). Se lavori nel contesto di un flusso di lavoro della campagna, i passaggi di creazione sono descritti in [questa sezione](../workflows/activities/channels.md#create-a-delivery-in-a-campaign-workflow).

Per creare e inviare una nuova consegna standalone di call center, segui questi passaggi principali:

1. Crea la consegna, [ulteriori informazioni](#create-delivery)
1. Definisci il pubblico, [ulteriori informazioni](#select-audience)
1. Modifica il contenuto, [leggi tutto](#edit-content)
1. Anteprima e invio della consegna, [ulteriori informazioni](#preview-send)

## Creare la consegna{#create-delivery}

Per creare la consegna e configurarne le proprietà, segui i passaggi seguenti:

1. Select il menu **[!UICONTROL Consegne]** e fai clic sul pulsante **[!UICONTROL Crea consegna]**.

1. Scegli **[!UICONTROL Call center]** come canale e fai clic su **[!UICONTROL Crea consegna]** per confermare.

   ![Schermata che mostra la creazione di una consegna del call center](assets/cc-create.png){zoomable="yes"}

   >[!NOTE]
   >
   >Se desideri selezionare un modello diverso, fai riferimento a questa [pagina](../msg/delivery-template.md).

1. In **[!UICONTROL Proprietà]**, immetti un **[!UICONTROL Etichetta]** per la consegna. Ulteriori opzioni sono descritte in questa [sezione](../email/create-email.md#create-email).

   ![Schermata che mostra la configurazione delle proprietà per una consegna al call center](assets/cc-properties.png){zoomable="yes"}

>[!NOTE]
>
>Puoi pianificare la consegna in modo che venga inviata in una data specifica. Per ulteriori informazioni, consulta questa [sezione](../msg/gs-deliveries.md#gs-schedule).

## Definire il pubblico{#select-audience}

Ora devi definire il pubblico di destinazione per il file di estrazione.

1. Dalla sezione **[!UICONTROL Pubblico]** della pagina di consegna, fai clic su **[!UICONTROL Pubblico Select]**.

   ![Schermata che mostra la selezione del pubblico per una consegna al call center](assets/cc-audience.png){zoomable="yes"}

1. Scegli un pubblico esistente o creane uno tuo.

   * [Scopri come selezionare un pubblico esistente](../audience/add-audience.md)
   * [Scopri come creare un nuovo pubblico](../audience/one-time-audience.md)

   ![Schermata che mostra la selezione del pubblico per una consegna al call center](assets/cc-audience2.png){zoomable="yes"}

>[!NOTE]
>
>I destinatari del call center devono contenere almeno i propri nomi e numeri di telefono. Tutti i destinatari con informazioni incomplete saranno esclusi dalle consegne del call center.
>
>Per informazioni su come configurare i gruppi di controllo, consulta questa [pagina](../audience/control-group.md).

## Modificare il contenuto{#edit-content}

Ora modifichiamo il contenuto del file di estrazione che verrà generato dalla consegna del call center.

1. Dalla pagina di consegna, fai clic sul pulsante **[!UICONTROL Modifica contenuto]**.

   ![Schermata che mostra la modifica del contenuto per una consegna al call center](assets/cc-content0.png){zoomable="yes"}

1. Specificare il **[!UICONTROL nome file]**. Per informazioni su come personalizzare il nome del file, consulta questa [pagina](../personalization/personalize.md).

1. Select: **[!UICONTROL Formato file]**: **Testo**, **Testo con colonne a larghezza fissa**, **CSV (Excel)** o **XML**.

   ![Schermata che mostra la modifica del contenuto per una consegna al call center](assets/cc-content.png){zoomable="yes"}

   >[!NOTE]
   >
   >Le opzioni del formato di estrazione sono descritte dettagliatamente in questa [pagina](../direct-mail/content-direct-mail.md#properties).

1. Attiva l&#39;opzione **[!UICONTROL Quantità richiesta]** se non puoi limitare il numero di destinatari per la consegna.

1. Nella sezione **[!UICONTROL Contenuto]**, fai clic sul pulsante **[!UICONTROL Aggiungi attributo]** per creare una nuova colonna da visualizzare nel file di estrazione.

1. Scegli l’attributo da visualizzare nella colonna, quindi conferma. Per ulteriori informazioni su come selezionare gli attributi e aggiungerli ai preferiti, consulta questa [pagina](../get-started/attributes.md).

   ![Schermata che mostra il pulsante Aggiungi attributo e le opzioni per l&#39;aggiunta di attributi al file di estrazione.](assets/cc-add-attribute.png)

1. Ripeti questi passaggi per aggiungere tutte le colonne necessarie per il file di estrazione.

   Puoi quindi modificare gli attributi, ordinare il file di estrazione o modificare la posizione delle colonne. Per ulteriori informazioni, consulta questa [pagina](../direct-mail/content-direct-mail.md#content).

   ![Schermata che mostra le opzioni di configurazione degli attributi per il file di estrazione.](assets/cc-content-attributes.png)

## Anteprima e invio della consegna{#preview-send}

Quando il contenuto della consegna è pronto, puoi visualizzarlo in anteprima utilizzando i profili di test e inviare le bozze. Puoi quindi inviare la consegna al call center per generare il file di estrazione.

I passaggi principali per visualizzare in anteprima e inviare il file di estrazione sono i seguenti. Ulteriori dettagli sono disponibili in [questa pagina](../direct-mail/send-direct-mail.md).

1. Dalla pagina del contenuto della consegna, fai clic sul pulsante **[!UICONTROL Simula contenuto]**.

   ![Schermata che mostra l&#39;opzione Simula contenuto nella pagina del contenuto della consegna](assets/cc-simulate0.png){zoomable="yes"}

1. Select uno o più profili di test per visualizzare in anteprima il contenuto personalizzato. Puoi anche inviare delle bozze. [Ulteriori informazioni](../direct-mail/send-direct-mail.md#preview-dm)

   ![Schermata che mostra l&#39;opzione Simula contenuto nella pagina del contenuto della consegna](assets/cc-simulate.png){zoomable="yes"}

1. Dalla pagina di consegna, fai clic su **[!UICONTROL Rivedi e invia]**.

   ![Schermata che mostra l&#39;opzione di revisione e invio nella pagina di consegna](assets/cc-review-send.png){zoomable="yes"}

1. Fai clic su **[!UICONTROL Prepara]** e controlla l&#39;avanzamento e le statistiche fornite, quindi conferma.

   ![Schermata che mostra l&#39;opzione di preparazione e il menu dei registri](assets/cc-prepare.png){zoomable="yes"}

1. Fai clic su **[!UICONTROL Invia]** per procedere con il processo di invio finale, quindi conferma.

Una volta inviata la consegna, il file di estrazione viene generato ed esportato automaticamente nella posizione specificata nell&#39;account esterno **[!UICONTROL Routing]** selezionato nelle [impostazioni avanzate](../advanced-settings/delivery-settings.md) del modello di consegna. È inoltre possibile visualizzare in anteprima il file facendo clic sul pulsante **Anteprima file** nella sezione **Contenuto** della schermata.

Tieni traccia dei dati KPI (Key Performance Indicator) dalla pagina di consegna e dei dati dal menu **[!UICONTROL Registri]**.

Inizia a misurare l’impatto del messaggio con i rapporti incorporati. [Ulteriori informazioni](../reporting/direct-mail.md)
