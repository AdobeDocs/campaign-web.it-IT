---
audience: end-user
title: Introduzione ai tipi di pubblico
description: Scopri come utilizzare i tipi di pubblico in Adobe Campaign Web
exl-id: ce0785a0-6af5-4ea1-ace7-0ce9d3ff065f
TQID: 'https://experienceleague.adobe.com/KGSuhMYvY3J-PVy6xB-XLHyQOkOvYFen8Lzn4cS0nTQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '453'
ht-degree: 39%
---
# Introduzione ai tipi di pubblico {#monitor-manage}

>[!CONTEXTUALHELP]
>id="acw_audiences_properties"
>title="Proprietà"
>abstract="Qui è disponibile un riepilogo delle proprietà del pubblico, come l’origine o la cartella di archiviazione. Fai clic sul collegamento nella sezione **Ultimo flusso di lavoro** per aprire il flusso di lavoro utilizzato per creare il pubblico."

>[!CONTEXTUALHELP]
>id="acw_audiences_count"
>title="Dimensione del pubblico"
>abstract="Qui è disponibile il numero totale di profili all’interno del pubblico. Fai clic sul pulsante **Calcola** per aggiornare e ricalcolare i risultati del pubblico."

>[!CONTEXTUALHELP]
>id="acw_audiences_targeting"
>title="Targeting"
>abstract="Targeting"

>[!CONTEXTUALHELP]
>id="acw_audiences_workflow_error_data_execution"
>title="Errore pubblico"
>abstract="Dati del pubblico non disponibili. Attendi la fine dell’esecuzione del flusso di lavoro."

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come sfogliare i tipi di pubblico disponibili e le loro origini in Campaign Web, esaminare le proprietà e i conteggi dei profili di pubblico e personalizzare la visualizzazione dati, in modo da poter esaminare chi appartiene a ciascun pubblico.

>[!ENDSHADEBOX]

Il pubblico è il target principale della consegna: i profili che ricevono i messaggi. L’elenco dei tipi di pubblico disponibili per l’utilizzo in Campaign Web è accessibile dal menu **[!UICONTROL Tipi di pubblico]**.

![Schermata che mostra l&#39;elenco dei tipi di pubblico disponibili in Campaign Web.](assets/audiences-list.png){zoomable="yes"}

I tipi di pubblico possono provenire da più origini. La colonna **[!UICONTROL Origin]** indica dove è stato creato un determinato pubblico:

* **[!UICONTROL Adobe Campaign]**: questi tipi di pubblico sono stati creati in [Interfaccia utente Web Adobe Campaign](create-audience.md) o nella [console client Adobe Campaign v8](https://experienceleague.adobe.com/docs/campaign/campaign-v8/audience/create-audiences/create-audiences.html?lang=it){target="_blank"}.

* **[!UICONTROL Adobe Experience Platform:]** questi tipi di pubblico sono stati creati in Adobe Experience Platform e sono integrati in Campaign Web mediante l&#39;integrazione di Adobe Sources and Destinations. Scopri come configurare questa integrazione nella [documentazione di Campaign v8 (console client)](https://experienceleague.adobe.com/docs/campaign/campaign-v8/connect/ac-aep/ac-aep.html?lang=it){target="_blank"}.

  ➡️ [Guarda un video su questa funzione](#video)

Per ottenere ulteriori informazioni su un pubblico, aprilo dall’elenco. Vengono visualizzate le proprietà del pubblico e il numero di profili inclusi nel pubblico. Aggiorna il conteggio del pubblico in qualsiasi momento utilizzando il pulsante **[!UICONTROL Calcola]**.

Per visualizzare in anteprima lo schema temporaneo di un pubblico, fai clic sul pulsante **[!UICONTROL Anteprima schema]** nella sezione Proprietà.

La scheda **[!UICONTROL Dati]** ti consente di visualizzare i profili che fanno parte del pubblico. Personalizza questa visualizzazione aggiungendo colonne aggiuntive o utilizzando filtri avanzati per perfezionare i dati visualizzati.

![Schermata che mostra i dettagli del pubblico, inclusi i profili e le opzioni di personalizzazione.](assets/audiences-details.png){zoomable="yes"}

Per duplicare o eliminare un pubblico, fai clic sul pulsante **[!UICONTROL Altre azioni]** disponibile nell’elenco dei tipi di pubblico accanto al nome del pubblico o all’interno della schermata dei dettagli del pubblico.

## Video dimostrativo {#video}

Scopri come creare una destinazione per utilizzare un pubblico di Experience Platform nell’interfaccia utente web di Adobe Campaign.

>[!VIDEO](https://video.tv.adobe.com/v/3427635?quality=12)

Informazioni dettagliate su come impostare l&#39;integrazione di Adobe Sources and Destinations sono disponibili nella [documentazione di Campaign v8 (console client)](https://experienceleague.adobe.com/docs/campaign/campaign-v8/connect/ac-aep/ac-aep.html?lang=it){target="_blank"}.