---
audience: end-user
title: Utilizzare un’attività del flusso di lavoro di consegna continua
description: Scopri come utilizzare l’attività del flusso di lavoro Consegna continua
exl-id: 659bddcb-280c-4623-8115-6f975515d1a2
TQID: 'https://experienceleague.adobe.com/uWGhvUmHdS0ixFI4d-uEPgpxSnZoOwNRMbn8aZfqA98'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '277'
ht-degree: 21%
---
# Consegna continua {#continuous-delivery}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come aggiungere destinatari a una singola consegna esistente con consegna continua e selezionare un modello di consegna, in modo che i registri di invio e tracciamento rimangano associati a un&#39;istanza di consegna per semplificare i rapporti.

>[!ENDSHADEBOX]

L&#39;attività **Consegna continua** ti consente di aggiungere nuovi destinatari a una consegna esistente. Questo tipo di consegna evita di dover creare ogni volta una nuova consegna, e rende più efficiente l’invio di avvisi o notifiche a basso volume in base alle esigenze.

Una consegna continua crea una singola istanza di consegna. Tutti i registri di consegna (broadLog) e di tracciamento fanno riferimento a quest’unica consegna, semplificandone il monitoraggio e il reporting.

## Configurare l’attività Consegna continua {#configure}

1. Aggiungi un&#39;attività **Consegna continua** all&#39;area di lavoro del flusso di lavoro.

   ![Schermata che mostra l&#39;attività Consegna continua](../assets/continuous-delivery.png){zoomable="yes"}

1. Immettere un&#39;etichetta **[!UICONTROL Label]** personalizzata per l&#39;attività (facoltativo). Per impostazione predefinita, è etichettato come &quot;Consegna continua&quot;.

1. Accanto al campo **[!UICONTROL Modello]**, fai clic sull&#39;icona di ricerca per selezionare un modello di consegna. Solo i modelli (non le consegne standard) sono disponibili per la selezione. Il modello definisce il canale di consegna, il contenuto e la configurazione.

1. Nelle **[!UICONTROL opzioni di targeting]**, scegli come viene definita la popolazione target:

   * **[!UICONTROL Specificato dagli eventi in entrata]**: la destinazione proviene dalla transizione in entrata (da attività a monte come Genera pubblico o Query incrementale). Questa è l’opzione più comune.

   * **[!UICONTROL Specificato nel modello di consegna]**: la destinazione è definita nel modello stesso.

   * **[!UICONTROL File specificato nell&#39;evento di input]**: la destinazione viene fornita tramite un file passato tramite il flusso di lavoro.

L’attività di consegna continua genera automaticamente una transizione in uscita per continuare il flusso di lavoro.

## Argomenti correlati {#related}

* [Informazioni sulle attività dei flussi di lavoro](about-activities.md)
* [Consegna automatizzata](automated-delivery.md)
* [Attività di e-mail, SMS, push e direct mail](channels.md)
* [Modelli di consegna](../../msg/delivery-template.md)
