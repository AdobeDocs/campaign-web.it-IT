---
audience: end-user
title: Inviare messaggi agli iscritti di un servizio
description: Scopri come inviare messaggi agli iscritti di un servizio
exl-id: f6e14db5-261c-4fa6-bd19-fd8bdc04aaf1
TQID: 'https://experienceleague.adobe.com/AqhjUeWF14SOAq23MOAZjlTRiw8UOdc9c9az1AyCJIc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '330'
ht-degree: 25%
---
# Inviare messaggi agli iscritti di un servizio {#send-to-subscribers}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come creare un pubblico che identifica gli abbonati al servizio e crea una consegna utilizzando la mappatura di destinazione Sottoscrizioni (nms:subscriptions), in modo da poter inviare messaggi agli abbonati di un servizio.

>[!ENDSHADEBOX]

Puoi creare servizi di abbonamento in Adobe Campaign e inviare messaggi ai tuoi abbonati. Scopri come creare servizi di abbonamento in [questa pagina](../audience//manage-services.md#create-service).

Per inviare messaggi agli iscritti, crea un pubblico specifico per identificare gli iscritti, quindi crea la consegna come descritto di seguito.

1. Crea un pubblico. Viene creato automaticamente un nuovo flusso di lavoro. [Ulteriori informazioni sui tipi di pubblico](../audience/create-audience.md)

1. Per una migliore leggibilità, modifica il nome del flusso di lavoro nel campo **Etichetta** delle impostazioni del flusso di lavoro. [Scopri come configurare le impostazioni del flusso di lavoro](../workflows/workflow-settings.md).

1. Apri l&#39;attività **[!UICONTROL Genera pubblico]** e seleziona **[!UICONTROL Crea pubblico]**. [Scopri come configurare un&#39;attività Genera pubblico](../workflows/activities/build-audience.md).

   ![Schermata che mostra la configurazione dell&#39;attività Genera pubblico in Adobe Campaign.](assets/service-create-audience.png){zoomable="yes"}

1. Nel flusso di creazione del pubblico, seleziona le seguenti condizioni personalizzate: **[!UICONTROL Esistono abbonamenti]**, ad esempio **[!UICONTROL Il servizio]** è uguale al servizio definito. In questo esempio, seleziona la tua **newsletter yoga Luma**.

   ![Schermata che mostra il flusso di creazione del pubblico con condizioni personalizzate per gli abbonamenti in Adobe Campaign.](assets/service-audience-subscribers.png){zoomable="yes"}

1. Select **[!UICONTROL Conferma]** e fai clic su **[!UICONTROL Avvia]** per eseguire il flusso di lavoro.

1. Crea una consegna. I passaggi per creare una consegna sono descritti in [questa pagina](../msg/gs-messages.md#create-delivery).

1. Individua le impostazioni di consegna e modifica il mapping di destinazione predefinito in **Sottoscrizioni (nms:subscriptions)**.

   ![Schermata che mostra le impostazioni di consegna con la mappatura di destinazione modificata in Abbonamenti in Adobe Campaign.](assets/service-delivery-change-mapping.png){zoomable="yes"}

1. Nella sezione target principale della consegna, seleziona il pubblico creato in precedenza.

   ![Schermata che mostra la sezione di destinazione principale della consegna con il pubblico selezionato in Adobe Campaign.](assets/service-delivery-targeting-subscribers.png){zoomable="yes"}

1. Crea il contenuto del messaggio, verificalo e invia la consegna, come descritto in [questa sezione](../preview-test/preview-test.md).

   ![Schermata che mostra la consegna pronta per essere inviata in Adobe Campaign.](assets/service-delivery-ready.png){zoomable="yes"}

La consegna viene inviata solo agli utenti iscritti per tale servizio.