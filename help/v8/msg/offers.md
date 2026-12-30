---
audience: end-user
title: Aggiungere offerte ai messaggi
description: Scopri come aggiungere e inviare offerte
exl-id: abc3c36d-d475-4474-b4fe-685cf23ff89d
TQID: 'https://experienceleague.adobe.com/aAihPctzpv-wOectPp1y1qntZBX9rH5MqT1e0OLD4uA'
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
source-wordcount: '842'
ht-degree: 40%
---
# Aggiungere offerte ai messaggi {#offers-content}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come configurare le offerte per proporle e inserirle nella consegna in modo da poter presentare offerte rilevanti ai destinatari direttamente dall&#39;interfaccia utente Web di Campaign senza passare alla console client.

>[!ENDSHADEBOX]

Puoi aggiungere offerte alle consegne direttamente dall’interfaccia utente web di Campaign. Queste offerte sono disponibili dal menu a sinistra **Offerte**, che consente di accedere all&#39;elenco delle offerte.

Dall’interfaccia web di Campaign, puoi anche creare e gestire direttamente ambienti di offerta, spazi di offerta e offerte, senza passare alla console client. [Ulteriori informazioni](../offers/gs-offer-management.md).

Per le configurazioni avanzate, consulta la [documentazione di Campaign v8](https://experienceleague.adobe.com/docs/campaign/campaign-v8/offers/interaction.html?lang=it){target="_blank"}.

I passaggi per inviare le offerte con una consegna sono i seguenti:

1. [Configurare le offerte da proporre](#configure)
1. [Inserire le offerte nella consegna](#insert)

## Configurare le offerte da proporre {#configure}

>[!CONTEXTUALHELP]
>id="acw_deliveries_email_offers_settings"
>title="Definire i parametri delle offerte"
>abstract="Configura le offerte da proporre ai destinatari definendo uno spazio delle offerte, facoltativamente una categoria e un tema, e specifica il numero di offerte da inserire nella consegna."

>[!CONTEXTUALHELP]
>id="acw_deliveries_email_offers_advanced_settings"
>title="Impostare le impostazioni avanzate delle offerte"
>abstract="Puoi abilitare l’esclusione dei destinatari per i quali non vi sono sufficienti offerte idonee e scegliere come verrà elaborato il messaggio nel caso in cui una delle proposte non esista."

Adobe Campaign consente di rispondere in tempo reale durante un’interazione con un determinato contatto proponendo una o più offerte specifiche. Queste offerte possono essere semplici messaggi di comunicazione, offerte speciali su uno o più prodotti o un servizio.

Per selezionare le offerte da aggiungere alla consegna, segui i passaggi indicati di seguito.

1. Fai clic su **[!UICONTROL Configura le offerte]** dalla schermata di modifica del contenuto della consegna.

   ![Schermata che mostra il pulsante di impostazione dell&#39;offerta nella schermata dell&#39;edizione del contenuto della consegna](assets/offer-setup.png){zoomable="yes"}

1. Configura le offerte da proporre ai destinatari.

   Innanzitutto, seleziona lo **[!UICONTROL spazio dell&#39;offerta]** che corrisponde al tuo ambiente delle offerte. Scopri come creare uno spazio delle offerte direttamente dall’interfaccia utente web di Campaign in questa [sezione](../offers/offer-space.md).

   ![Schermata che mostra la selezione dello spazio dell&#39;offerta nel contenuto per la creazione dell&#39;offerta](assets/offer-create-content.png){zoomable="yes"}

1. Per perfezionare le offerte scelte dal motore, seleziona la **[!UICONTROL Categoria offerta]** in base alla quale ordinare le offerte.

   Quando si seleziona una cartella, tutte le sottocartelle vengono incluse automaticamente e non possono essere rimosse. Tieni presente che l’interfaccia di [!DNL Campaign] non riflette questo comportamento.

   >[!NOTE]
   >
   >Se non viene specificata alcuna categoria, il motore di offerte prenderà in considerazione tutte le offerte contenute nell’ambiente, a meno che non venga selezionato un **[!UICONTROL Tema offerta]**.

1. (Facoltativo) Inserisci un tema per filtrare le categorie. I temi sono parole chiave definite a monte nelle categorie. Agiscono da filtro e perfezionano il numero di offerte da presentare selezionandole in un set di categorie.

1. Utilizza il campo **[!UICONTROL Proposte]** per specificare il numero di offerte da inserire nella consegna.

1. Se necessario, seleziona l’opzione **[!UICONTROL Escludi destinatari non idonei]**.

   Questa opzione consente di attivare o disattivare l’esclusione dei destinatari per i quali non vi sono sufficienti offerte idonee:

   * Se l’opzione è abilitata, i destinatari che non hanno abbastanza proposte vengono esclusi dalla consegna.
   * Se l’opzione è disabilitata, questi destinatari non vengono esclusi, ma non possono avere il numero richiesto di proposte.

1. Se necessario, seleziona l’opzione **[!UICONTROL Nascondi tutto se non è selezionata alcuna offerta]**.

   Questa opzione consente di scegliere la modalità di elaborazione del messaggio nel caso in cui una delle proposte non esista:

   * Se l’opzione è abilitata, la rappresentazione della proposta mancante non viene visualizzata e nel messaggio relativo a questa proposta non viene visualizzato alcun contenuto.
   * Se l’opzione è disabilitata, il messaggio viene annullato durante l’invio e i destinatari non possono più ricevere messaggi.

Dopo aver configurato le offerte da proporre nella consegna, puoi inserirle nel contenuto della consegna.

## Inserire offerte nella consegna {#insert}

Le offerte possono essere aggiunte alla consegna utilizzando l&#39;[editor espressioni](../personalization/gs-personalization.md#access). Possono essere inserite nella riga dell’oggetto o nel corpo della consegna.

>[!CAUTION]
>
>Prima di inserire un’offerta in una consegna, assicurati di aver [configurato quale offerta proporre con tale consegna](#configure).

Per inserire un’offerta tramite l’editor di espressioni, segui la procedura riportata di seguito.

1. Accedi all’oggetto o al contenuto di una consegna.

1. Posiziona il cursore nel punto in cui desideri inserire l’offerta e apri l’editor di espressioni utilizzando l’icona di personalizzazione.

   ![Schermata che mostra l&#39;icona di personalizzazione utilizzata per aprire l&#39;editor espressioni](assets/offer-insert-perso-icon.png){zoomable="yes"}

1. Seleziona il menu **[!UICONTROL Proposte]**. Le proposte disponibili vengono visualizzate nell’elenco.

   >[!NOTE]
   >
   >Il numero di proposte viene definito quando si [configurano le offerte](#configure) per la consegna corrente.

1. Definisci ogni proposta utilizzando i campi di personalizzazione, le funzioni di rendering o gli attributi di offerta disponibili.

   ![Schermata che mostra un&#39;offerta inserita nel contenuto della consegna](assets/offer-inserted.png){zoomable="yes"}

   >[!NOTE]
   >
   >Il numero di proposte disponibili dipende dal modo in cui viene configurata la chiamata del motore e il loro ordine dipende dalla priorità delle offerte. Ulteriori informazioni sono disponibili nella [documentazione di Campaign v8 (console client)](https://experienceleague.adobe.com/docs/campaign/campaign-v8/offers/interaction-best-practices.html?lang=it){target="_blank"}.

1. Salva le modifiche.

1. Completa il contenuto, verifica e invia la consegna. [Ulteriori informazioni](gs-messages.md).

Ora, quando un destinatario riceve la consegna, viene visualizzata l’offerta giusta a quel profilo specifico.