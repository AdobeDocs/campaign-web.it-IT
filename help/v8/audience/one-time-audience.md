---
audience: end-user
title: Creare un pubblico una tantum per una consegna
description: Scopri come creare un pubblico una tantum per una consegna.
exl-id: 6f2da017-90d6-497d-bbbd-293775da00e9
TQID: 'https://experienceleague.adobe.com/96G-USwsSAOJUSeXTpgpCTgeCNfwgIBHorvcxvObcuw'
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
source-wordcount: '289'
ht-degree: 28%
---
# Creare un pubblico una tantum {#one-time}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come eseguire query sui profili di database con Query Modeler, confermare la popolazione risultante come destinazione della consegna e, facoltativamente, definire un gruppo di controllo per eseguire il targeting di una consegna senza salvare un pubblico riutilizzabile.

>[!ENDSHADEBOX]

Questa sezione spiega come creare un pubblico durante la creazione di una nuova consegna. In questo scenario, il targeting dei profili inclusi nel pubblico di consegna viene eseguito interrogando il database utilizzando il modellatore di query. Il pubblico risultante viene utilizzato una sola volta per questa consegna e non viene salvato nell’elenco dei tipi di pubblico.

Quando definisci il target principale di una consegna, puoi anche:
* [Selezionare un pubblico esistente](add-audience.md) dall’elenco **[!UICONTROL Tipi di pubblico]**.
* [Caricare un pubblico da un file esterno](file-audience.md) (solo per e-mail).

Per creare un nuovo pubblico una tantum per una consegna, segui questi passaggi:

1. Nella sezione **Pubblico** dell’assistente alla creazione di consegne, fai clic sul pulsante **[!UICONTROL Seleziona pubblico]**.

   [Schermata che mostra la sezione Pubblico dell’assistente alla creazione della consegna con il pulsante Pubblico di Select evidenziato](assets/segment-builder0.png){zoomable="yes"}

1. Select **Crea il tuo** per aprire Query Modeler. Il modellatore di query ti consente di definire la popolazione target filtrando i dati contenuti nel database. [Scopri come utilizzare Query Modeler](../query/query-modeler-overview.md).

   [Schermata che mostra l’interfaccia di Query Modeler](assets/query-modeler.png){zoomable="yes"}

1. Quando la query è pronta, fai clic su **Conferma** per utilizzare il pubblico risultante come destinazione principale della consegna.

   Puoi anche impostare un gruppo di controllo per misurare l’impatto delle campagne. Il gruppo di controllo non riceve il messaggio. Ciò ti consente di confrontare il comportamento della popolazione che ha ricevuto il messaggio con il comportamento dei contatti che non lo hanno fatto. [Ulteriori informazioni](control-group.md).