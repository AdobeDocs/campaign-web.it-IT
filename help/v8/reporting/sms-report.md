---
audience: end-user
title: Rapporti sulle consegne SMS
description: Scopri come accedere ai rapporti sulle consegne sms e come utilizzarli
exl-id: 153d3a85-0d39-42db-9906-1e7f2d1d5bae
TQID: 'https://experienceleague.adobe.com/C-KNGxZ2YfM6sHQVJARzemPJ0ltBtmrG7Ps2y5K-jx0'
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
source-wordcount: '652'
ht-degree: 56%
---
# Rapporti sulle consegne SMS {#sms-report}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_sending_sms"
>title="Invio reportistica"
>abstract="La scheda **Invio** all’interno del rapporto fornisce informazioni approfondite sulle interazioni dei visitatori con le consegne e su eventuali errori potenziali riscontrati."

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come leggere le metriche di panoramica della consegna SMS, analizzare la popolazione target e interpretare le statistiche generali, per seguire i messaggi inviati, le consegne riuscite, gli errori e le quarantene per una singola consegna.

>[!ENDSHADEBOX]

La **panoramica sulla consegna SMS** fornisce un riepilogo dettagliato della consegna SMS, offrendo informazioni approfondite e dati specifici. Include informazioni complete sulle prestazioni, l’efficacia e i risultati della consegna.

## Riepilogo della consegna {#delivery-summary}

### Panoramica della consegna {#sms-delivery-overview}

>[!CONTEXTUALHELP]
>id="acw_sms_report_overview"
>title="Panoramica della consegna SMS"
>abstract="La **panoramica della consegna SMS** offre una panoramica completa della consegna SMS, fornendo informazioni approfondite e dati specifici. Fornisce informazioni complete sulle prestazioni, l’efficacia e i risultati di ogni consegna."

Il rapporto **[!UICONTROL Panoramica consegna]** fornisce indicatori prestazioni chiave (KPI, Key Performance Indicators) che offrono informazioni dettagliate sui tassi di successo e di errore, nonché sul modo in cui i visitatori si interagiscono con i messaggi SMS.

![Descrizione: l&#39;immagine mostra il rapporto Panoramica consegna, che include KPI quali tassi di successo, tassi di errore e coinvolgimento dei visitatori.](assets/reporting_sms_3.png){zoomable="yes"}

+++Ulteriori informazioni sulle metriche dei rapporti di consegna SMS.

* **[!UICONTROL Totale inviato]**: percentuale e numero totale di messaggi elaborati durante la preparazione della consegna.

* **[!UICONTROL Completato]**: percentuale e numero di messaggi inviati correttamente rispetto al numero totale di messaggi inviati.

* **[!UICONTROL Percentuale di click-through]**: percentuale e numero di utenti che hanno interagito con i collegamenti inclusi nella consegna SMS.

* **[!UICONTROL Errori]**: percentuale e numero totale di errori che si sono verificati durante una consegna, impedendo l&#39;invio ai profili.

+++

### Popolazione target {#sms-delivery-targeted-population}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_sms_targeted_population"
>title="Popolazione target degli SMS"
>abstract="Il grafico e la tabella **Popolazione target** mostrano i dati relativi al pubblico SMS: messaggi da consegnare ed esclusioni."

Il grafico e la tabella della **popolazione di destinazione** visualizzano i dati relativi al pubblico. Le metriche sono descritte di seguito.

![Descrizione: l&#39;immagine mostra il grafico e la tabella della popolazione di destinazione, che includono metriche quali messaggi da consegnare ed esclusioni.](assets/reporting_sms_4.png){zoomable="yes"}

+++Ulteriori informazioni sulle metriche dei rapporti di consegna SMS.

* **[!UICONTROL Da consegnare]**: numero totale e percentuale di messaggi elaborati durante la preparazione della consegna.

* **[!UICONTROL Esclusioni]**: numero e percentuale di profili che sono stati esclusi dall’analisi.
+++

### Statistiche complessive {#sms-delivery-overall}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_sms_overall_stats"
>title="Statistiche complessive SMS"
>abstract="Il rapporto **Statistiche complessive** presenta i dati degli SMS inviati: successo, errori e quarantene."

Il rapporto **Statistiche complessive** presenta i dati dei messaggi SMS inviati. Le metriche sono descritte di seguito.

![Descrizione: nell&#39;immagine viene visualizzato il report Statistiche generali, che include metriche quali tassi di successo, errori e quarantene.](assets/reporting_sms_5.png){zoomable="yes"}

+++Ulteriori informazioni sulle metriche dei rapporti di consegna SMS.

* **[!UICONTROL Completato]**: numero e percentuale di messaggi elaborati correttamente.

* **[!UICONTROL Errori]**: numero totale e percentuale di errori che si sono verificati durante la consegna e che hanno impedito l’invio dei messaggi a determinati profili.

* **[!UICONTROL Nuova quarantena]**: numero e percentuale di profili esclusi e aggiunti alla quarantena.
+++

### Esclusioni {#sms-delivery-exclusions}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_sms_exclusions"
>title="Esclusioni SMS"
>abstract="Il grafico e la tabella **Esclusioni** mostrano i vari motivi che hanno impedito ai profili utente, che erano stati esclusi dai profili target, di ricevere il messaggio."

Il grafico e la tabella **[!UICONTROL Esclusioni]** mostrano i motivi che hanno impedito ai profili utente, che erano stati esclusi dai profili target, di ricevere il messaggio. Le regole di esclusione sono descritte in dettaglio nella [documentazione di Campaign v8 (console)](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/failures/delivery-failures.html?lang=it#sms-quarantines){_blank}.

![Descrizione: nell&#39;immagine sono illustrati il grafico e la tabella Esclusioni, in cui sono illustrati i motivi dell&#39;esclusione dei profili utente dalla ricezione dei messaggi.](assets/reporting_sms_6.png){zoomable="yes"}

## Velocità di consegna {#delivery-throughput}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_throughput_sms"
>title="Velocità di consegna SMS"
>abstract="Il rapporto **Velocità di consegna** presenta informazioni dettagliate sulla velocità di consegna entro un arco temporale specifico. La metrica primaria utilizzata per misurare la velocità di consegna dei messaggi è il numero di messaggi inviati all’ora."

Questo rapporto fornisce informazioni dettagliate sulla velocità effettiva di consegna entro un intervallo di tempo specificato. La metrica primaria utilizzata per misurare la velocità di consegna dei messaggi è il numero di messaggi inviati all’ora.

![Descrizione: nell&#39;immagine viene visualizzato il report della velocità effettiva di consegna, che include metriche quali il numero di messaggi inviati all&#39;ora in un intervallo di tempo specificato.](assets/reporting_sms_2.png){zoomable="yes"}