---
title: Creare e pubblicare schemi
description: Scopri come creare, estendere e pubblicare schemi.
exl-id: 1da53fe0-1d64-4907-ba06-206f69e83d7c
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '573'
ht-degree: 1%
---
# Creare e pubblicare schemi {#create-publish}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come creare o estendere gli schemi, definire l&#39;edizione dello schermo e pubblicare le modifiche allo schema con una voce di navigazione, in modo che i dati personalizzati vengano sincronizzati con il database e raggiungibili in Adobe Campaign.

>[!ENDSHADEBOX]

## Creare e gestire gli schemi {#create-schemas}

È possibile creare nuovi schemi, estendere gli schemi esistenti e accedere a database esterni.

### Creare o estendere uno schema {#create-new}

Per creare o estendere uno schema:

1. Passa a **[!UICONTROL Amministrazione]** > **[!UICONTROL Schemi]**.
1. Fare clic su **[!UICONTROL Crea schema]**.

   ![Finestra di dialogo per creazione schema](assets/schemas-create1.png)

1. Immettere uno spazio dei nomi per lo schema, ad esempio `cus` per gli schemi personalizzati.
1. Immetti un nome e un’etichetta univoci e scegli se desideri creare un nuovo schema o estenderne uno esistente.

1. Fai clic su **[!UICONTROL Crea]**.
   ![Finestra di dialogo per creazione schema](assets/schemas-create2.png)

Lo schema viene creato e viene visualizzata la struttura dello schema generata.

Per impostazione predefinita, lo schema è vuoto. Ora devi aggiungere i campi da includere nello schema utilizzando l’editor schema:

1. Fai clic sull&#39;icona della matita nella sezione **[!UICONTROL Contenuto]** della schermata dei dettagli dello schema.
1. Aggiungi gli elementi necessari. Di seguito è riportato un esempio di struttura di schema personalizzata:

   ![Finestra di dialogo per creazione schema](assets/schemas-create3.png)

1. Fai clic sul pulsante **[!UICONTROL Controlla]** per verificare la struttura XML dello schema prima di salvarlo. Gli errori identificati vengono visualizzati nella parte inferiore della schermata, ad esempio &quot;Formato XML non valido&quot;.

   ![Errori nella finestra di dialogo per la creazione dello schema](assets/schemas-create3bis.png)

1. Correggi eventuali errori, quindi salva le modifiche per generare lo schema.

### Definire l’edizione dello schermo {#define-attributes}

Dopo aver creato lo schema, è necessario definire l’edizione dello schermo.

Per ulteriori informazioni sulla schermata di definizione dello schermo e su come accedervi, fare riferimento alla sezione [Accedere alla definizione dello schermo](schemas-browse-access.md#screen-def).

Nel nostro esempio, aggiungiamo semplicemente due campi personalizzati:

1. Fare clic sul pulsante **[!UICONTROL Screen edition]** nella visualizzazione dei dettagli dello schema per accedere alla definizione dello schermo.

1. Fai clic sull&#39;icona con i puntini di sospensione sopra la tabella **[!UICONTROL Elenco di campi personalizzati]** e scegli **[!UICONTROL Attributi Select]**.
1. Select i campi personalizzati da aggiungere e confermare.

   ![Finestra di dialogo per creazione schema](assets/schemas-create4.png)

## Pubblicare e sincronizzare gli schemi {#publish}

Dopo aver creato o modificato uno schema, è necessario pubblicarlo per sincronizzarlo con la struttura fisica del database.

### Pubblica modifiche schema {#publish-changes}

>[!CAUTION]
>
>La pubblicazione delle modifiche allo schema modifica la struttura del database. Assicurati di comprendere l’impatto di queste modifiche prima di confermare la pubblicazione.

Per pubblicare le modifiche allo schema:

1. Passa a **[!UICONTROL Amministrazione]** > **[!UICONTROL Schemi]** per accedere all&#39;elenco degli schemi.
1. Fai clic su **[!UICONTROL Pubblicazione]** e conferma.

   ![Finestra di dialogo per la pubblicazione dello schema che mostra le modifiche da applicare](assets/schemas-publish1.png)

1. Select, nell’elenco, indica lo schema che desideri sincronizzare.

   ![Finestra di dialogo per la pubblicazione dello schema che mostra le modifiche da applicare](assets/schemas-publish2.png)

1. Verificare lo script SQL che verrà eseguito per aggiornare la struttura del database.
1. Fai clic su **[!UICONTROL Pubblica]** e conferma per continuare con la pubblicazione.

>[!NOTE]
>
>Il processo può richiedere un po’ di tempo a seconda delle dimensioni del database e della complessità delle modifiche.

### Creare una voce di navigazione {#navigation}

Dopo aver pubblicato uno schema personalizzato, puoi creare una voce di navigazione in Esplora risorse per accedere ai dati personalizzati:

1. Passa al menu **[!UICONTROL Explorer]** e seleziona la cartella in cui vuoi inserire lo schema personalizzato.
1. Fai clic sull&#39;icona con i puntini di sospensione e fai clic su **[!UICONTROL Crea nuova cartella]**.
   ![Creazione voce di navigazione per schema personalizzato](assets/schemas-publish3.png)
1. Aggiungi un&#39;etichetta e scegli lo schema nel campo **[!UICONTROL Tipo cartella]**.
   ![Creazione voce di navigazione per schema personalizzato](assets/schemas-publish5.png)
1. Lo schema personalizzato sarà ora accessibile dalla visualizzazione **[!UICONTROL Explorer]**.

Dalla nuova cartella, puoi:

* Visualizza l’elenco dei record nello schema personalizzato.
* Crea nuovi record.
* Modifica ed elimina i record esistenti.
* Personalizzare le colonne da visualizzare per impostazione predefinita nella vista a elenco.
