---
audience: end-user
title: Filtrare elenchi
description: Scopri come filtrare gli elenchi web di Adobe Campaign utilizzando filtri incorporati e personalizzati.
exl-id: 41c3c4c3-5991-4223-ad02-e2531d76fdda
TQID: 'https://experienceleague.adobe.com/a683b5CBnXIK41ltJJeX9cBgMh2drsjlzoAicypOLzA'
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
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '487'
ht-degree: 0%
---
# Filtrare elenchi {#filter-lists}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come applicare filtri contestuali agli elenchi Web di Adobe Campaign, quindi creare regole di filtro personalizzate con Query Modeler, in modo da poter perfezionare le informazioni visualizzate in un elenco utilizzando criteri personalizzati.

>[!ENDSHADEBOX]

Adobe Campaign Web fornisce filtri all’interno di ogni elenco di oggetti, consentendo di filtrare le informazioni in base a criteri contestuali specifici. Ad esempio, puoi filtrare le consegne in base al loro stato, canale, data di contatto o cartella. È inoltre possibile nascondere le bozze.

>[!IMPORTANT]
>
>È disponibile una nuova interfaccia per Query Modeler. Il nuovo generatore di regole consente di creare la query con maggiore facilità grazie alla sua interfaccia semplificata. Per passare a questa esperienza, premi il pulsante di attivazione nell’angolo in alto a destra. Per tornare al modellatore di query classico in qualsiasi momento, è sufficiente premere nuovamente il pulsante per disattivare la nuova interfaccia. In questa nuova interfaccia è possibile applicare gli stessi principi del modellatore di query.
>![Immagine che mostra l&#39;interruttore per la nuova interfaccia del generatore di regole](assets/query-modeler-toggle.png){zoomable="yes"}

## Applicare i filtri {#apply}

Per applicare i filtri a un elenco, fare clic sul pulsante **[!UICONTROL Mostra filtri]** nell&#39;angolo superiore sinistro dell&#39;elenco, accanto alla barra di ricerca.

Viene visualizzato il riquadro Filtri, in cui sono visualizzati i filtri disponibili per l’elenco selezionato. Ad esempio, puoi filtrare le campagne in base al loro stato, alle date di inizio e fine o alla cartella di archiviazione, mentre l’elenco dei servizi di abbonamento può essere filtrato in base al loro canale e alla loro cartella di archiviazione.

![Riquadro Filtri che mostra i filtri disponibili per gli elenchi](assets/filters-pane.png){zoomable="yes"}{width="70%" zoomable="yes"}

Per filtrare un elenco in base a criteri personalizzati, crea un filtro personalizzato. A tale scopo, spostarsi nella parte inferiore del riquadro dei filtri e fare clic sul pulsante **Aggiungi regole**. [Scopri come creare filtri personalizzati](#custom).

>[!NOTE]
>
>Per gli schemi personalizzati, gli amministratori possono aggiungere i propri campi di accesso rapido al riquadro dei filtri, sopra il pulsante **Aggiungi regole**. Per ulteriori informazioni, vedere [Aggiungere filtri personalizzati](../administration/schemas-custom-filters.md).

Una volta applicati a un elenco, i filtri sono visibili sotto la barra di ricerca. È possibile rimuovere un singolo filtro in qualsiasi momento oppure rimuovere tutti i filtri facendo clic sul pulsante **Cancella tutto**.

## Creare filtri personalizzati {#custom}

I filtri personalizzati ti consentono di perfezionare gli elenchi in base a criteri specifici. Sono progettate utilizzando il modellatore di query di Campaign. Per creare un filtro personalizzato, effettua le seguenti operazioni:

1. Apri il riquadro Filtri e fai clic sul pulsante **Aggiungi regole** situato nella parte inferiore del riquadro.

1. Viene aperto Query Modeler. Definisci e combina i criteri di filtro in base alle tue esigenze. Informazioni dettagliate sull&#39;utilizzo di Query Modeler sono disponibili in [questa sezione](../query/query-modeler-overview.md).

   L’esempio seguente mostra un filtro personalizzato progettato per visualizzare nell’elenco delle campagne le campagne SMS eseguite dagli operatori dei dipartimenti in esecuzione o Yoga.

   ![Esempio di filtro personalizzato che mostra le campagne SMS filtrate per reparto](assets/filters-sample.png){zoomable="yes"}{width="70%" zoomable="yes"}

1. Una volta configurato il filtro personalizzato, fai clic su **[!UICONTROL Conferma]** per applicarlo all&#39;elenco.