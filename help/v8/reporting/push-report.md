---
audience: end-user
title: Rapporti sulle consegne push
description: Scopri come accedere ai rapporti sulle consegne push e come utilizzarli
exl-id: 4187b553-8de7-40f4-8f30-f62e43323862
TQID: 'https://experienceleague.adobe.com/guXWmt9-cw6X5O897TQ9iZR4e7QccWG9iI-OK6XEIDQ'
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
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '611'
ht-degree: 65%
---
# Rapporti sulle consegne push {#push-report}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_sending_push"
>title="Invio reportistica"
>abstract="La scheda **Invio** all’interno del rapporto fornisce informazioni approfondite sulle interazioni dei visitatori con le consegne e su eventuali errori potenziali riscontrati."

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come leggere le metriche di panoramica della consegna push, analizzare la popolazione target e interpretare le statistiche generali in modo da poter seguire notifiche, errori e quarantene di successo per una singola consegna.

>[!ENDSHADEBOX]

Il **Rapporto sulle consegne push** offre una panoramica completa del canale push con informazioni approfondite e dati specifici. Fornisce informazioni complete sulle prestazioni, l’efficacia e i risultati di ogni consegna.

## Riepilogo push {#push-summary}

### Panoramica della consegna {#push-delivery-overview}

>[!CONTEXTUALHELP]
>id="acw_push_report_overview"
>title="Panoramica sulla consegna push"
>abstract="La **Panoramica sulla consegna push** offre una panoramica completa della consegna push, con informazioni approfondite e dati specifici. Fornisce informazioni complete sulle prestazioni, l’efficacia e i risultati della consegna."

Il rapporto **[!UICONTROL Panoramica della consegna]** offre indicatori chiave di prestazioni (KPI) che forniscono informazioni dettagliate sul modo in cui i visitatori interagiscono con i messaggi push.

![Questa schermata mostra il rapporto Panoramica consegna, che fornisce KPI sul coinvolgimento dei visitatori con i messaggi push.](assets/reporting_push_3.png){zoomable="yes"}

+++Ulteriori informazioni sulle metriche del rapporto di consegna push.

* **[!UICONTROL Totale inviato]**: numero totale di messaggi elaborati durante la preparazione della consegna.
* **[!UICONTROL Consegnato]**: numero di messaggi inviati correttamente rispetto al numero totale di messaggi inviati.
* **[!UICONTROL Clic]**: numero totale di destinatari che hanno interagito con il messaggio push.
* **[!UICONTROL Errori]**: numero totale di errori che si sono verificati durante una consegna, impedendo l&#39;invio ai profili.

+++

### Popolazione target {#push-delivery-targeted-population}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_push_targeted_population"
>title="Popolazione target della consegna push"
>abstract="Il grafico e la tabella **Popolazione target** mostrano i dati relativi al pubblico dei messaggi push: messaggi da consegnare ed esclusioni."

Il grafico e la tabella **Popolazione target** mostrano i dati relativi al pubblico: messaggi da consegnare ed esclusioni. Le metriche sono descritte di seguito.

![Questa schermata mostra il grafico e la tabella della popolazione di destinazione, che visualizzano i dati relativi ai messaggi da consegnare ed esclusioni.](assets/reporting_push_4.png){zoomable="yes"}

+++Ulteriori informazioni sulle metriche del rapporto di consegna push.

* **[!UICONTROL Da consegnare]**: numero totale di messaggi elaborati durante la preparazione della consegna.
* **[!UICONTROL Esclusioni]**: numero di profili che sono stati esclusi dall’analisi.

+++

### Statistiche complessive {#push-delivery-overall}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_push_overall_stats"
>title="Statistiche complessive push"
>abstract="Il rapporto **Statistiche complessive** presenta i dati per le notifiche push inviate: consegna riuscita, errori e quarantene."

Il report **Statistiche generali** presenta i dati per le notifiche push inviate: operazioni riuscite, errori e quarantene. Le metriche sono descritte di seguito.

![Questa schermata mostra il report delle statistiche generali, che presenta i dati su operazioni riuscite, errori e quarantene per le notifiche push inviate.](assets/reporting_push_5.png){zoomable="yes"}

+++Ulteriori informazioni sulle metriche del rapporto di consegna push.

* **[!UICONTROL Completato]**: numero di messaggi elaborati correttamente.
* **[!UICONTROL Errori]**: numero totale di errori che si sono verificati durante la consegna e che hanno impedito l’invio dei messaggi a determinati profili.
* **[!UICONTROL Nuova quarantena]**: numero di profili esclusi e aggiunti alla quarantena.

+++

### Esclusioni {#push-delivery-exclusions}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_push_exclusions"
>title="Esclusioni push"
>abstract="Il grafico e la tabella **Esclusioni** mostrano i vari motivi che hanno impedito ai profili utente, che erano stati esclusi dai profili target, di ricevere il messaggio."

Il grafico e la tabella **[!UICONTROL Esclusioni]** mostrano i vari motivi che hanno impedito ai profili utente, che erano stati esclusi dai profili target, di ricevere il messaggio. Le regole di esclusione sono descritte in dettaglio nella [documentazione di Campaign v8 (console)](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/failures/delivery-failures.html?lang=it#push-error-types){_blank}.

![Questa schermata mostra il grafico e la tabella Esclusioni, che mostrano i motivi che impediscono ai profili utente esclusi di ricevere messaggi.](assets/reporting_push_6.png){zoomable="yes"}

## Velocità di consegna {#delivery-throughput}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_throughput_push"
>title="Rapporto velocità di consegna"
>abstract="Il rapporto Velocità di consegna presenta informazioni dettagliate sulla velocità effettiva di consegna dell’intera piattaforma in un arco temporale specifico."

Il rapporto **Velocità di consegna** presenta informazioni dettagliate sulla velocità di consegna dell’intera piattaforma in un arco temporale specifico. La metrica primaria utilizzata per misurare la velocità di consegna dei messaggi è il numero di messaggi inviati all’ora.

![In questa schermata viene visualizzato il report relativo alla velocità effettiva di consegna, che fornisce dettagli sulla velocità di consegna dei messaggi della piattaforma in un intervallo di tempo specificato.](assets/reporting_push_2.png){zoomable="yes"}