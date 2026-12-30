---
audience: end-user
title: Utilizzare l’attività del flusso di lavoro Load file
description: Scopri come utilizzare l’attività del flusso di lavoro Load file
exl-id: 230177e2-1926-451a-8a66-0db962ada514
TQID: 'https://experienceleague.adobe.com/-7DovWUpzIiPRL7E-qtcD5wZ6EHg1BUA9VwJwNQo9A4'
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
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '1319'
ht-degree: 35%
---
# Attività Load file {#load-file}

>[!CONTEXTUALHELP]
>id="acw_orchestration_loadfile"
>title="Attività di caricamento file"
>abstract="L’attività **Carica file** è un’attività di **gestione dati**. Usa questa attività per utilizzare i dati memorizzati in un file esterno. I profili e i dati non vengono aggiunti al database, ma tutti i campi nel file di input sono disponibili per la personalizzazione, per l’aggiornamento dei profili o di qualsiasi altra tabella."

>[!CONTEXTUALHELP]
>id="acw_orchestration_loadfile_outboundtransition"
>title="Rifiuta la gestione della transizione in uscita"
>abstract="Rifiuta la gestione della transizione in uscita"

>[!CONTEXTUALHELP]
>id="acw_orchestration_loadfile_outboundtransition_reject"
>title="Rifiuta la gestione della transizione in uscita per i valori rifiutati"
>abstract="Rifiuta la gestione della transizione in uscita per i valori rifiutati"

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come configurare l&#39;importazione di un file esterno caricando un campione per definirne la struttura, selezionando l&#39;origine del file di destinazione e specificando come vengono gestiti gli errori di caricamento per inserire dati esterni nel flusso di lavoro.

>[!ENDSHADEBOX]

L’attività **Carica file** è un’attività di **gestione dati**. Utilizza questa attività per lavorare con profili e dati memorizzati in un file esterno. I profili e i dati non vengono aggiunti al database, ma tutti i campi nel file di input sono disponibili per [personalization](../../personalization/gs-personalization.md), per aggiornare profili o qualsiasi altra tabella.

>[!NOTE]
>Sono supportati i formati di file di testo (TXT) e i valori separati da virgole (CSV). La console Interfaccia utente Web consente di caricare i file fino a una dimensione massima di 50 MB. Nella console client, l’attività di caricamento dati ha un limite di 150 MB. [Ulteriori informazioni](https://experienceleague.adobe.com/docs/campaign-web/v8/wf/design-workflows/load-file.html?lang=it){target="_blank"}

Questa attività può essere utilizzata con un&#39;attività [Reconciliation](reconciliation.md) per collegare dati non identificati a risorse esistenti. Ad esempio, l&#39;attività **Load file** può essere inserita prima di un&#39;attività **Reconciliation** se si importano dati non standard nel database.

## Configurare l’attività Load file {#load-configuration}

La configurazione dell&#39;attività **Load file** prevede due passaggi. Innanzitutto, definisci la struttura del file prevista caricando un file di esempio. Al termine, specifica l’origine del file di cui verranno importati i dati. Segui i passaggi seguenti per configurare l’attività.

![Schermata di configurazione attività caricamento file flusso di lavoro](../assets/workflow-load-file.png)

### Configurare il file di esempio {#sample}

>[!CONTEXTUALHELP]
>id="acw_orchestration_loadfile_samplefile"
>title="File di esempio"
>abstract="Seleziona la struttura di file prevista caricando un file di esempio."

>[!CONTEXTUALHELP]
>id="acw_orchestration_loadfile_formatting"
>title="Formattazione per l’attività di caricamento file"
>abstract="Nella sezione **Formattazione**, specifica la formattazione del file per garantire che i dati vengano importati correttamente."

>[!CONTEXTUALHELP]
>id="acw_orchestration_loadfile_valueremapping"
>title="Rimappatura del valore per l’attività di caricamento file"
>abstract="Utilizza questa opzione per mappare valori specifici dai file caricati con nuovi valori. Ad esempio, se la colonna contiene i valori “True”/“False”, puoi aggiungere una mappatura per sostituire automaticamente tali valori con i caratteri “0”/“1”."

Segui questi passaggi per configurare il file di esempio utilizzato per definire la struttura di file prevista:

1. Aggiungi un&#39;attività **Load file** nel flusso di lavoro.

1. Select il file di esempio da utilizzare per definire la struttura di file prevista. A tale scopo, fare clic sul pulsante **File Select** nella sezione **[!UICONTROL File di esempio]** e selezionare il file locale da utilizzare.

   >[!NOTE]
   >
   >I dati del file di esempio sono utilizzati per la configurazione dell’attività, ma non vengono importati. Utilizza un file di esempio contenente pochi dati. Il formato del file deve essere allineato con questo [file di esempio](../../audience/file-audience.md#sample-file).

1. Viene visualizzata un&#39;anteprima del file di esempio, con un massimo di 30 righe.

1. Nell&#39;elenco a discesa **[!UICONTROL Tipo file]** specificare se il file utilizza colonne delimitate o colonne a larghezza fissa.

   ![Schermata Configurazione File Di Esempio](../assets/workflow-load-file-sample.png)

1. Per i tipi di file di colonne delimitate, utilizzare la sezione **Colonne** per configurare le proprietà di ogni colonna.

   +++Opzioni disponibili per le colonne di file

   * **[!UICONTROL Etichetta]**: etichetta da visualizzare per la colonna.
   * **[!UICONTROL Tipo di dati]**: tipo di dati contenuti nella colonna.
   * **[!UICONTROL Larghezza]** (tipo di dati stringa): numero massimo di caratteri da visualizzare nella colonna.
   * **[!UICONTROL Trasformazione dati]** (tipo di dati stringa): applica la trasformazione ai valori contenuti nella colonna.
   * **[!UICONTROL Gestione degli spazi vuoti]** (tipo di dati stringa): specificare come gestire gli spazi contenuti nella colonna.
   * **[!UICONTROL Separatori]** (tipi di dati data, ora, numero intero e numero): specificare i caratteri da utilizzare come separatori.
   * **[!UICONTROL Consenti valori NULL]**: specificare come gestire i valori vuoti nella colonna. Se è presente un valore vuoto, l’opzione &quot;Adobe Campaign default&quot; genera un errore.
   * **[!UICONTROL Errore durante l&#39;elaborazione]** (tipo di dati stringa): specificare il comportamento in caso di errori in una delle righe.
   * **[!UICONTROL Modifica del valore]**: questa opzione consente di mappare valori specifici con valori nuovi. Ad esempio, se la colonna contiene i valori “True”/“False”, puoi aggiungere una mappatura per sostituire automaticamente tali valori con i caratteri “0”/“1”.

   +++

1. Nella sezione **Formattazione**, specifica la formattazione del file per garantire che i dati vengano importati correttamente.

### Definire il file target da caricare {#target}

>[!CONTEXTUALHELP]
>id="acw_orchestration_loadfile_targetfile"
>title="File target per l’attività di caricamento file"
>abstract="Nella sezione **[!UICONTROL File target]**, specifica come recuperare il file da caricare sul server."

>[!CONTEXTUALHELP]
>id="acw_orchestration_loadfile_nameofthefile"
>title="Nome del file"
>abstract="Specifica il nome del campo da caricare sul server. Fai clic sull’icona **[!UICONTROL Apri finestra di dialogo per personalizzazione]** per sfruttare l’editor di espressioni, incluse le variabili evento, per calcolare il nome del file."

>[!CONTEXTUALHELP]
>id="acw_orchestration_loadfile_targetdb"
>title="Database di destinazione"
>abstract="Se stai accedendo a un’attività **[!UICONTROL Carica file]** che è già stata configurata nella console client, se hai configurato l’attività per caricare il file in un database esterno è disponibile un’ulteriore sezione **[!UICONTROL Database di destinazione]**."

>[!CONTEXTUALHELP]
>id="acw_orchestration_loadfile_command"
>title="Comando Carica file"
>abstract="L’abilitazione di comandi arbitrari per la pre-elaborazione rappresenta un problema di sicurezza. Disabilita l’opzione di sicurezza XtkSecurity_Disable_Preproc per forzare l’utilizzo di un elenco predefinito di comandi."

>[!CAUTION]
>
>Prima di caricare il file di destinazione, accertati che sia conforme alla formattazione del file di esempio. Eventuali discrepanze nel formato del file, nella struttura delle colonne o nel numero di colonne possono causare errori durante l’esecuzione del flusso di lavoro.

Per definire il file di destinazione da caricare, effettua le seguenti operazioni:

1. Nella sezione **[!UICONTROL File di destinazione]**, specifica l&#39;azione da eseguire durante il recupero del file da caricare sul server.

   * **[!UICONTROL Carica file dal computer locale]**: esegui il Select del file da caricare dal computer.

   * **[!UICONTROL Specificato nella transizione]**: carica il file specificato nella transizione in entrata in arrivo da un&#39;attività precedente, ad esempio **[!UICONTROL Trasferisci file]**.

   * **[!UICONTROL Pre-elabora il file]**: carica il file specificato nella transizione precedente e applica un comando di pre-elaborazione, ad esempio **[!UICONTROL Decompressione]** o **[!UICONTROL Decrittografia]**.

   * **[!UICONTROL Calcolato]**: carica il file il cui nome è specificato nel campo **[!UICONTROL Nome file]**. Fai clic sull’icona **[!UICONTROL Apri finestra di dialogo per personalizzazione]** per sfruttare l’editor di espressioni, incluse le variabili evento, per calcolare il nome del file.

   ![Schermata Configurazione File Di Destinazione](../assets/workflow-load-file-config.png)

   >[!NOTE]
   >
   >Se accedi a un&#39;attività **[!UICONTROL Load file]** che è già stata configurata nella console client, viene visualizzata un&#39;ulteriore sezione del **[!UICONTROL database di destinazione]** se hai configurato l&#39;attività per caricare il file in un database esterno. Ti consente di specificare se desideri caricare il file sul server Campaign o sul database esterno.

### Opzioni aggiuntive {#options}

>[!CONTEXTUALHELP]
>id="acw_orchestration_loadfile_rejectmgt"
>title="Rifiuta la gestione per l’attività di caricamento file"
>abstract="La sezione **Rifiuta gestione** , specifica il comportamento dell’attività in caso di errori. Puoi definire il numero massimo di errori da consentire e attivare/disattivare l’opzione **[!UICONTROL Mantieni i valori rifiutati in un file]** per scaricare sul server un file contenente gli errori che si sono verificati durante l’importazione."

>[!CONTEXTUALHELP]
>id="acw_orchestration_loadfile_delete"
>title="Elimina file dopo l’importazione"
>abstract="Attiva **Elimina file dopo l’importazione** per eliminare il file originale dal server dopo averlo importato."

1. Nella sezione **Rifiuta gestione**, specifica il comportamento dell&#39;attività in caso di errori:

   * Nel campo **[!UICONTROL Numero di errori consentiti]**, specifica il numero massimo di errori autorizzati durante l&#39;elaborazione del file da caricare. Ad esempio, se il valore è impostato su &quot;20&quot;, l’esecuzione del flusso di lavoro avrà esito negativo se si verificano più di 20 errori durante il caricamento del file.

   * Per mantenere gli errori che si sono verificati durante il caricamento del file, attivare l&#39;opzione **[!UICONTROL Mantieni rifiuti in un file]** e specificare il nome desiderato per il file nel campo **[!UICONTROL File di rifiuto]**.

     Dopo aver attivato questa opzione, dopo l’attività viene aggiunta una transizione di output aggiuntiva denominata &quot;Complemento&quot;. Qualsiasi errore che si verifica durante l&#39;importazione verrà memorizzato nel file specificato sul server.

1. Per eliminare il file caricato dal server dopo l&#39;esecuzione del flusso di lavoro, attiva l&#39;opzione **[!UICONTROL Elimina file dopo l&#39;importazione]**.

   ![Schermata di configurazione opzioni aggiuntive](../assets/workflow-load-file-options.png)

1. Fai clic su **Conferma** una volta che le impostazioni sono corrette.

## Esempio {#load-example}

Un esempio di un file esterno utilizzato con l&#39;attività **Reconciliation** è disponibile in [questa sezione](reconciliation.md#reconciliation-example).
