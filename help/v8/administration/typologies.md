---
audience: end-user
title: Utilizzare le regole di business (tipologie)
description: Scopri come utilizzare le tipologie e le regole di tipologia per controllare, filtrare e monitorare l’invio delle consegne.
exl-id: 54fdd03a-e49d-4f22-b6d4-6055c8922e58
TQID: 'https://experienceleague.adobe.com/LUgINZylWuInxi4LabDWk5-xp6wAv01gsNYT8dnNdx8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '1533'
ht-degree: 24%
---
# Utilizzare le regole di business (tipologie) {#typologies}

>[!CONTEXTUALHELP]
>id="acw_business_rules"
>title="Tipologie e regole di tipologia"
>abstract="Le tipologie consentono di standardizzare le pratiche aziendali in tutte le consegne. Una tipologia è una raccolta di regole di tipologia che ti consentono di controllare, filtrare e assegnare priorità all’invio delle consegne. I profili che corrispondono ai criteri all’interno di una regola di tipologia sono esclusi dai tipi di pubblico della consegna durante la fase di preparazione."

>[!CONTEXTUALHELP]
>id="acw_business_rules_typology_rules_type"
>title="Filtro"
>abstract=" Sono disponibili due tipi di regole di tipologia: le regole di <br/><br/>**controllo** che garantiscono la qualità e la validità del messaggio prima dell’invio, ad esempio la visualizzazione del carattere, la lunghezza dell’SMS, il formato dell’indirizzo o l’abbreviazione dell’URL, e le regole di <br/><br/>**filtro** che escludono i segmenti del pubblico target in base a criteri specifici, ad esempio, età, posizione, Paese o numeri di telefono."

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come utilizzare le tipologie per raggruppare le regole business, creare tipologie e regole di tipologia e applicarle ai messaggi, in modo da controllare, filtrare e monitorare l&#39;invio delle consegne.

>[!ENDSHADEBOX]

## Informazioni sulle tipologie

Le tipologie consentono di standardizzare le pratiche aziendali in tutte le consegne. Una **tipologia** è una raccolta di **regole di tipologia** che consente di controllare, filtrare e assegnare priorità all&#39;invio delle consegne. I profili che corrispondono ai criteri all’interno di una regola di tipologia sono esclusi dai tipi di pubblico della consegna durante la fase di preparazione.

Le tipologie garantiscono che le consegne contengano sempre alcuni elementi, ad esempio un collegamento per l’annullamento dell’abbonamento o una riga dell’oggetto oppure regole di filtro per escludere i gruppi dal target previsto, ad esempio utenti non abbonati, concorrenti o clienti non fidelizzati.

Le tipologie sono accessibili tramite il menu **[!UICONTROL Amministrazione]** > **[!UICONTROL Regole aziendali]**. Da questa schermata, accedi a tutte le tipologie e alle regole di tipologia esistenti oppure creane di nuove in base alle tue esigenze.

![Elenco di regole business nell&#39;interfaccia](assets/business-rules-list.png)

>[!NOTE]
>
>Nell&#39;elenco **[!UICONTROL Regole di tipologia]** vengono visualizzate tutte le regole esistenti create finora nell&#39;interfaccia utente Web o nella console client. Tuttavia, nell&#39;interfaccia utente Web è possibile creare solo **regole di controllo** e **regole di filtro**. Per creare altri tipi di regole di tipologia, ad esempio regole di pressione o di capacità, utilizza la console client di Campaign v8. [Scopri come creare regole di tipologia nella console client](https://experienceleague.adobe.com/it/docs/campaign/automation/campaign-optimization/campaign-typologies){target="_blank"}

I passaggi principali per applicare le tipologie ai messaggi sono i seguenti:

1. [Crea una tipologia](#typology).
1. [Creare regole di tipologia](#typology-rule).
1. [Fai riferimento alle regole di tipologia nella tipologia](#add-rules).
1. [Applica la tipologia a un messaggio](#message).

## Creare una tipologia {#typology}

>[!CONTEXTUALHELP]
>id="acw_business_rules_typology_properties"
>title="Proprietà tipologia"
>abstract="Definisci le proprietà della tipologia ed espandi la sezione **[!UICONTROL Opzioni aggiuntive]** per accedere alle impostazioni avanzate. Utilizza il campo **[!UICONTROL Affinità IP]** per associare le affinità IP alle tipologie. Questo ti consente di controllare meglio il traffico SMTP in uscita, definendo quali indirizzi IP specifici possono essere utilizzati per ciascuna affinità."

>[!CONTEXTUALHELP]
>id="acw_business_rules_typology_ip_affinity"
>title="Affinità IP"
>abstract="La gestione delle affinità con gli indirizzi IP consente un migliore controllo del traffico SMTP in uscita associando diversi indirizzi IP a ciascun tipo di traffico in base alla tipologia della relativa azione di consegna."

Per creare una tipologia, segui questi passaggi:

1. Passa al menu **[!UICONTROL Regole aziendali]**, quindi seleziona la scheda **[!UICONTROL Tipologia]**.

1. Fai clic sul pulsante **[!UICONTROL Crea tipologia]** e immetti un **[!UICONTROL Etichetta]** per la tipologia.

1. Espandi la sezione **[!UICONTROL Opzioni aggiuntive]** per definire impostazioni avanzate, ad esempio il nome interno della tipologia, la cartella di archiviazione e la descrizione.

   ![Interfaccia per la creazione della tipologia](assets/business-rules-typology.png)

   >[!NOTE]
   >
   >Il campo **[!UICONTROL Affinità IP]** consente di associare le affinità IP alle tipologie. Questo consente un migliore controllo del traffico SMTP in uscita definendo quali indirizzi IP specifici possono essere utilizzati per ogni affinità. Ad esempio, puoi utilizzare un’affinità per paese o sottodominio. Puoi quindi creare una tipologia per paese e collegare ogni affinità alla tipologia corrispondente.

1. Fai clic su **[!UICONTROL Crea]** per confermare la creazione della tipologia.

Vengono aperti i dettagli della tipologia. Da questa schermata, fai riferimento direttamente alle regole di tipologia esistenti o crea nuove regole di tipologia a cui fare riferimento in un secondo momento:
* [Scopri come creare una regola di tipologia](#add-rules)
* [Scopri come fare riferimento alle regole in una tipologia](#add-rules)

## Creare una regola di tipologia {#typology-rule}

>[!CONTEXTUALHELP]
>id="acw_business_rules_typology_rules_properties"
>title="Proprietà regola di tipologia"
>abstract="Definisci le proprietà della regola di tipologia. Le regole di **Controllo** verificano la qualità e la validità del messaggio prima dell’invio, mentre le regole di **Filtro** escludono i segmenti del pubblico target in base a criteri specifici.<br/><br/>È inoltre possibile modificare l’ordine di esecuzione della regola per gestire la sequenza di esecuzione delle regole di tipologia, quando più regole dello stesso tipo vengono eseguite durante la stessa fase di elaborazione del messaggio."

Sono disponibili due tipi di regole di tipologia:

* **Controllo**: assicura la qualità e la validità del messaggio pre-invio, ad esempio la visualizzazione del carattere, la lunghezza dell&#39;SMS, il formato dell&#39;indirizzo o la riduzione dell&#39;URL. Queste regole vengono create utilizzando un’interfaccia di script per definire una logica complessa per i controlli e le modifiche del contenuto.

* **Filtro**: esclude segmenti del pubblico di destinazione in base a criteri specifici, ad esempio età, posizione, paese o numeri di telefono. Queste regole sono collegate a una dimensione di targeting.

>[!NOTE]
>
>Attualmente, è possibile creare dall&#39;interfaccia utente Web solo **regole di tipologia Controllo** e **Filtro**. Per creare altri tipi di regole, utilizza la console client. [Scopri come creare regole di tipologia nella console client](https://experienceleague.adobe.com/it/docs/campaign/automation/campaign-optimization/campaign-typologies){target="_blank"}

Per creare una regola di tipologia, effettua le seguenti operazioni:

1. Passa al menu **[!UICONTROL Regole aziendali]**, quindi seleziona la scheda **[!UICONTROL Regole di tipologia]**.

1. Fai clic sul pulsante **[!UICONTROL Crea regola di tipologia]**, quindi segui i passaggi descritti di seguito.

   ![Crea regola di tipologia](assets/business-rules-create-typo.png)

### Definisci le proprietà principali della regola {#properties}

>[!CONTEXTUALHELP]
>id="acw_business_rules_typology_rules_filtering"
>title="Filtro"
>abstract="Le regole di **filtro** escludono i segmenti del pubblico target in base a criteri specifici, ad esempio, età, posizione, Paese o numeri di telefono. Seleziona la dimensione targeting della regola di tipologia e fai clic sul pulsante **[!UICONTROL Aggiungi regole]** per accedere al query modeler e creare la regola."

>[!CONTEXTUALHELP]
>id="acw_business_rules_typology_rules_code"
>title="Codice"
>abstract="Le regole di **controllo** verificano la qualità e la validità del messaggio prima dell’invio, ad esempio, visualizzazione dei caratteri, lunghezza SMS, formato dell’indirizzo, abbreviazione dell’URL. Queste regole vengono create utilizzando il codice JavaScript."

Queste sono le proprietà principali da definire durante la creazione di una nuova regola di tipologia:

>[!BEGINTABS]

>[!TAB Regole di controllo]

1. Immetti un **[!UICONTROL Label]** per la regola.

   ![Crea regola di controllo](assets/business-rules-create-typo1.png)

1. La sezione **[!UICONTROL Opzioni aggiuntive]** consente di accedere a impostazioni avanzate, quali il nome interno della regola, l&#39;archiviazione delle cartelle e la descrizione. Puoi anche specificare quando la regola deve essere applicata e il relativo livello di avviso. Per ulteriori informazioni, espandi le sezioni seguenti.

   +++Fasi

   Specifica a quale punto del ciclo di vita della consegna verrà applicata la regola. Select il valore nell&#39;elenco a discesa **[!UICONTROL Fase]**:

   * **[!UICONTROL All&#39;inizio del targeting]**: impedisce l&#39;esecuzione del passaggio di personalizzazione in caso di errori.

   * **[!UICONTROL Dopo il targeting]**: esegui il Select di questa fase se devi conoscere il volume della destinazione per applicare la regola di controllo. Ad esempio, la regola di controllo **[!UICONTROL Verifica dimensione bozza]** si applica dopo ogni fase di targeting. Questa regola impedisce la personalizzazione dei messaggi se sono presenti troppi destinatari della bozza.

   * **[!UICONTROL All&#39;inizio della personalizzazione]**: Select questa fase se il controllo riguarda l&#39;approvazione della personalizzazione dei messaggi. La personalizzazione dei messaggi viene eseguita durante la fase di analisi.

   * **[!UICONTROL Al termine dell&#39;analisi]**: applica controlli che richiedono la personalizzazione completa dei messaggi.

   +++

   +++Livello

   Specifica il livello di avviso per la regola:

   * **[!UICONTROL Errore]**: arresta la preparazione del messaggio

   * **[!UICONTROL Avviso]**: visualizza un avviso nei registri di preparazione

   * **[!UICONTROL Informazioni]**: visualizza le informazioni nei registri di preparazione

   * **[!UICONTROL Dettagliato]**: visualizza le informazioni nei registri del server

   +++

1. Per creare il contenuto della regola, fare clic sul pulsante **Modifica codice** e immettere la logica per la regola utilizzando JavaScript. Nell’esempio seguente, viene creata una regola per visualizzare un avviso nei registri se la destinazione è vuota.

   ![Editor codice regola di controllo](assets/business-rules-code.png)

1. Fai clic su **Crea**.


>[!TAB Regole di filtro]

1. Immetti un **[!UICONTROL Label]** per la regola.

   ![Crea regola di filtro](assets/business-rules-create-typo2.png)

1. Espandere la sezione **[!UICONTROL Opzioni aggiuntive]** per accedere alle impostazioni avanzate, ad esempio il nome interno della regola, l&#39;archiviazione delle cartelle e la descrizione.

1. Per generare il contenuto della regola, seleziona la dimensione di targeting e fai clic sul pulsante **[!UICONTROL Aggiungi regole]** per definire i criteri di filtro utilizzando il [generatore di regole](../query/query-modeler-overview.md).

   ![Modellatore query regola filtro](assets/business-rules-query.png)

1. Fai clic su **Crea**

>[!ENDTABS]

### Definire le proprietà aggiuntive della regola {#add-properties}

Ora definiamo i parametri aggiuntivi. In questa schermata, puoi comunque modificare le proprietà principali precedentemente definite.

![Crea regola di filtro aggiuntiva](assets/business-rules-create-typo3.png)

1. Disattivare l&#39;opzione **[!UICONTROL Attivo]** se non si desidera che la regola sia attiva subito dopo la creazione.

1. Definisci l&#39;**[!UICONTROL ordine di esecuzione]** della regola.

   Per impostazione predefinita, l’ordine delle regole di tipologia è impostato su 50. Adatta questo valore per gestire la sequenza in cui le regole di tipologia verranno eseguite quando più regole dello stesso tipo vengono eseguite durante la stessa fase di elaborazione dei messaggi. Ad esempio, una regola di filtro con un ordine di esecuzione di 20 viene eseguita prima di una regola di filtro con un ordine di esecuzione di 30.

1. Select: **[!UICONTROL Canale]** da associare alla regola.

È ora possibile fare riferimento alla regola in una tipologia per applicarla ai messaggi.

## Fare riferimento alle regole di tipologia in una tipologia {#add-rules}

Per fare riferimento a una o più regole in una tipologia, effettua le seguenti operazioni:

1. Passa alla scheda **[!UICONTROL Tipologia]** e apri la tipologia in cui desideri fare riferimento alle regole.

1. Select la scheda **[!UICONTROL Regole di tipologia]** e fare clic sul pulsante **[!UICONTROL Aggiungi regole)]**.

   ![Aggiungi interfaccia regole di tipologia](assets/business-rules-reference.png)

1. Select una o più regole di tipologia da associare alla tipologia e confermare.

   ![Salva interfaccia regole di tipologia](assets/business-rules-typology-save.png)

1. Fai clic su **[!UICONTROL Salva]**.

Ora puoi applicare la tipologia ai messaggi. Al termine, tutte le regole di tipologia selezionate verranno eseguite per eseguire i controlli definiti.

## Applicare le tipologie ai messaggi {#message}

Per applicare una tipologia a un messaggio o a un modello di messaggio, selezionala nelle impostazioni del messaggio. [Scopri come configurare le impostazioni di consegna](../advanced-settings/delivery-settings.md#typology)

![Applica la tipologia all&#39;interfaccia dei messaggi](assets/business-rules-apply.png)

Una volta applicate, le regole di tipologia incluse nella tipologia vengono eseguite per verificare la validità della consegna durante la preparazione dei messaggi. I profili che corrispondono ai criteri all’interno di una regola di tipologia sono esclusi dai tipi di pubblico di consegna.