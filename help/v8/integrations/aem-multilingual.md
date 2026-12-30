---
audience: end-user
title: Creare e-mail multilingue con Adobe Experience Manager
description: Scopri come creare consegne e-mail multilingue utilizzando copie in lingua Adobe Experience Manager in Campaign Web.
feature: Email
topic: Content Management
role: User
level: Intermediate
exl-id: 6fc6ff43-ac7f-46c7-aa1a-9489ffc45423
TQID: 'https://experienceleague.adobe.com/t7jTgugTG9NOGwqQ9OMcRCrLcr83sTI5cu-O-iYQsRk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '564'
ht-degree: 3%
---
# Creare e-mail multilingue con Adobe Experience Manager {#aem-multilingual}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come soddisfare i prerequisiti per le copie in lingua Adobe Experience Manager, abilitare la distribuzione multilingue, creare varianti di contenuto in Campaign Web e gestire le lingue predefinite, in modo da poter inviare e-mail con contenuto in lingue diverse.

>[!ENDSHADEBOX]

L’integrazione di Adobe Experience Manager consente di creare consegne e-mail multilingue utilizzando copie in lingua Adobe Experience Manager. Questo consente di gestire varianti di contenuto in lingue diverse e di inviare e-mail personalizzate in base alle preferenze della lingua del destinatario.

## Prerequisiti {#prerequisites}

Prima di creare una consegna e-mail multilingue, assicurati di disporre di:

* Accesso a un’istanza di Adobe Experience Manager configurata per l’integrazione dell’interfaccia web di Adobe Campaign.
* Contenuto Adobe Experience Manager con copie per lingua già creato e approvato. Ulteriori informazioni sulla Creazione guidata copia in lingua nella [documentazione di Adobe Experience Manager](https://experienceleague.adobe.com/it/docs/experience-manager-cloud-service/content/sites/administering/reusing-content/translation/wizard)
* Modello di consegna e-mail configurato per ricevere contenuti Adobe Experience Manager. Consulta i passaggi descritti nella sezione [Abilitare la modalità multilingue](#enable-multilingual).

## Creare una consegna multilingue

Per creare una consegna e-mail multilingue, devi innanzitutto abilitare l’opzione multilingue nelle impostazioni di consegna. Il sistema rileva automaticamente le copie per lingua disponibili e consente di scegliere quali aggiungere.

### Abilita modalità multilingue {#enable-multilingual}

Crea una nuova consegna e abilita l’opzione multilingue nelle impostazioni avanzate.

1. Dal menu **[!UICONTROL Consegne]**, fai clic su **[!UICONTROL Crea consegna]**.

   ![](assets/lg-copy-1.png)

1. Select il modello **[!UICONTROL Email delivery con contenuto AEM]** e fai clic su **[!UICONTROL Create delivery]**.

   ![](assets/lg-copy-2.png)

1. Immetti un’etichetta per la consegna e configura il pubblico. [Ulteriori informazioni](../email/create-email.md)

1. Accedi alle **[!UICONTROL Impostazioni]** della consegna, quindi passa alla sezione **[!UICONTROL Avanzate]**.

1. Abilita l&#39;opzione **[!UICONTROL Abilita AEM multilingue]**.

   ![](assets/lg-copy-3.png)

1. Assicurati che:

   * **[!UICONTROL Modalità di modifica contenuto]** è impostata su **[!UICONTROL AEM]**.
   * È selezionato l&#39;account Adobe Experience Manager **[!UICONTROL esterno]** corretto.

1. Fai clic su **[!UICONTROL Salva e chiudi]**.

### Crea varianti di contenuto {#create-variants}

Select i contenuti Adobe Experience Manager e scegli le varianti di lingua da includere nella consegna.

1. Fare clic su **[!UICONTROL Modifica contenuto]**.

1. Select **[!UICONTROL Crea variante di contenuto]**.

   ![](assets/lg-copy-4.png)

1. Select il contenuto Adobe Experience Manager dall’elenco.

   ![](assets/lg-copy-5.png)

1. Il sistema rileva tutte le copie in lingua associate al contenuto selezionato (relazione padre-figlio). Ad esempio, se il contenuto Adobe Experience Manager presenta varianti in francese, tedesco e italiano, tutte le varianti sono disponibili per la selezione.

   Select le varianti di lingua che desideri includere nella consegna.

   ![](assets/lg-copy-6.png)

1. Fai clic su **[!UICONTROL Salva]**.

1. Esamina le varianti di lingua nell’editor dei contenuti. Ora puoi [gestire ogni variante singolarmente](#manage-variants) o procedere con [l&#39;invio della consegna](../monitor/prepare-send.md).

   ![](assets/lg-copy-7.png)

## Gestione varianti di lingua {#manage-variants}

Dopo aver creato le varianti di contenuto, puoi gestirle direttamente nella consegna:

1. Per impostare una lingua predefinita, accedere al menu avanzato per la variante scelta e selezionare **[!UICONTROL Imposta come predefinita]**. La lingua predefinita viene utilizzata quando le preferenze della lingua di un profilo non sono impostate o non corrispondono a nessuna variante disponibile.

   Fai clic su **[!UICONTROL Elimina]** per rimuovere qualsiasi variante dalla consegna.

   ![](assets/lg-copy-8.png)

1. Dal menu avanzato delle varianti di contenuto, fai clic su **[!UICONTROL Gestisci impostazioni internazionali]** per aggiungere altre impostazioni internazionali alla consegna.

   ![](assets/lg-copy-9.png)

1. Copie in altre lingue Select per includere altre varianti e fare clic su **[!UICONTROL Salva]**.

   ![](assets/lg-copy-11.png)

1. Se il contenuto viene aggiornato in Adobe Experience Manager, fare clic su **[!UICONTROL Aggiorna contenuto AEM]** per sincronizzare tutte le varianti con la versione più recente.

   ![](assets/lg-copy-10.png)

1. Fai clic su **[!UICONTROL Scollega contenuto AEM]** se desideri modificare il contenuto direttamente in Campaign o interrompere il collegamento con Adobe Experience Manager.

   >[!CAUTION]
   >
   >Dopo lo scollegamento, non è possibile aggiornare il contenuto da Adobe Experience Manager o creare nuove varianti. Il contenuto diventa indipendente da Adobe Experience Manager.
