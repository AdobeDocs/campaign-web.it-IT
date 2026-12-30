---
audience: end-user
title: Monitorare i registri di consegna
description: Scopri come monitorare i registri di consegna
exl-id: 2eb7457e-32f7-4729-99c8-91bf287f0192
TQID: 'https://experienceleague.adobe.com/70yFDGvkMFv82CTMbN3cbzS6nXLmYGRZ7as20DYYXRs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '489'
ht-degree: 60%
---
# Monitorare i registri di consegna {#delivery-logs}

>[!CONTEXTUALHELP]
>id="acw_deliveries_email_preparation_logs"
>title="Registri di consegna"
>abstract="I registri di consegna mostrano i dettagli dell’invio. Mostrano i dettagli dell’invio, quale target è stato escluso e perché, nonché le informazioni di tracciamento come aperture e clic."

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come accedere ai registri di consegna, alle esclusioni e alle relative cause, nonché agli URL tracciati e ai dati di tracciamento dal dashboard di consegna per verificare avvisi, errori e stati dopo l&#39;invio.

>[!ENDSHADEBOX]

Dopo aver preparato la consegna e aver fatto clic sul pulsante **Invia**, sfoglia i registri di consegna per verificare gli avvisi, gli errori, lo stato, le esclusioni e i dati di tracciamento. Questi registri sono accessibili direttamente dalla dashboard dei messaggi. Mostrano i dettagli dell’invio, quale target è stato escluso e perché, nonché le informazioni di tracciamento come aperture e clic.

Per visualizzare i registri, accedi alla dashboard di consegna e fai clic sul pulsante **Registri**.

>[!TIP]
>
>Ogni scheda di registro può essere esportata come file CSV utilizzando il pulsante **Esporta righe caricate come CSV** sopra l&#39;elenco. Ulteriori informazioni in [Esporta dati elenco](../get-started/list-filters.md#export-list).

Sono disponibili le seguenti schede:

* [Registri](#logs-tab)
* [Consegne](#deliveries-tab)
* [Esclusioni](#exclusion-tab)
* [Cause di esclusione](#exclusion-causes)
* [URL tracciati](#tracked-urls)
* [Tracciamento](#tracking)

## Registri {#logs-tab}

La scheda **Registri** contiene tutti i messaggi relativi alla consegna e alle bozze. Le icone specifiche consentono di identificare errori o avvertenze.

Vengono elencati tutti i passaggi, le avvertenze e gli errori di convalida. Le icone colorate mostrano il tipo di messaggio:

* L’icona grigia indica un messaggio informativo.
* L’icona gialla indica un errore di elaborazione non critico.
* L’icona rossa indica un errore critico che impedisce l’invio della consegna. Affinché la consegna possa essere inviata, è necessario correggere gli errori critici.

Scheda Registri ![&#x200B; con passaggi di convalida, avvisi ed errori con icone colorate che indicano i tipi di messaggi.](assets/logs.png){zoomable="yes"}

## Consegne {#deliveries-tab}

La scheda **Registri di invio** offre una cronologia di ogni occorrenza della consegna. L’elenco dei messaggi inviati e i relativi stati sono archiviati qui. Consente di visualizzare lo stato di consegna per ciascun destinatario.

Scheda Consegne ![&#x200B; con la cronologia dei messaggi inviati e i relativi stati.](assets/logs2.png){zoomable="yes"}

## Esclusioni {#exclusion-tab}

La scheda **Registri di esclusione** elenca tutti i messaggi che sono stati esclusi dal target e specifica il motivo dell’errore di invio.

![Scheda Esclusioni in cui sono elencati i messaggi esclusi e i motivi degli errori di invio.](assets/logs3.png){zoomable="yes"}

## Cause di esclusione {#exclusion-causes-tab}

Nella scheda **Cause di esclusione** viene visualizzato il numero di messaggi esclusi dal target per ogni possibile causa.

![Scheda Cause di esclusione che mostra il numero di messaggi esclusi per ogni causa.](assets/logs4.png){zoomable="yes"}

## URL tracciati {#tracked-urls-tab}

La scheda **URL tracciati** raggruppa gli URL contenuti nei messaggi inviati, inclusi il tipo di URL e l&#39;URL di origine.

![Scheda URL tracciati che mostra gli URL contenuti nei messaggi inviati, i relativi tipi e gli URL di origine.](assets/logs5.png){zoomable="yes"}

## Tracciamento {#tracking-tab}

La scheda **Tracciamento** elenca la cronologia di tracciamento per la consegna. In questa scheda vengono visualizzati i dati di tracciamento per i messaggi inviati, inclusi tutti gli URL soggetti a tracciamento da parte di Adobe Campaign.

![Scheda di verifica che mostra la cronologia di verifica e i dati per i messaggi inviati.](assets/logs6.png){zoomable="yes"}

>[!NOTE]
>
>Se il tracciamento non è abilitato per una consegna, questa scheda non viene visualizzata.