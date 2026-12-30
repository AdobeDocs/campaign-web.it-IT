---
title: Sfogliare e accedere agli schemi
description: Scopri come sfogliare e accedere agli schemi nell’interfaccia.
exl-id: deafd171-0a3f-4ba2-8fa4-09661d8cdb3e
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '564'
ht-degree: 3%
---
# Accedere e configurare gli schemi {#access}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come sfogliare gli schemi in Adobe Campaign, esaminarne i record di panoramica e database e aprire la definizione dello schermo, in modo da personalizzare la modalità di visualizzazione dei dati dello schema nell&#39;interfaccia.

>[!ENDSHADEBOX]

Gli schemi sono accessibili dal menu **[!UICONTROL Amministrazione]** > **[!UICONTROL Schemi]**.

![Schemi con la schermata dell&#39;elenco che mostra gli schemi e i filtri disponibili](assets/schemas-list.png)

Da questa schermata puoi visualizzare tutti gli schemi esistenti. I filtri sono disponibili per aiutarti a perfezionare l’elenco, ad esempio per visualizzare solo gli schemi modificabili.

Per aprire uno schema, selezionarne il nome. Viene visualizzata una vista di schema dettagliata.

![Schermata dei dettagli dello schema che mostra le proprietà e il contenuto dello schema](assets/schema-details.png)

## Panoramica dello schema {#overview}

La scheda **[!UICONTROL Panoramica]** fornisce una visualizzazione generale dello schema:

* Nella sezione **[!UICONTROL Proprietà]** vengono visualizzate informazioni chiave, ad esempio il nome dello schema, lo spazio dei nomi e il nome della tabella associata.

* La sezione **[!UICONTROL Definizione schema]** mostra i dettagli sulla definizione dello schema, inclusa la chiave primaria utilizzata per la riconciliazione dei dati e i relativi collegamenti ad altre tabelle.

  Fai clic sul pulsante **[!UICONTROL Anteprima schema]** per visualizzare i diversi campi e collegamenti che compongono lo schema. Questo consente di controllare la struttura completa di uno schema. Se lo schema è stato esteso con campi personalizzati, puoi visualizzarne tutte le estensioni.

* La sezione **[!UICONTROL Content]** visualizza il contenuto XML dello schema, consentendo di passare dall&#39;origine alla sintassi generata.

## Dati schema {#data}

La scheda **[!UICONTROL Dati]** fornisce informazioni sui dati dello schema.

![Scheda dati dello schema che mostra la struttura dati e gli attributi](assets/schemas-data.png)

## Personalizzare la visualizzazione dello schermo {#screen-def}

La definizione della schermata ti consente di configurare il modo in cui i campi dello schema vengono visualizzati e modificati nell’interfaccia. È possibile configurare le colonne predefinite per le visualizzazioni elenco, personalizzare i campi personalizzati da visualizzare nelle schermate di dettaglio, aggiungere elenchi di raccolta per visualizzare i dati correlati e organizzare i campi in sezioni con separatori e criteri di visibilità.

Per accedere alla definizione della schermata:

1. Accedi al menu **[!UICONTROL Schemi]** e individua gli schemi modificabili utilizzando i filtri.

   ![Schemi con la schermata dell&#39;elenco che mostra gli schemi e i filtri disponibili](assets/schemas-list2.png)

1. Select il nome dello schema nell&#39;elenco per aprirlo e fare clic sul pulsante **[!UICONTROL Screen edition]** nella visualizzazione dei dettagli dello schema per accedere alla definizione dello schermo.

   ![Schemi con la schermata dell&#39;elenco che mostra gli schemi e i filtri disponibili](assets/schemas-list3.png)

   I diversi elenchi consentono di riordinare gli elementi utilizzando le icone freccia su e freccia giù o trascinarli e rilasciarli. Per rimuovere gli elementi, fare clic sull&#39;icona del cestino su una riga specifica oppure selezionare **[!UICONTROL Elimina tutto]** dall&#39;icona con i puntini di sospensione.

   ![Sezione Generale definizione schermo](assets/schemas-general.png)

Dalla definizione della schermata, puoi effettuare le seguenti operazioni:

* [Configura colonne elenco predefinite](schemas-list-columns.md) - Configura quali colonne vengono visualizzate per impostazione predefinita nelle visualizzazioni elenco.
* [Aggiungi filtri personalizzati](schemas-custom-filters.md) - Aggiungi campi filtro ad accesso rapido nel riquadro dei filtri di una visualizzazione elenco.
* [Modifica campi personalizzati](schemas-custom-fields.md) - Configura i campi personalizzati da visualizzare nelle schermate di dettaglio e organizzali in sezioni.
* [Aggiungi elenchi raccolta](schemas-collection-lists.md) - Aggiungi elenchi raccolta per visualizzare i dati correlati nelle schermate del profilo.
* [Azioni di controllo sui dati](schemas-action-data.md) - Limita le azioni di creazione, modifica ed eliminazione per gli schemi personalizzati.

Per gli schemi che alimentano una o più voci nel menu di navigazione a sinistra, ad esempio **nms:delivery** o **xtk:workflow**, la definizione dello schermo visualizza anche una sezione **[!UICONTROL Accesso al pannello di navigazione laterale]**. Select la casella di controllo **[!UICONTROL Rimuovi accesso al menu per]** corrispondente a una voce di menu per nasconderla dal menu di navigazione a sinistra, per tutti gli utenti dell&#39;istanza, indipendentemente dai diritti di accesso individuali. Alcuni schemi generano diverse voci di menu: ad esempio, **nms:delivery** è condiviso dalle voci **[!UICONTROL Deliveries]** e **[!UICONTROL Transactional messages]**, pertanto per ciascuna di esse viene visualizzata una casella di controllo.
