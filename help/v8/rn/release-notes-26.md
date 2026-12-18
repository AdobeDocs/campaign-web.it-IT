---
title: Note sulla versione precedente dell’interfaccia utente di Campaign Web v8
description: Versioni 2026 dell’interfaccia utente di Campaign Web
exl-id: 40735c57-94ae-4646-8c3d-68197569fbd4
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '2286'
ht-degree: 98%
---
# Note sulla versione 2026 {#2026-release}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come utilizzare gli aggiornamenti dell&#39;interfaccia utente web di Adobe Campaign 2026, a partire dall&#39;attività del flusso di lavoro Approvazione, dai controlli di tracciamento aperti e dalla visualizzazione elenco programmi dedicata, per beneficiare di ogni versione.

>[!ENDSHADEBOX]

In questa pagina sono elencate tutte le modifiche e i miglioramenti disponibili con le **versioni 2026**. Le note sulla versione più recenti sono disponibili in [questa pagina](release-notes.md).

## Versione di agosto 2026 {#26-8-release}

_18 agosto 2026_

### Nuove funzioni {#26-8-features}

<table>
<thead>
<tr>
<th><strong>Attività del flusso di lavoro di approvazione</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>L’attività del flusso di lavoro <strong>Approvazione</strong>, in precedenza disponibile solo nella console client, è ora disponibile nell’interfaccia utente web di Campaign. Assegna l’attività a un gruppo o a un singolo operatore, personalizza il titolo e il messaggio della notifica e definisci le possibili risposte (ad esempio Sì/No) come rami di output.</p>
<p>Per ulteriori informazioni, consulta la <a href="../workflows/activities/approval.md">documentazione dettagliata</a>.</p>
</td>
</tr>
</tbody>
</table>

### Miglioramenti {#26-8-improvements}

* **Tracciamento aperture**: ora puoi abilitare o disabilitare il tracciamento delle aperture direttamente dall’interfaccia utente web di Campaign. Questo ti consente di rispettare le normative sulla protezione dei dati. [Ulteriori informazioni](../advanced-settings/delivery-settings.md#tracking-tab)
* **Vista a elenco dei programmi**: i programmi sono ora elencati in una vista dedicata, simile a quella delle campagne, delle consegne e dei flussi di lavoro. Ora puoi sfogliare i programmi esistenti e crearne di nuovi direttamente da questa vista. [Ulteriori informazioni](../administration/plans-programs.md#create-program)
* **Configurazione dello schema personalizzato**: nella sezione **Dati azione**, ora puoi disabilitare l’azione **Duplica** sui record di uno schema personalizzato. [Ulteriori informazioni](../administration/schemas-action-data.md#action-data)
* **Filtri personalizzati**: nell’editor dello schema, ora puoi limitare i valori disponibili nel selettore per un filtro personalizzato di tipo collegamento, mediante la nuova finestra di dialogo **Impostazioni collegamento**. [Ulteriori informazioni](../administration/schemas-custom-filters.md#settings)
* **Convalida degli schemi**: ora con il nuovo pulsante **Convalida** puoi convalidare la struttura di uno schema direttamente dall’editor dello schema. [Ulteriori informazioni](../administration/schemas-create-publish.md#create-new)
* **Sicurezza delle cartelle**: le azioni disponibili in una cartella sono ora gestite in modo coerente dai diritti dell’operatore, corrispondenti al comportamento della console client. [Ulteriori informazioni](../get-started/work-with-folders.md#about-folders).
  <!--* **Workflow and delivery templates (only msf???)**: When creating a new workflow or delivery, you must now explicitly select a template. A default template is no longer applied automatically.-->

## Versione di luglio 2026 {#26-7-release}

_28 luglio 2026_

### Nuove funzioni {#26-7-features}

<table>
<thead>
<tr>
<th><strong>Gestione delle offerte</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Ora puoi gestire le offerte end-to-end direttamente dall’interfaccia utente web di Campaign. Configura gli ambienti e gli spazi delle offerte, crea le categorie e il catalogo delle offerte, crea le offerte con regole di idoneità e pesi di priorità, quindi approvale e implementale per l’utilizzo nelle consegne. Le configurazioni avanzate rimangono disponibili nella console client.</p>
<p>Per ulteriori informazioni, consulta la <a href="../offers/gs-offer-management.md">documentazione dettagliata</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Configurazione del brand</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Gli amministratori tecnici ora possono creare e configurare i brand direttamente dall’interfaccia utente web di Campaign, senza utilizzare la console client. Tutte le impostazioni del brand, tra cui identità, sottodominio e protocolli, parametri dell’intestazione e-mail e parametri di tracciamento URL, sono ora disponibili nell’interfaccia utente Web.</p>
<p>Per ulteriori informazioni, consulta la <a href="../administration/branding/branding-configure.md">documentazione dettagliata</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Risorse pubbliche in E-mail designer</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Quando aggiungi immagini alle e-mail, ora puoi selezionare le <strong>risorse pubbliche</strong>. Questo ti consente di scegliere un’immagine già disponibile nell’istanza di Adobe Campaign, ad esempio un file precedentemente importato in E-mail designer o una risorsa pubblica caricata dalla console client.</p>
<p>Per ulteriori informazioni, consulta la <a href="../email/content-components.md#image">documentazione dettagliata</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Attività del flusso di lavoro di caricamento dati (RDBMS)</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>L’attività <strong>Caricamento dati (RDBMS)</strong> è ora disponibile nell’interfaccia utente web di Campaign. Utilizza questa attività per caricare i dati nel flusso di lavoro direttamente da un database relazionale esterno. I dati estratti sono disponibili in tutto il flusso di lavoro e possono essere utilizzati per il targeting, l’arricchimento o un’ulteriore elaborazione dei dati.</p>
<p>Per ulteriori informazioni, consulta la <a href="../workflows/activities/data-loading-rdbms.md">documentazione dettagliata</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Pagine JavaScript dinamiche</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Le pagine JavaScript dinamiche (JSSP) consentono di creare pagine lato server che generano contenuti dinamici durante l’accesso tramite un URL; ad esempio API personalizzate, esportazioni o logica dell’applicazione web. Ora puoi creare, modificare, duplicare ed eliminare queste pagine direttamente dall’interfaccia utente web di Campaign.</p>
<p>Per ulteriori informazioni, consulta la <a href="../administration/dynamic-javascript-pages.md">documentazione dettagliata</a>.</p>
</td>
</tr>
</tbody>
</table>

### Miglioramenti {#26-7-improvements}

* Sono stati apportati i seguenti miglioramenti alla **configurazione dello schema personalizzato**:
  * La nuova sezione **Dati azione** ti consente di limitare le azioni disponibili sui record di uno schema personalizzato, indipendentemente dalle regole di sicurezza configurate sulle singole cartelle. [Ulteriori informazioni](../administration/schemas-action-data.md)
  * Sono stati aggiunti **filtri personalizzati** nella sezione **Configurazione elenco inventario**. Consentono di scegliere gli attributi da visualizzare come campi di accesso rapido nel riquadro dei filtri della vista a elenco. [Ulteriori informazioni](../administration/schemas-custom-filters.md)

* Sono stati apportati i seguenti miglioramenti ai **flussi di lavoro**:
  * L’eliminazione di un’attività del flusso di lavoro è ora più flessibile. Quando l’attività presenta attività successive, puoi scegliere di eliminarle tutte, eliminare solo l’attività selezionata oppure eliminarla mantenendo le attività successive in un nuovo ramo. [Ulteriori informazioni](../workflows/orchestrate-activities.md#delete-activity)
  * Ora puoi disconnettere una transizione tra due attività del flusso di lavoro senza eliminarle. Questo consente di riorganizzare un diagramma del flusso di lavoro, ad esempio per mettere temporaneamente da parte un gruppo di attività che desideri conservare, senza doverle eliminare e ricreare. [Ulteriori informazioni](../workflows/orchestrate-activities.md#disconnect-transition)
  * Attorno all’area di lavoro del flusso di lavoro sono ora visualizzate barre di scorrimento orizzontali e verticali, che consentono di spostarti tra flussi di lavoro di grandi dimensioni trascinando direttamente la vista sull’area desiderata. [Ulteriori informazioni](../workflows/orchestrate-activities.md)
  * Quando salvi, avvi o riavvii un flusso di lavoro, ora viene visualizzato un avviso se un altro utente ha modificato il flusso di lavoro nell’interfaccia utente web o nella console client da quando lo hai aperto. Puoi scegliere di sostituire le altre modifiche con le tue, ricaricare il flusso di lavoro per ottenere la versione più recente o annullare.

* **Indirizzo e-mail mittente**: ora puoi limitare il campo **E-mail “Da”** delle consegne a un elenco predefinito di indirizzi, utilizzando l’opzione **NmsDelivery_senderAddressMask**. [Ulteriori informazioni](../administration/options.md#restrict-sender-address)
* Sono stati migliorati i **messaggi di errore di accesso**: quando un tentativo di accesso non riesce, l’interfaccia utente web mostra ora un messaggio di errore più specifico per diversi scenari (ad esempio, quando all’utente non è assegnata alcuna area di sicurezza o il relativo indirizzo IP è limitato).

## Versione di giugno 2026 {#26-6-release}

_16 giugno 2026_

### Miglioramenti {#26-6-improvements}

<!--
* Technical administrators can now create and configure brands directly from the Campaign Web User Interface, without using the Client Console. All brand settings, including identity, subdmain and protocols, email header parameters and URL tracking parameters, are now available in the Web UI. <!-- [Learn more](../administration/branding/branding-configure.md)
-->

* Ora puoi esportare dati da qualsiasi schermata dell’elenco, inclusi i registri di tracciamento. Trova il tuo elenco e fai semplicemente clic sul pulsante di esportazione. L’esportazione include le righe attualmente caricate e tiene conto delle colonne visualizzate sullo schermo e di eventuali ricerche o filtri attivi. [Ulteriori informazioni](../get-started/list-filters.md)

* Le attività del flusso di lavoro **Deduplica** e **Termina** ora supportano più transizioni in entrata. Quando è disponibile più di una transizione in entrata, utilizza la sezione **Set da unire** nell’attività
proprietà dell’attività per selezionare le transizioni da connettere. Ulteriori informazioni sono disponibili in queste pagine: [Deduplica](../workflows/activities/deduplication.md), [Fine](../workflows/activities/end.md)

* I parametri avanzati sono ora esposti nella sezione **Dati di arricchimento** delle attività del flusso di lavoro **Genera pubblico** (tipo di query) e **Arricchimento**. Questi parametri consentono di ottimizzare la creazione dei dati di arricchimento, inclusi il raggruppamento, la deduplica, la gestione delle chiavi primarie e i dati degli eventi in entrata. [Ulteriori informazioni](../workflows/activities/enrichment.md)

<!--
* Delivery templates now allow you to define a time zone in the Schedule settings.
-->

## Versione di aprile 2026 {#26-4-release}

_29 aprile, 2026_

### Miglioramento {#26-4-improvement}

La sezione **Dati di arricchimento** è ora disponibile nell’attività del flusso di lavoro **Crea pubblico** (tipo di query). Puoi visualizzare, aggiungere, modificare e rimuovere **dati aggiuntivi** direttamente dall’interfaccia utente web di Campaign. Come nell’attività **Arricchimento**, è possibile aggiungere attributi di arricchimento singoli, collegamenti alle raccolte ed espressioni.

[Ulteriori informazioni](../workflows/activities/build-audience.md)

## Versione di marzo 2026 {#26-3-release}

_Marzo_ 24, 2026_

### Nuove funzioni {#26-3-features}

<table>
<thead>
<tr>
<th><strong>Authoring dello schema (GA)</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>La funzione di authoring dello schema è ora disponibile per tutta la clientela (GA). Questa funzionalità consente di creare e gestire gli schemi direttamente dall’interfaccia utente web di Campaign. Puoi creare nuove tabelle, estendere gli schemi esistenti e creare moduli personalizzati. Puoi definire strutture di dati personalizzate per supportare specifiche esigenze di business senza che sia necessario l’accesso alla console client.</p>
<p>Per ulteriori informazioni, consulta la <a href="../administration/schemas.md">documentazione dettagliata</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Temi in E-mail designer (LA)</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>I temi forniscono una migliore esperienza di authoring per le e-mail consentendoti di definire stili di tema riutilizzabili che soddisfino le linee guida del tuo brand. Ora puoi utilizzare le variabili tema nei frammenti, garantendo così uno stile coerente nei diversi modelli e-mail. Questa funzione consente di creare e-mail più rapidamente con moduli preimpostati che riprendono elementi di contenuto quali titoli, descrizioni, immagini e collegamenti, mantenendo al contempo la coerenza del brand.</p>
<p>Nota: questa funzionalità è disponibile solo per un set di organizzazioni (disponibilità limitata) e verrà implementata globalmente in una versione futura.</p>
<p>Per ulteriori informazioni, consulta la <a href="../email/apply-email-themes.md">documentazione dettagliata</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Integrazione di modelli Firefly personalizzati e modelli di generazione di immagini di terze parti</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Abilita l’integrazione diretta con modelli Firefly standard e personalizzati, nonché con modelli di immagini di terze parti approvati, per usufruire di maggiore flessibilità, controllo e allineamento al brand durante la generazione delle immagini.</p>
<p>Scegli il modello giusto per le tue esigenze:</p>
<ul><li> <strong>Modello Adobe</strong> (basato su Firefly Image Model 4) per la generazione immediata di immagini senza configurazione aggiuntiva</li><li> <strong>Modello partner</strong> (basato su Gemini 2.5 Flash) per funzionalità specializzate</li><li><strong>Modelli personalizzati</strong> (modelli specifici del brand basati sulle tue risorse) per la generazione di prodotti in linea con il brand che sono allineati con precisione all’identità del brand, allo stile e alle linee guida visive.</li></ul>
<p>Per ulteriori informazioni, consulta la <a href="../content/generative-models.md">documentazione dettagliata</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Attività di consegna automatizzata</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>
<p>L’attività del flusso di lavoro <strong>Consegna automatizzata</strong> è ora disponibile nella palette del flusso di lavoro. Puoi utilizzarla per creare o eseguire azioni di consegna (preparare, inviare una bozza, preparare e avviare, ecc.) direttamente all’interno del flusso di lavoro. Seleziona una consegna esistente creata all’esterno del flusso di lavoro per riutilizzarla a ogni esecuzione, oppure crea una nuova consegna da un modello a ogni esecuzione dell’attività.</p>
<p><img src="assets/do-not-localize/workflow-automated-delivery.gif"/></p>
<p>Per ulteriori informazioni, consulta la <a href="../workflows/activities/automated-delivery.md">documentazione dettagliata.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Più rami del flusso di lavoro e attività di unione</strong><br/></th>
</tr>
</thead>
<tbody>
<tr>
<td>

<p>Ora sono supportati <strong>più rami</strong>. Invece di utilizzare un <strong>fork</strong>, puoi fare clic su <strong>Aggiungi ramo</strong> sulla barra degli strumenti. È stata migliorata anche l’attività <strong>AND-join</strong>. Si tratta ora di un’attività di <strong>unione</strong> generica che ti consente di scegliere tra le opzioni di unione AND e OR.</p>
<p><img src="assets/do-not-localize/workflow-branches-join.gif"/></p>
<p>Per ulteriori informazioni, consulta la le pagine della documentazione <a href="../workflows/orchestrate-activities.md#toolbar">Orchestrare le attività</a> e <a href="../workflows/activities/join.md">Unione</a>.</p>
</td>
</tr>
</tbody>
</table>

### Miglioramenti {#26-3-improvements}

* È stata aggiunta l’attività del flusso di lavoro **Inizio** per migliorare la compatibilità con la console client. Questa attività è facoltativa e non viene inserita per impostazione predefinita nei nuovi flussi di lavoro. Tuttavia, viene aggiunto automaticamente ai flussi di lavoro esistenti.
  [Ulteriori informazioni](../workflows/activities/about-activities.md#flow-control)
* Nelle impostazioni **Pianificazione** di una consegna, il campo di selezione del fuso orario è stato spostato sotto il campo **Data di contatto**. [Ulteriori informazioni](../msg/create-deliveries.md#gs-schedule)

## Versione di febbraio 2026 {#26-2-release}

_17 febbraio 2026_

### Nuove funzioni {#26-2-features}

<!--
table>
<thead>
<tr>
<th><strong>Delivery scheduling compute process</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>You can now use a delivery scheduling compute process similar to the one available in Adobe Campaign Standard. This feature allows you to calculate sending dates based on recipient timezones, enabling you to send communications at the optimal time for each recipient. This is particularly useful for organizations operating across multiple timezones, as it allows you to target regions with different timezones using a single delivery configuration.</p>
<p>For more information, refer to the detailed documentation.</p>
</td>
</tr>
</tbody>
</table
-->

<!--
table>
<thead>
<tr>
<th><strong>Themes in the Email Designer (Beta)</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Themes provide an improved authoring experience for emails by allowing you to define reusable theme styles that fit your brand guidelines. You can now use theme variables in fragments, ensuring consistent styling across your email templates. This feature enables you to build emails faster with predefined modules that abstract content elements such as titles, descriptions, images, and links, while maintaining brand consistency.</p>
<p>For more information, refer to the detailed documentation.</p>
</td>
</tr>
</tbody>
</table
-->

<table>
<thead>
<tr>
<th><strong>Vista Timeline nell’inventario della campagna</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>L’inventario della campagna ora include una vista Timeline che consente di visualizzare e gestire le campagne nel tempo: passa da vista elenco a timeline e naviga per settimana, mese o giorno, utilizza il pulsante Oggi per passare alla data corrente e apri i dettagli della campagna (stato, flussi di lavoro, consegne) in un pannello a destra, con gli stessi filtri e la ricerca della vista elenco.</p>
<p>Per ulteriori informazioni, consulta la <a href="../campaigns/manage-campaigns.md#timeline">documentazione dettagliata</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Authoring dello schema (LA)</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Ora puoi creare e gestire gli schemi direttamente dall’interfaccia utente di Campaign Web. Questa funzione ti consente di creare nuove tabelle, estendere gli schemi esistenti e creare moduli personalizzati. Puoi definire strutture di dati personalizzate per supportare specifiche esigenze di business senza che sia necessario l’accesso alla console client.</p>
<p>Nota: questa funzionalità è disponibile solo per un set di organizzazioni (disponibilità limitata) e verrà implementata globalmente in una versione futura.</p>
<p>Per ulteriori informazioni, consulta la <a href="../administration/schemas.md">documentazione dettagliata</a>.</p>
</td>
</tr>
</tbody>
</table>

<!--

### Improvement {#26-2-improvements}

* Brand guidelines now include a Colors section that defines standards for your brand's color system, ensuring consistent use of primary, secondary, accent, and neutral colors across all experiences. 
[Learn more](../content/brands-personalize.md)
-->

## Versione di gennaio 2026 {#26-1-release}

_27 gennaio 2026_

### Nuove funzioni {#26-1-features}

<table>
<thead>
<tr>
<th><strong>Funzionalità di consegna multilingue (GA)</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>La funzione di consegna multilingue è ora disponibile per tutta la clientela (GA). Questa funzione consente di inviare più messaggi in diverse lingue nell’interfaccia utente di Adobe Campaign Web. Puoi scegliere la lingua preimpostata della consegna e le diverse lingue in cui questa può essere inviata. Puoi anche visualizzare l’anteprima di queste consegne nelle lingue scelte. 
<p>Per ulteriori informazioni, consulta la <a href="../msg/multilingual.md">documentazione dettagliata</a>.</p>
<p>Sono stati apportati i seguenti miglioramenti alle notifiche push multilingue:</p>
<ul>
<li>Ora puoi compilare rapidamente tutte le varianti di lingua caricando un file CSV contenente il tuo contenuto multilingue. <a href="../msg/multilingual.md#csv-upload">Ulteriori informazioni</a>
</li>
<li>Sono ora supportate le notifiche push potenziate.</li>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Arricchimento del profilo nei messaggi transazionali (GA)</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>La funzionalità di arricchimento del profilo nei messaggi transazionali è ora disponibile per tutta la clientela (GA). Oltre alle e-mail, ora sono supportati anche gli SMS e le notifiche push. Questa funzione ti consente di personalizzare i messaggi transazionali collegando i campi del database di Adobe Campaign al contenuto del messaggio. Puoi selezionare mappature target, colonne di arricchimento e una chiave di riconciliazione per garantire una personalizzazione accurata e in tempo reale, mantenendo al contempo le soglie di prestazione.</p>
<p>Per ulteriori informazioni, consulta la <a href="../transactional-messaging/profile-enrichment.md">documentazione dettagliata</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Live Copy e copie per lingua di Adobe Experience Manager</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>L’integrazione dei contenuti di Adobe Experience Manager consente di accedere a tutte le lingue e le Live Copy create in Adobe Experience Manager direttamente all’interno di Campaign durante la creazione delle consegne. Puoi aggiornare il contenuto in tempo reale per recuperare le versioni più recenti di Adobe Experience Manager. Questa integrazione elimina la sincronizzazione dei contenuti manuale tra Adobe Experience Manager e Campaign, semplificando il flusso di lavoro della campagna multilingue.</p>
<p>Per ulteriori informazioni, consulta la <a href="../integrations/aem-multilingual.md">documentazione dettagliata</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Esperimenti sul contenuto - Test A/B</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Gli esperimenti sui contenuti in Adobe Campaign Web consentono di definire più varianti di consegna per test A/B al fine di individuare quelle con prestazioni migliori per il pubblico target. Puoi variare il contenuto, l’oggetto o il mittente della consegna per testare versioni diverse e determinare quale variante produce i risultati migliori. Puoi condurre test A/B su vari elementi e-mail, come l’oggetto, il nome del mittente e il contenuto del corpo dell’e-mail.</p>
<p>Per ulteriori informazioni, consulta la <a href="../email/ab-testing.md">documentazione dettagliata</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Attività di consegna continua</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>L’attività Consegna continua ti consente di aggiungere nuovi destinatari a una consegna esistente. Questo tipo di consegna evita di dover creare ogni volta una nuova consegna, e rende più efficiente l’invio di avvisi o notifiche a basso volume in base alle esigenze. Una consegna continua crea una singola istanza di consegna. Tutti i registri di consegna (broadLog) e di tracciamento fanno riferimento a quest’unica consegna, semplificandone il monitoraggio e il reporting.</p>
<p>Per ulteriori informazioni, consulta la <a href="../workflows/activities/continuous-delivery.md">documentazione dettagliata</a>.</p>
</td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr>
<th><strong>Gestione dell’approvazione delle campagne</strong><br/></th> 
</tr>
</thead>
<tbody>
<tr>
<td>
<p>Il processo di approvazione aiuta a coordinare più stakeholder e garantisce il controllo di qualità prima dell’invio delle consegne. Utilizza le approvazioni quando l’organizzazione richiede la convalida da parte di team diversi, ad esempio responsabili di marketing che rivedono il contenuto o analisti di dati che convalidano i tipi di pubblico target.</p>
<p>Per ulteriori informazioni, consulta la <a href="../campaigns/campaign-approvals.md">documentazione dettagliata</a>.</p>
</td>
</tr>
</tbody>
</table>

### Miglioramenti {#26-1-improvements}

* Il reporting dinamico ora supporta le notifiche push e gli SMS. [Ulteriori informazioni](../reporting/dynamic-reporting/get-started-reporting.md)
* Filtri predefiniti: una nuova opzione “Filtro condiviso” consente di rendere un filtro preimpostato disponibile ad altri utenti dell’organizzazione. [Ulteriori informazioni](../get-started/predefined-filters.md#share-filter)
* I campi di personalizzazione creati in Adobe Experience Manager, come Nome, E-mail, Data e Indirizzo, sono ora inclusi e disponibili quando si utilizza il modello di contenuto.
* La valutazione della qualità dei contenuti ora controlla la leggibilità, la coesione e l’efficacia indipendentemente dalle linee guida del brand, per individuare messaggi poco chiari e incoerenza a livello di tono o struttura. [Ulteriori informazioni](../content/brands-score.md)
