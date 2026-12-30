---
title: Creare profili di test in Campaign
description: Scopri come creare e gestire i profili di test in Adobe Campaign
feature: Audiences, Profiles, Seed Address, Proofs
role: User
level: Beginner
exl-id: d372713d-3024-46a1-b62e-f271b8ac829f
TQID: 'https://experienceleague.adobe.com/EVKNvanXqgwtYSwwUXDbZGu-h-Oc1WoU-nBQT0jvkW0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: f852274f-9e3d-5d58-ae48-3ec2fd81baf0
    internal-label: Seed Address
  - id: 458b98fa-9d41-55f3-9c8e-3aeb5c95457a
    internal-label: Proofs
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '682'
ht-degree: 14%
---
# Creare e gestire profili di test {#create-test-profiles}

>[!CONTEXTUALHELP]
>id="acw_recipients_testprofiles_menu"
>title="Creare profili di test"
>abstract="I profili di test sono destinatari aggiuntivi che ti consentono di visualizzare in anteprima e testare la personalizzazione e il rendering prima di inviare i messaggi. Puoi selezionare un profilo di test quando visualizzi l’anteprima del contenuto di un messaggio e inviare bozze ai profili di test per controllare e convalidare il contenuto e le impostazioni del messaggio."

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come accedere e gestire i profili di test, creare profili con informazioni di contatto controllate e utilizzarli per visualizzare in anteprima la personalizzazione e ricevere bozze, in modo da poter convalidare i messaggi prima di inviarli al tuo pubblico.

>[!ENDSHADEBOX]

I profili di test vengono utilizzati per inviare bozze e convalidare il contenuto e le impostazioni del messaggio. Questi profili sono destinatari aggiuntivi che ti consentono di visualizzare in anteprima e testare la personalizzazione e il rendering prima di inviare i messaggi. Puoi selezionare un profilo di test durante l’anteprima di un messaggio e inviare bozze ai profili di test per controllare e convalidare il contenuto e le impostazioni del messaggio.

➡️ [Guarda un video su questa funzione](#video)

<!--Learn more about test profiles in the [Campaign v8 (client console) documentation](https://experienceleague.adobe.com/docs/campaign/campaign-v8/audience/add-profiles/test-profiles.html?lang=it){target="_blank"}.-->

I passaggi per inviare bozze ai profili di test sono descritti in [questa sezione](../preview-test/test-deliveries.md#test-profiles).

>[!NOTE]
>
>* I profili di test vengono creati come indirizzi di seed nella console Client.
>
>* I profili di test vengono automaticamente esclusi dai rapporti sulle seguenti statistiche di consegna: **[!UICONTROL Clic]**, **[!UICONTROL Aperture]**, **[!UICONTROL Annullamenti abbonamenti]**.

## Accedere e gestire i profili di test {#access-test-profiles}

Per accedere all&#39;elenco dei profili di test, seleziona **[!UICONTROL Gestione clienti]** > **[!UICONTROL Profili]** dal menu a sinistra e fai clic sulla scheda **[!UICONTROL Profili di test]**.

![Visualizzazione elenco profili di test](assets/test-profile-list.png){zoomable="yes"}

* Puoi filtrare in base a una [cartella](../get-started/permissions.md#folders) specifica utilizzando l&#39;elenco a discesa oppure aggiungere regole utilizzando [modellatore query](../query/query-modeler-overview.md).

  ![Filtri elenco profili di test](assets/test-profile-list-filters.png){zoomable="yes"}

* Puoi duplicare qualsiasi profilo di test e aggiornarlo in base alle esigenze. I passaggi per modificare un profilo di test sono gli stessi di quando [si crea un profilo di test](#create-test-profile).

* Per eliminare un profilo di test, selezionare l&#39;opzione corrispondente dal menu **[!UICONTROL Altre azioni]**.

  ![Elimina opzione profilo di test](assets/test-profile-list-delete.png){zoomable="yes"}

* Per modificare un profilo di test, fai clic sull’elemento desiderato dall’elenco. I passaggi per modificare un profilo di test sono gli stessi di quando [si crea un profilo di test](#create-test-profile).

Puoi anche accedere ai profili di test tramite la visualizzazione **[!UICONTROL Explorer]** dal nodo **[!UICONTROL Risorse]** > **[!UICONTROL Gestione campagne]** > **[!UICONTROL Indirizzi seed]**.

Da qui è possibile sfogliare, creare e gestire cartelle o sottocartelle, nonché verificare le autorizzazioni associate. [Scopri come creare le cartelle](../get-started/permissions.md#folders)

![Visualizzazione cartelle profili di test](assets/test-profiles-folders.png){zoomable="yes"}

Dalla visualizzazione **[!UICONTROL Explorer]**, è inoltre possibile filtrare, eliminare, modificare e [creare](#create-test-profile) profili di test.

## Creare un profilo di test {#create-test-profile}

>[!CONTEXTUALHELP]
>id="acw_recipients_testprofiles_additionaldata"
>title="Dati aggiuntivi dei profili di test"
>abstract="Immetti i dati di personalizzazione utilizzati per le consegne create nei flussi di lavoro di gestione dati a cui desideri assegnare un valore specifico."

Per creare un profilo di test, effettua le seguenti operazioni:

1. Selezionare **[!UICONTROL Gestione clienti]** > **[!UICONTROL Profili]** e selezionare la scheda **[!UICONTROL Profili di test]**.

1. Fare clic sul pulsante **[!UICONTROL Crea profilo di test]**.

   ![Pulsante Crea profilo di test](assets/test-profile-create.png){zoomable="yes"}

1. Compila i dettagli del profilo di test, se necessario. <!--Most of the fields are the same as when creating profiles. [Learn more]-->

   ![Modulo dettagli profilo di test](assets/test-profile-details.png){zoomable="yes"}

   >[!NOTE]
   >
   >Il campo **[!UICONTROL Etichetta]** viene compilato automaticamente con il nome e il cognome definiti.

1. Per impostazione predefinita, i profili di test sono archiviati nella cartella **[!UICONTROL Indirizzi seed]**. Puoi modificarlo navigando nella posizione desiderata. [Scopri come utilizzare le cartelle](../get-started/permissions.md#folders)

   <!--![](assets/test-profile-folder.png){zoomable="yes"}-->

<!--
You do not need to enter all fields of each tab when creating a seed address. Missing personalization elements are entered randomly during delivery analysis. (Not valid?)
-->

1. Nella sezione **[!UICONTROL Informazioni di contatto]** immettere l&#39;indirizzo di posta elettronica e altri dati rilevanti. L’indirizzo e-mail viene visualizzato tra parentesi dopo l’etichetta del profilo di test.

   ![Sezione informazioni di contatto](assets/test-profile-address.png){zoomable="yes"}

1. Se si seleziona la casella di controllo **[!UICONTROL Non contattare più (tramite alcun canale)]**, il profilo di test è in fase di inserisco nell&#39;elenco Bloccati di test di. Tale destinatario non è più destinatario di alcun canale (e-mail, SMS, ecc.).

1. Nella scheda **[!UICONTROL Dati aggiuntivi]**, immetti i dati di personalizzazione utilizzati per le consegne create nei flussi di lavoro di gestione dei dati e a cui desideri assegnare un valore specifico. [Ulteriori informazioni sui workflow](../workflows/gs-workflows.md)

   ![Scheda Dati Aggiuntivi](assets/test-profile-additional-data.png){zoomable="yes"}

   Verificare che siano stati definiti dati di destinazione aggiuntivi con un alias che inizia con &#39;@&#39; nell&#39;attività del flusso di lavoro **[!UICONTROL Arricchimento]**. In caso contrario, non puoi utilizzarlo correttamente con gli indirizzi seed nell’attività di consegna. [Ulteriori informazioni sull&#39;attività Enrichment](../workflows/activities/enrichment.md)

1. Fai clic sul pulsante **[!UICONTROL Salva]**.

Il profilo di test appena creato è ora pronto per essere utilizzato per inviare una bozza. [Ulteriori informazioni](../preview-test/test-deliveries.md#test-profiles)

<!--Use test profiles in Direct mail? cf v7/v8-->

## Video dimostrativo {#video}

Scopri come creare e gestire i profili di test utilizzando l’interfaccia utente web di Campaign.

>[!VIDEO](https://video.tv.adobe.com/v/3442903?captions=ita&quality=12)