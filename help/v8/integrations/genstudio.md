---
title: Utilizzare GenStudio for Performance Marketing in Adobe Campaign
description: Scopri come utilizzare GenStudio for Performance Marketing in Adobe Campaign
feature: Email Design
topic: Content Management, Artificial Intelligence
role: User
level: Beginner, Intermediate
exl-id: c22a44a8-e4e2-453a-9ca2-b80f7c0edc19
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
subfeature_v2:
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '596'
ht-degree: 9%
---
# Utilizzare GenStudio for Performance Marketing {#genstudio}

>[!CONTEXTUALHELP]
>id="ac_genstudio_button"
>title="Utilizzare un modello creato con GenStudio"
>abstract="Grazie all’integrazione diretta con Adobe GenStudio for Performance Marketing, puoi importare facilmente un modello GenStudio ottimizzato con la tecnologia dell’intelligenza artificiale di Adobe."

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come utilizzare l&#39;integrazione con [!DNL GenStudio for Performance Marketing], esportare un modello HTML da [!DNL Adobe Campaign] e importare le varianti di e-mail generate in una consegna, in modo che gli esperti di marketing tecnici e delle prestazioni possano collaborare alle e-mail nel brand.

>[!ENDSHADEBOX]

## Introduzione a GenStudio {#gs-genstudio}

[Adobe GenStudio for Performance Marketing](https://experienceleague.adobe.com/it/docs/genstudio-for-performance-marketing/user-guide/home){target="_blank"} è un&#39;applicazione IA-first generativa che consente ai team di marketing di creare annunci ed e-mail personalizzati per promuovere campagne di marketing personalizzate e di forte impatto, conformi agli standard del brand e conformi ai criteri aziendali. Sfruttando la tecnologia Adobe AI, fornisce una suite completa di strumenti che semplificano le complessità di creazione e gestione dei contenuti, consentendo ai creativi di concentrarsi sull’innovazione.

>[!AVAILABILITY]
>
>Questa funzionalità è disponibile solo per il canale e-mail.

Per migliorare l&#39;efficienza del marketing e mantenere la coerenza del brand, puoi integrare facilmente [!DNL **esperienze GenStudio for Performance Marketing**] con [!DNL **Adobe Campaign**]. Questo consente di sfruttare la creazione di contenuti basata sull&#39;intelligenza artificiale di [!DNL GenStudio] insieme alle funzionalità di orchestrazione avanzate di [!DNL Adobe Campaign].

>[!INFO]
>
>Per andare oltre, vedi questa [panoramica](https://business.adobe.com/it/products/genstudio-for-performance-marketing.html#watch-overview){target="_blank"} e una [demo](https://business.adobe.com/it/products/genstudio-for-performance-marketing.html#demo){target="_blank"} di [!DNL Adobe GenStudio for Performance Marketing].

## Utilizzare le funzionalità di GenStudio in Adobe Campaign {#use-genstudio}

L&#39;integrazione di [!DNL GenStudio for Performance Marketing] e [!DNL Adobe Campaign] consente agli addetti al marketing della tua azienda di collaborare meglio per semplificare i processi.

Ad esempio, un esperto di marketing tecnico, che utilizza [!DNL Adobe Campaign] per sviluppare e automatizzare campagne e-mail, può collaborare con un esperto di marketing delle prestazioni che crea contenuti utilizzando [!DNL GenStudio].

Con questa integrazione, entrambi possono collaborare per integrare facilmente i contenuti del brand da [!DNL GenStudio] a [!DNL Adobe Campaign], distribuendo e-mail coinvolgenti che mirano a segmenti di clienti specifici e stimolano le vendite.

### Esportare un modello di HTML da Adobe Campaign a GenStudio {#export-from-campaign-to-genstudio}

È innanzitutto possibile esportare un modello di HTML [!DNL Adobe Campaign] contenente le linee guida del brand in [!DNL GenStudio for Performance Marketing]. Segui i passaggi seguenti.

1. In [!DNL Adobe Campaign], accedere al contenuto dell&#39;e-mail. [Scopri come](../email/create-email.md#create-content)

1. In E-mail Designer, seleziona **[!UICONTROL Esporta HTML]** dal pulsante **[!UICONTROL Altro]**.

   ![](assets/genstudio-export-template.png){zoomable="yes"}

1. Carica questo modello esportato da HTML in [!DNL GenStudio for Performance Marketing]. <!--Make sure you detect the fields that the generative AI uses to insert content in order to create an actionable template.-->

   >[!NOTE]
   >
   >Scopri come caricare un modello di HTML in [!DNL GenStudio] nella sezione dedicata della [Guida utente di Adobe GenStudio for Performance Marketing](https://experienceleague.adobe.com/it/docs/genstudio-for-performance-marketing/user-guide/content/templates/use-templates#templates-from-ajo-and-marketo){target="_blank"}.<!--GenStudio doc to be updated with Campaign-->

1. In GenStudio, utilizza questo modello per creare diverse varianti di e-mail con prompt di IA e salvarle.

   >[!NOTE]
   >
   >Scopri come creare esperienze e-mail nella [sezione](https://experienceleague.adobe.com/it/docs/genstudio-for-performance-marketing/user-guide/create/create-email-experience){target="_blank"} dedicata a GenStudio.

### Sfruttare le esperienze GenStudio in Adobe Campaign {#leverage-genstudio-experiences}

Per sfruttare le varianti di e-mail [!DNL GenStudio] create importandole in [!DNL Adobe Campaign], attieniti alla procedura seguente.

1. In [!DNL Adobe Campaign], [crea una consegna e-mail](../email/create-email.md).

1. Nella dashboard della consegna e-mail, fai clic sul pulsante **[!UICONTROL Modifica contenuto]**. [Ulteriori informazioni](../email/create-email.md#create-content)

1. Nella home page di E-mail Designer, seleziona **[!UICONTROL Importa HTML]** e fai clic sul pulsante **[!UICONTROL Adobe GenStudio for Performance Marketing]**.

   ![](assets/genstudio-pem-import-email.png){zoomable="yes"}

1. Sfoglia le esperienze GenStudio per iniziare a creare i contenuti. Puoi filtrare le esperienze in base a diversi criteri, ad esempio prodotti, utenti tipo, marchi o persino colori.

   <!--![](assets/genstudio-filter-experiences.png){zoomable="yes"}-->

1. Select ha un&#39;esperienza e fai clic su **[!UICONTROL Usa]**.

   ![](assets/genstudio-use-experience.png){zoomable="yes"}

1. Select è la cartella in cui desideri importare l’esperienza GenStudio.

   ![](assets/genstudio-choose-destination.png){zoomable="yes"}

1. Il contenuto selezionato viene visualizzato in E-mail Designer.

   ![](assets/genstudio-email-content.png){zoomable="yes"}

   >[!NOTE]
   >
   >Le esperienze GenStudio [create da un [!DNL Adobe Campaign] modello](#export-from-ajo-to-genstudio) vengono importate direttamente nel Designer di posta elettronica. Le esperienze GenStudio create senza un modello [!DNL Adobe Campaign] vengono importate in [modalità di compatibilità](../email/existing-content.md).

   Utilizza gli [strumenti di modifica del contenuto e-mail](../email/create-email-content.md) e i [campi di personalizzazione](../personalization/personalize.md) per modificare l&#39;e-mail come desiderato. Salva il contenuto.

<!--Detail a use case with A/B testing to import other GenStudio variations and track how your tratments are performing.-->


<!--
## How-to video {#video}

Discover the process of exporting an email template from Adobe Campaign to GenStudio for Performance Marketing, crafting brand-compliant emails using the template in GenStudio, and importing them seamlessly back into Adobe Campaign.

>[!VIDEO](https://video.tv.adobe.com/v/3456057/?captions=ita&quality=12)
TO REPLACE WITH CAMPAIGN VIDEO WHEN/IF RELEASED
-->