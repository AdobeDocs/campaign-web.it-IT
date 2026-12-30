---
title: Branding
description: Scopri come assegnare il tuo marchio
audience: administration
context-tags: branding,overview;branding,main
role: Admin
level: Experienced
exl-id: 8f6a5255-0245-497b-880f-d91ea82ee19e
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '701'
ht-degree: 12%
---
# Assegnare il brand {#branding-assign}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come collegare un brand a un modello di consegna, assegnare un brand a una singola consegna e controllare il branding per i messaggi transazionali, in modo che i tuoi messaggi utilizzino i dati del brand configurato.

>[!ENDSHADEBOX]

## Collegare un brand a un modello {#linking-a-brand-to-a-template}

Per utilizzare i parametri definiti per un brand, questo deve essere collegato a un modello di consegna. A tal fine, devi creare o modificare un modello.

Il modello verrà collegato al brand. Nell’editor e-mail, gli elementi come l’**Email address of default sender**, **Default sender name** o **Logo** utilizzeranno i dati del brand configurato.

>[!BEGINTABS]

>[!TAB Adobe Campaign Web]

Per creare un modello di consegna, puoi duplicare un modello incorporato, convertire una consegna esistente in un modello o creare un modello di consegna da zero. [Ulteriori informazioni](../../msg/delivery-template.md)

Una volta creato il modello, puoi collegarlo a un brand. Per eseguire questa operazione:

1. Passa alla scheda **[!UICONTROL Modelli]** dal menu a sinistra **[!UICONTROL Consegne]** e seleziona un modello di consegna.

   ![](assets/branding_assign_web_1.png)

1. Fare clic su **[!UICONTROL Impostazioni]**.

   ![](assets/branding_assign_web_2.png)

1. Dalla scheda **[!UICONTROL Consegna]**, accedi al campo **[!UICONTROL Branding]** e seleziona il brand da collegare al modello.

   ![](assets/branding_assign_web_3.png)

1. Conferma la selezione e salva il modello.

Ora puoi utilizzare questo modello per inviare le consegne.

>[!TAB Adobe Campaign V8]

Per creare un modello di consegna, puoi duplicare un modello incorporato, convertire una consegna esistente in un modello o creare un modello di consegna da zero. [Ulteriori informazioni](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/create-templates.html?lang=it)

Una volta creato il modello, puoi collegarlo a un brand. Per eseguire questa operazione:

1. Cerca **[!UICONTROL Risorse]** `>` **[!UICONTROL Modelli]** `>` **[!UICONTROL Modelli di consegna]** in Adobe Campaign Explorer.

1. Select un modello di consegna o duplicarne uno esistente.

   ![](assets/branding_assign_V8_1.png)

1. Accedi a **[!UICONTROL Proprietà]** del modello di consegna selezionato.

   ![](assets/branding_assign_V8_2.png)

1. Dalla scheda **[!UICONTROL Generale]**, seleziona il tuo marchio dal menu a discesa **[!UICONTROL Marchio]**.

   ![](assets/branding_assign_V8_3.png)

1. Una volta configurata, selezionare **OK**.

Ora puoi utilizzare questo modello per inviare le consegne.

>[!ENDTABS]

## Assegnare un brand alla consegna {#assigning-a-brand-to-an-email}

>[!BEGINTABS]

>[!TAB Adobe Campaign Web]

Per creare una nuova consegna autonoma, segui i passaggi indicati di seguito.

1. Passa al menu **[!UICONTROL Consegne]** nella barra a sinistra e fai clic sul pulsante **[!UICONTROL Crea consegna]**.

   ![](assets/branding_assign_web_4.png)

1. Select Email or Push notification come canale e scegli un modello di consegna dall’elenco.

1. Fai clic sul pulsante **[!UICONTROL Crea una consegna]** per confermare.

1. Nella pagina **[!UICONTROL Proprietà]**, fare clic su **[!UICONTROL Impostazioni]**.

   ![](assets/branding_assign_web_5.png)

1. Dalla scheda **[!UICONTROL Consegna]**, accedi al campo **[!UICONTROL Branding]**.

   ![](assets/branding_assign_web_6.png)

1. Select il brand da collegare al modello.

   ![](assets/branding_assign_web_7.png)

1. Personalizza ulteriormente le consegne. Per ulteriori informazioni sulla creazione di un&#39;e-mail, consulta la sezione [Creare la prima e-mail](../../email/create-email.md).

>[!TAB Adobe Campaign V8]

Per creare una nuova consegna autonoma, segui i passaggi indicati di seguito.

1. Per creare una nuova consegna, passa alla scheda **[!UICONTROL Campagne]**.

1. Fai clic su **[!UICONTROL Consegne]** e fai clic sul pulsante **[!UICONTROL Crea]** sopra l&#39;elenco delle consegne esistenti.

   ![](assets/branding_assign_V8_4.png)

1. Select è un modello di consegna.

1. Accedi a **[!UICONTROL Proprietà]** del modello di consegna selezionato.

   ![](assets/branding_assign_V8_5.png)

1. Dalla scheda **[!UICONTROL Generale]**, seleziona il tuo marchio dal menu a discesa **[!UICONTROL Marchio]**.

   ![](assets/branding_assign_V8_6.png)

1. Una volta configurata, selezionare **OK**.

1. Personalizza ulteriormente le consegne. Per ulteriori informazioni sulla creazione di un&#39;e-mail, consulta la sezione [Progettare e inviare e-mail](../../email/create-email.md).

1. Puoi anche aggiungere informazioni sul marchio con i campi di personalizzazione. Passa a **[!UICONTROL Branding]** e seleziona i blocchi di personalizzazione relativi al brand che desideri inserire (ad esempio nome del brand, URL del logo, URL del sito Web, informazioni sul mittente e così via).

>[!ENDTABS]


## Controllare il branding associato ai messaggi transazionali {#check-branding-transactional}

>[!IMPORTANT]
>
>Questa sezione si applica solo alla messaggistica transazionale (Centro messaggi).
>
>Anche se le funzionalità transazionali sono disponibili nell’interfaccia utente di Campaign Web, i passaggi di verifica riportati di seguito devono essere eseguiti nella console client di Campaign v8 (istanza di controllo).

Le consegne transazionali sincronizzate dalle istanze di esecuzione in tempo reale (RT) all’istanza di controllo non replicano proprietà quali l’indirizzamento o il branding. Queste consegne sincronizzate vengono generate settimanalmente dallo stesso modello per ripristinare gli indicatori di consegna nell’istanza di controllo.

Per questo motivo, nell’istanza di controllo viene visualizzato il brand predefinito. Le impostazioni effettive del brand e di indirizzamento utilizzate durante l’esecuzione del messaggio sono definite nel modello di messaggio transazionale nell’istanza di controllo.

Per verificare quale brand è stato utilizzato per un messaggio transazionale:

1. Identificare il nome interno del modello transazionale pubblicato in tempo reale, ad esempio `TransactionalMessaging4768`.

   ![](assets/branding-transactional.png)

1. Nell&#39;istanza di controllo, cercare questo nome interno in **Modelli di messaggi transazionali**.

   ![](assets/branding-transactional2.png)

1. Apri il modello per visualizzare il brand e altre proprietà correlate.
