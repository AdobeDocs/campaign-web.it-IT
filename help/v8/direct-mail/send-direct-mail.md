---
audience: end-user
title: Anteprima e invio di una consegna direct mailing
description: Scopri come visualizzare in anteprima e inviare una consegna di direct mailing con Adobe Campaign Web
exl-id: 06ce7535-e84d-4aed-bea9-b85b4ee0d008
TQID: 'https://experienceleague.adobe.com/iJ6Y5vUUQbBE-X5B8WVVkjBCiaO2v4PLWoRjp5-uEhU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '606'
ht-degree: 8%
---
# Anteprima e invio di una consegna direct mailing {#send-direct-mail}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come visualizzare in anteprima il file di estrazione con i profili di test, inviare bozze e inviare la consegna di direct mailing, in modo da poter verificare la personalizzazione prima di generare il file per il tuo provider.

>[!ENDSHADEBOX]

Una volta configurato il file di estrazione per la consegna di direct mailing, utilizza i profili di test per visualizzarlo in anteprima. Se è incluso un contenuto personalizzato, esamina come questo contenuto viene visualizzato nelle colonne utilizzando i dati del profilo di test. In questo modo il contenuto del file viene riprodotto correttamente e gli elementi personalizzati vengono incorporati in modo appropriato.

Quando il file di estrazione è pronto, invia la consegna direct mailing per generare il file e condividerlo con il provider di direct mailing. [Scopri come inviare la consegna direct mailing](#dm-send)

## Anteprima del file di estrazione {#preview-dm}

I passaggi principali per visualizzare in anteprima il file di estrazione sono i seguenti. Per ulteriori dettagli su come visualizzare in anteprima le consegne, consulta [questa sezione](../preview-test/preview-content.md).

1. Dalla pagina dei contenuti della consegna, puoi utilizzare **[!UICONTROL Simula contenuto]** per visualizzare in anteprima i contenuti personalizzati.

   ![Schermata che mostra l&#39;opzione Simula contenuto nella pagina del contenuto della consegna](assets/dm-simulate.png){zoomable="yes"}

1. Fai clic su **[!UICONTROL Aggiungi profili di test]** per selezionare uno o più profili e visualizzare in anteprima i relativi dati nel contenuto del file di estrazione.

1. Nel riquadro a destra, visualizza un’anteprima del file di estrazione, in cui gli elementi personalizzati vengono sostituiti dinamicamente con i dati del profilo selezionato.

   ![Schermata che mostra l&#39;anteprima del file di estrazione nel riquadro di destra](assets/dm-preview-right.png){zoomable="yes"}

## Inviare bozze {#test-dm}

Utilizzando **Adobe Campaign**, invia le bozze prima di distribuirle al pubblico principale. Questo passaggio convalida la consegna e identifica eventuali problemi. I destinatari del test rivedono elementi quali le impostazioni di personalizzazione, garantendo prestazioni ottimali e rilevando gli errori. Questo processo perfeziona e ottimizza il file di estrazione prima di raggiungere il pubblico principale.

Per le consegne di direct mailing, l’invio di bozze genera un campione del file di estrazione utilizzando i dati dei profili di test selezionati. Per accedervi, effettua le seguenti operazioni:

1. Dalla schermata Simula contenuto, fai clic sul pulsante **[!UICONTROL Invia bozza]** e segui gli stessi passaggi di qualsiasi tipo di consegna per inviare una bozza. [Scopri come inviare bozze](../preview-test/test-deliveries.md)

1. Una volta inviata la bozza, accedervi dal pulsante **[!UICONTROL Visualizza bozze]** o dall&#39;elenco delle consegne. [Scopri come accedere alle bozze inviate](../preview-test/test-deliveries.md#access-test-deliveries)

1. Nel dashboard di consegna della bozza, fai clic sul pulsante **[!UICONTROL Anteprima file]** per accedere all&#39;anteprima del file di estrazione.

   ![Schermata che mostra l&#39;opzione di anteprima file nel dashboard di consegna bozze](assets/dm-proof.png){zoomable="yes"}

   >[!NOTE]
   >
   >Nel file di anteprima vengono visualizzate solo le prime 100 righe.

## Inviare la consegna direct mail {#send-dm}

Una volta che la direct mailing è pronta per essere inviata ai clienti, invia la consegna per avviare l’estrazione dei dati nel file di estrazione specificato. Per farlo, segui questi passaggi:

1. Dopo aver progettato il contenuto del file di estrazione, fai clic su **[!UICONTROL Rivedi e invia]** dalla pagina **[!UICONTROL Consegna]**.

   ![Schermata che mostra l&#39;opzione di revisione e invio nella pagina di consegna](assets/dm-review-send.png){zoomable="yes"}

1. Fai clic su **[!UICONTROL Prepara]** e monitora l’avanzamento e le statistiche fornite.

   Se si verificano errori, fare riferimento al menu **[!UICONTROL Registri]** per informazioni dettagliate sull&#39;errore.

   ![Schermata che mostra l&#39;opzione di preparazione e il menu dei registri](assets/dm-prepare.png){zoomable="yes"}

1. Invia i messaggi facendo clic su **[!UICONTROL Invia]** per continuare con il processo di invio finale.

1. Confermare l&#39;azione di invio facendo clic su **[!UICONTROL Invia]**.

   Se la consegna della direct mailing è pianificata, fai clic sul pulsante **[!UICONTROL Invia come pianificato]**. Per ulteriori informazioni sulla pianificazione della consegna, consulta [questa sezione](../msg/gs-messages.md#schedule-the-delivery-sending).

Una volta inviata la consegna, il file di estrazione viene generato ed esportato automaticamente nella posizione specificata nell&#39;account esterno **[!UICONTROL Routing]** selezionato nelle [impostazioni avanzate](../advanced-settings/delivery-settings.md) del modello di consegna.

Tieni traccia dei dati KPI (Key Performance Indicator) dalla pagina di consegna e dei dati dal menu **[!UICONTROL Registri]**.

Inizia a misurare l’impatto del messaggio con i rapporti incorporati. [Ulteriori informazioni](../reporting/direct-mail.md)