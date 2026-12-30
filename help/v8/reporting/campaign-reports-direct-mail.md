---
audience: end-user
title: Rapporti sulle campagne per il canale Direct mail
description: Comprendere i rapporti sulle campagne per il canale Direct mail
exl-id: 7817d4c5-1f97-4b17-8a5f-f1a5b8701fe9
TQID: 'https://experienceleague.adobe.com/QKxR-bOuqjwx6Rmn0ncEESNE-A1-1yH2bDFPhzfDPXE'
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
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '609'
ht-degree: 38%
---
# Rapporti sulle campagne per i canali di consegna esterni {#campaign-reports-direct-mail}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come analizzare le prestazioni della campagna di direct mailing tramite le metriche di panoramica della consegna, le statistiche iniziali sul pubblico e i risultati dell&#39;esecuzione e riutilizzare lo stesso rapporto per il call center e i canali esterni personalizzati.

>[!ENDSHADEBOX]

Ogni rapporto di una campagna è suddiviso in diversi widget che ne descrivono il successo e gli errori. Di seguito sono riportati i rapporti e le metriche per i canali di consegna esterni. Scopri come accedere ai rapporti sulle campagne in [questa pagina](campaign-reports.md).

Il seguente rapporto è descritto nel contesto della direct mailing. È disponibile anche per il call center e i canali esterni personalizzati.

## Riepilogo della consegna {#delivery-summary-direct}

### Panoramica della consegna {#delivery-overview-direct}

>[!CONTEXTUALHELP]
>id="acw_campaign_reporting_delivery_overview_direct_mail"
>title="Panoramica della consegna"
>abstract="La **Panoramica della consegna** presenta le metriche delle prestazioni chiave (KPI) che offrono informazioni approfondite sull’interazione dei visitatori con ogni consegna di direct maili. Le metriche sono descritte di seguito."

La **[!UICONTROL Panoramica della consegna]** presenta le metriche delle prestazioni chiave (KPI, Key Performance Metrics) e offre informazioni approfondite sull&#39;interazione dei visitatori con ogni consegna direct mailing. Le metriche sono descritte di seguito.

![Panoramica delle metriche di consegna della campagna di direct mailing](assets/direct-mail-campaign-overview.png){zoomable="yes"}{align="center"}

+++Ulteriori informazioni sulle metriche della panoramica della consegna.

* **[!UICONTROL Messaggi da consegnare]**: numero totale di messaggi elaborati durante la preparazione della consegna.

* **[!UICONTROL Consegnato]**: numero di messaggi inviati correttamente rispetto al numero totale di messaggi inviati.

* **[!UICONTROL Errori]**: totale degli errori accumulati durante la consegna e l&#39;elaborazione automatica della restituzione, in relazione al numero totale di messaggi inviati.

* **[!UICONTROL Clic totali]**: numero totale di destinatari distinti che hanno fatto clic almeno una volta in una consegna.

+++

### Statistiche iniziali sul pubblico target {#delivery-summary-direct-initial-target}

>[!CONTEXTUALHELP]
>id="acw_campaign_reporting_target_audience_direct_mail"
>title="Statistiche iniziali sul pubblico target"
>abstract="I dati del destinatario e le informazioni sul messaggio vengono visualizzati nella tabella **Statistiche iniziali sul pubblico target** che riflette l’analisi della preparazione della consegna."

Nella tabella **[!UICONTROL Statistiche del pubblico di destinazione iniziale]** sono visualizzati i dati relativi ai destinatari. Le metriche vengono calcolate durante la preparazione della consegna e mostrano il pubblico iniziale, il numero di messaggi da inviare e il numero di destinatari esclusi.

![Statistiche del pubblico di destinazione iniziale per le campagne Direct mail](assets/direct-mail-campaign-target-audience.png){zoomable="yes"}

+++Ulteriori informazioni sulle metriche delle statistiche del pubblico di destinazione iniziale.

* **[!UICONTROL Pubblico iniziale]**: numero totale di destinatari target.

* **[!UICONTROL Messaggio da consegnare]**: numero totale di messaggi da consegnare dopo la preparazione della consegna.

* **[!UICONTROL Rifiutato dalle regole]**: numero totale di indirizzi ignorati durante l&#39;analisi durante l&#39;applicazione di regole, ad esempio indirizzi mancanti, indirizzi messi in quarantena o indirizzi in un inserisco nell&#39;elenco Bloccati di.

+++

### Statistiche di esecuzione {#delivery-summary-direct-exec-stats}

>[!CONTEXTUALHELP]
>id="acw_campaign_reporting_execution_statistics_direct_mail"
>title="Statistiche consegna"
>abstract="La tabella **Statistiche di esecuzione** descrive il successo della consegna direct mail e gli errori che si sono verificati."

![Statistiche di esecuzione per le campagne Direct Mail](assets/direct-mail-campaign-exec.png)

La tabella **[!UICONTROL Statistiche di esecuzione]** fornisce una suddivisione del completamento di ogni consegna direct mailing, con le metriche dettagliate descritte di seguito.

+++Ulteriori informazioni sulle metriche delle statistiche di consegna.

* **[!UICONTROL Messaggio da consegnare]**: numero totale di messaggi da consegnare dopo la preparazione della consegna.

* **[!UICONTROL Operazione completata]**: numero di messaggi elaborati correttamente, in relazione al numero di messaggi da recapitare.

* **[!UICONTROL Errori]**: totale degli errori accumulati durante le consegne e l&#39;elaborazione automatica del rebound, in relazione al numero di messaggi da consegnare.

* **[!UICONTROL Nuove quarantene]**: numero totale di indirizzi messi in quarantena in seguito a una consegna non riuscita (ad esempio, utente sconosciuto, dominio non valido), in relazione al numero di messaggi da recapitare.

+++

### Flussi di clic generati {#click-streams}

>[!CONTEXTUALHELP]
>id="acw_campaign_reporting_clicks_direct_mail"
>title="Flussi di clic generati"
>abstract="La tabella **Flussi di clic generati** mostra i dati disponibili relativi al modo in cui i destinatari hanno interagito con la consegna."

![Fare clic sui dati di flusso per le campagne Direct mail](assets/direct-mail-campaign-clicks.png){zoomable="yes"}{align="center"}

La tabella **Flussi di clic generati** illustra i motivi che hanno impedito ai profili utente, esclusi dai profili target, di ricevere il messaggio.

+++Ulteriori informazioni sulle metriche dei flussi di clic generati.

* **[!UICONTROL Clic univoci]**: numero totale di destinatari distinti che hanno fatto clic almeno una volta in una consegna.

* **[!UICONTROL Clic totali]**: numero totale di clic sui collegamenti nelle consegne.

* **[!UICONTROL Reattività]**: rapporto tra il numero di destinatari di destinazione che hanno fatto clic in una consegna e il numero stimato di destinatari di destinazione che hanno aperto una consegna.

+++
