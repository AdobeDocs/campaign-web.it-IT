---
title: Gestire le mappature target
description: Scopri come gestire le mappature di destinazione.
exl-id: 144d5650-9632-4af3-b64e-f6e81503a621
TQID: 'https://experienceleague.adobe.com/z1xVr4EklA-E-ftQfChptYCaC0zYrdY0Ykr-cDI8sM8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '952'
ht-degree: 9%
---
# Gestire le mappature target {#target-mappings}

>[!CONTEXTUALHELP]
>id="acw_targetmapping_list"
>title="Mappature target "
>abstract="Mappature target"

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come utilizzare le mappature di destinazione che collegano i canali di comunicazione ai dati dei destinatari, controllare le mappature esistenti e creare una nuova mappatura, in modo da eseguire il targeting della popolazione che soddisfa le tue esigenze.

>[!ENDSHADEBOX]

## Informazioni sulle mappature di destinazione {#about}

Ogni canale di comunicazione utilizza una mappatura target predefinita per eseguire il targeting dei propri destinatari. Ad esempio, per impostazione predefinita, i modelli di consegna e-mail e SMS sono destinati a **[!UICONTROL Destinatari]**. La mappatura di destinazione utilizza pertanto i campi della tabella **nms:recipient**. Per le notifiche push, il mapping di destinazione predefinito è **Applicazioni sottoscrittore (nms:appSubscriptionRcp)**, che è collegato alla tabella dei destinatari.

I mapping di destinazione sono accessibili dal menu **[!UICONTROL Amministrazione]** > **[!UICONTROL Mapping di destinazione]**. Da questa schermata, puoi accedere ai dettagli su ogni mappatura di destinazione o crearne di nuove in base alle tue esigenze.

![La schermata dell&#39;elenco delle mappature di destinazione mostra le mappature disponibili](assets/target-mappings-list.png)

Per ulteriori informazioni sui mapping di destinazione incorporati forniti con Adobe Campaign, consulta la [documentazione della console client di Campaign v8](https://experienceleague.adobe.com/docs/campaign/campaign-v8/audience/add-profiles/target-mappings.html?lang=it){target="_blank"}.

## Creare una mappatura target {#create-mapping}

>[!CONTEXTUALHELP]
>id="acw_targetmapping_properties"
>title="Proprietà mappatura target"
>abstract="La sezione **[!UICONTROL Proprietà]** ti consente di definire impostazioni generiche per mappatura e popolazione target."

>[!CONTEXTUALHELP]
>id="acw_targetmapping_mapping"
>title="Mappatura target"
>abstract="La sezione **[!UICONTROL Mappatura]** ti consente di identificare gli attributi dallo schema della mappatura target da utilizzare per i vari campi dell’indirizzo di consegna."

>[!CONTEXTUALHELP]
>id="acw_targetmapping_denylist"
>title="Elenco Bloccati mappatura target"
>abstract="Elenco Bloccati mappatura target"

>[!CONTEXTUALHELP]
>id="acw_targetmapping_storage"
>title="Archiviazione mappatura target"
>abstract="La sezione **[!UICONTROL Archiviazione]** ti consente di identificare dove devono essere archiviati i registri."

Per creare una nuova mappatura di destinazione, accedere al menu **[!UICONTROL Amministrazione]** > **[!UICONTROL Mappature di destinazione]**. Fai clic sul pulsante **[!UICONTROL Crea mappatura]**, quindi segui i passaggi descritti nelle sezioni seguenti.

1. Nella sezione **[!UICONTROL Proprietà]** immettere un **[!UICONTROL Etichetta]** per la mappatura di destinazione.

1. Espandi la sezione **[!UICONTROL Opzioni aggiuntive]** per definire impostazioni avanzate, ad esempio il nome interno della mappatura di destinazione, la cartella di archiviazione e la descrizione.

1. Abilita l&#39;opzione **[!UICONTROL Mappatura target per applicazioni mobili]** se esegui il targeting dei destinatari di applicazioni mobili.

   ![Schermata delle proprietà delle mappature di destinazione che mostra le opzioni di popolazione](assets/target-mappings-properties0.png)

   Quindi puoi effettuare le seguenti operazioni:

   * Lascia vuoto il campo **[!UICONTROL Schema delle applicazioni in abbonamento esistenti]**. Adobe Campaign genera automaticamente lo schema di archiviazione richiesto, in base al modello del destinatario. È possibile utilizzare **[!UICONTROL Specificare campi aggiuntivi]** per aggiungere campi personalizzati allo schema generato.
   * Select è uno schema di applicazione per sottoscrittori esistente. In questo caso, **[!UICONTROL Specificare campi aggiuntivi]** è disabilitato, poiché lo schema esiste già e i campi **[!UICONTROL Dimensione filtro]** e **[!UICONTROL Dimensione targeting]** vengono compilati automaticamente in base allo schema selezionato.

   Le mappature di destinazione per dispositivi mobili utilizzano sempre i propri schemi di archiviazione dedicati, con i registri di esclusione memorizzati separatamente. L&#39;opzione **[!UICONTROL Esclusioni]**, descritta nella sezione **[!UICONTROL Archiviazione]** di seguito, non è applicabile alle mappature di destinazione per dispositivi mobili.

   >[!NOTE]
   >
   >Il suffisso dello schema non può contenere spazi.

1. Select la popolazione target. Puoi effettuare le seguenti operazioni:

   * **[!UICONTROL Utilizza direttamente la dimensione di targeting]**: Select la dimensione da targetizzare direttamente dall&#39;elenco delle dimensioni disponibili.
   * **[!UICONTROL Utilizza dati collegati]**: inizia da una dimensione di targeting (ad esempio sottoscrizioni), quindi passa alla dimensione di targeting di cui desideri eseguire il targeting (ad esempio destinatari).

   ![Schermata delle proprietà delle mappature di destinazione che mostra le opzioni di popolazione](assets/target-mappings-properties.png)

1. Se la dimensione selezionata non è già utilizzata da una mappatura di destinazione esistente, è necessario creare schemi per memorizzare i registri. Sono disponibili opzioni aggiuntive nella sezione **[!UICONTROL Archiviazione]**. Espandi la sezione seguente per ulteriori dettagli.

   +++Opzioni di archiviazione per le nuove dimensioni di targeting

   1. **[!UICONTROL Spazio dei nomi]**: identifica lo spazio dei nomi che verrà utilizzato per creare i registri.
   1. **[!UICONTROL Suffisso dello schema dell&#39;estensione]**: specificare un suffisso per il nuovo schema.

      Nell’esempio seguente, il nome del registro di trasmissione sarà &quot;cusbroadlogSupplier&quot;.

      ![Esempio di opzioni di archiviazione per le nuove dimensioni di targeting](assets/target-mappings-new.png)

   1. **[!UICONTROL Registri di consegna]**: attiva le opzioni in questa sezione per arricchire i registri di invio con un campo del codice segmento o un campo contenente l&#39;indirizzo IP di consegna. Ad esempio, salva un codice di segmento calcolato durante il flusso di lavoro nei registri di invio per perfezionare il target in un secondo momento. Questo consente di eseguire il targeting di profili con questo codice di segmento specifico.

   1. **[!UICONTROL Esclusioni]**: specifica come memorizzare i registri di esclusioni.

   1. **[!UICONTROL Registri di tracciamento]**: attiva l&#39;opzione **[!UICONTROL Genera uno schema per il tracciamento]** per generare uno schema di archiviazione per i registri di tracciamento.

   +++

1. Utilizza la sezione **[!UICONTROL Mapping]** per identificare gli attributi dallo schema della mappatura di destinazione da utilizzare per ciascun campo dell&#39;indirizzo di consegna. Per ogni campo, seleziona l’attributo desiderato da mappare. Puoi anche creare un’espressione per identificare il campo. Ad esempio, applicare una funzione più bassa all&#39;attributo address.

   ![Sezione di mappatura che mostra la selezione degli attributi per i campi dell&#39;indirizzo di consegna](assets/target-mappings-mapping.png)

1. Quando la mappatura di destinazione è pronta, fai clic sul pulsante **[!UICONTROL Crea]**. Il sistema crea automaticamente la mappatura di destinazione e tutti gli schemi correlati per i registri.

Una volta creata la mappatura di destinazione, sullo schermo vengono visualizzate due sezioni aggiuntive:

* **[!UICONTROL in corso]**: questa sezione ti consente di identificare gli attributi dallo schema della mappatura di destinazione da utilizzare per i Inserisce nell&#39;elenco Bloccati di.

  ![Sezione di in cui è visualizzata la selezione dell&#39;attributo](assets/target-mappings-denylisting.png)

* **[!UICONTROL Archiviazione]**: questa sezione ti consente di identificare le tabelle da utilizzare per archiviare i registri.

  ![Sezione di archiviazione che mostra le opzioni della tabella per i registri](assets/target-mappings-storage.png)

  * **[!UICONTROL Schema messaggio]**: identifica lo schema da utilizzare per memorizzare i registri di invio.
  * **[!UICONTROL Messaggi esclusi]**: specifica come gestire l&#39;archiviazione dei registri di consegna ed esclusione.

    * **[!UICONTROL Memorizza esclusioni e messaggi nella stessa tabella]**
    * **[!UICONTROL Archivia solo i messaggi]**: non archiviare le esclusioni.
    * **[!UICONTROL Memorizzare esclusioni e messaggi in tabelle separate]**: Select lo schema da utilizzare per memorizzare i registri di esclusione nel campo **[!UICONTROL Schema di rifiuto]**.

  * **[!UICONTROL Registri di tracciamento]**: scegli dove memorizzare i registri di tracciamento e l&#39;origine del traffico predefinita.
  * **[!UICONTROL Campi aggiuntivi]**: specifica un elenco di campi aggiuntivi da archiviare nei registri di consegna. Questi campi possono memorizzare in modo permanente le informazioni sui singoli membri della destinazione (ad esempio, `recipient/@firstName`) o memorizzare i dati aggiuntivi calcolati durante il flusso di lavoro (ad esempio, `[targetData/@offeCode]`).

    A tale scopo, selezionare **[!UICONTROL Aggiungi campo]**. Identifica le informazioni da salvare nel campo **[!UICONTROL Source]** e l&#39;attributo da utilizzare nei registri di invio per salvare tali informazioni nel campo **[!UICONTROL Destination]**.

    ![Sezione campi aggiuntivi che mostra le opzioni per la memorizzazione di dati aggiuntivi](assets/target-mappings-additional.png){width="50%" zoomable="yes"}