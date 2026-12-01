---
title: Utilizzare l’intelligenza artificiale
description: Utilizza Adobe Collaborator in Campaign Web per esplorare, creare e monitorare l’istanza di Adobe Campaign con il linguaggio naturale
feature: Overview
role: User
level: Beginner
mini-toc-levels: 2
hide: true
exl-id: e2a28ef3-b673-40db-b554-386f112d2d01
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
subfeature_v2:
  - id: b2044d1a-3b9b-4bf9-af40-0a221e7e1e53
    internal-label: AI Assistant
  - id: fdac7813-bd56-47ae-9f6d-fa94ad1c5dee
    internal-label: Overview
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: fac753687b4d21f2b691ec3b1d30a839b2818eb9
workflow-type: tm+mt
source-wordcount: '2485'
ht-degree: 0%
---
# Utilizzare l’intelligenza artificiale {#ai-features}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come aprire Adobe Coworker da Campaign Web, cosa puoi chiedergli di fare nell&#39;istanza di Adobe Campaign, cosa richiede di iniziare con e quali guardrail ti mantengono sotto controllo.

>[!ENDSHADEBOX]

Adobe Coworker è l’esperienza di conversazione di Adobe per il lavoro con la customer experience. In Campaign Web, descrivi ciò di cui hai bisogno nel linguaggio quotidiano e Collaboratore trova, crea, controlla e genera rapporti su oggetti reali di Campaign, come flussi di lavoro, consegne, rapporti e il modello di dati. Richiede la tua approvazione prima di apportare modifiche.

Coworker si connette alla tua istanza Campaign tramite il server MCP di Campaign e funziona sempre con le tue autorizzazioni di accesso e Campaign di Adobe.

## Navigazione rapida {#quick-navigation}

Utilizzare questi collegamenti raggruppati per passare all&#39;argomento desiderato:

* **IA per la conversazione e Collaboratore:** [Informazioni su Collaboratore](#about-cx-coworker), [Accesso a Collaboratore](#access-coworker), [Funzionamento](#how-it-works), [Introduzione](#get-started)
* **Abilità:** [Operazioni possibili](#what-you-can-do), [Suggerimenti](#suggested-prompts), [Esempio: da idea a e-mail offerta](#example)
* **Controllo e sicurezza:** [Guardrail incorporati](#guardrails), [Ambito corrente](#scope)
* **Guida:** [Domande frequenti](#faq)

## Informazioni su Collaboratore {#about-cx-coworker}

Collaboratore è l’esperienza di conversazione di Adobe che si integra con le applicazioni aziendali per consentirti di lavorare in modo più efficiente, automatizzando l’esperienza del cliente e i flussi di lavoro di marketing nelle applicazioni Adobe. Invece di eseguire i passaggi di configurazione manuali uno alla volta, descrivi un obiettivo di business in linguaggio naturale e Coworker pianifica, esegue e convalida il lavoro.

Per ulteriori informazioni, consulta la documentazione di Collaborator:

* [Inizia a usare Chat per collaboratori](https://experienceleague.adobe.com/en/docs/coworker/content/chat/ui-guide){target="_blank"}: come accedere e navigare in Chat per collaboratori e dove è disponibile ogni esperienza.
* [Casi di utilizzo di Chat con i collaboratori](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"}: tutte le abilità di Campaign, gli strumenti dietro di esse e i prompt di esempio.

## Accedi a Collaboratore {#access-coworker}

Puoi utilizzare Collaboratore con Adobe Campaign in due modi:

* **Nel Web di Campaign:** Aprire Collaboratore direttamente dall&#39;interfaccia Web di Campaign, nel pannello di destra.
* **Nell&#39;applicazione Coworker:** Aprire Coworker come esperienza autonoma a pagina intera.

Per entrambe le opzioni, puoi utilizzare l’istanza Campaign a cui sei connesso.

### Apri Collaboratore da Campaign Web {#access-campaign-web}

1. In Campaign Web, fai clic sull&#39;icona **[!UICONTROL Chiedi a coadiuvante]** nella barra superiore.

   ![](assets/coworker-ask-icon.png){width="100%"}

1. Il pannello **[!UICONTROL Chiedi a Collaboratore]** si apre sul lato destro dello schermo. Seleziona uno dei prompt suggeriti o immetti una tua richiesta nel campo **[!UICONTROL Chiedi al collega qualsiasi cosa]**.

   ![](assets/coworker-side-panel.png){width="100%"}

I prompt suggeriti dipendono dalla pagina su cui stai lavorando. Vedi [Proposte suggerite](#suggested-prompts).

### Apri l’applicazione Collaboratore {#access-coworker-app}

1. Accedi a Adobe CX Enterprise con il tuo Adobe ID.

1. Nella sezione **[!UICONTROL Accesso rapido]**, fai clic su **[!UICONTROL Collaboratore]**.

   ![](assets/coworker-quick-access.png){width="100%"}

1. Seleziona uno dei prompt suggeriti o immetti una tua richiesta nel campo **[!UICONTROL Chiedi al collega qualsiasi cosa]**.

   ![](assets/coworker-app.png){width="100%"}

### Confrontare le due opzioni {#compare-access}

| | Direttamente nel web di Campaign | Nell’applicazione Collaboratore |
|---|---|---|
| **Dove si apre** | In un pannello sul lato destro di Campaign Web, con l&#39;icona **[!UICONTROL Chiedi al collega]** | Esperienza a pagina intera dalla sezione **[!UICONTROL Accesso rapido]** di CX Enterprise |
| **Punto iniziale** | Pagina Web di Campaign in cui ti trovi | La home page di Coworker, con **[!UICONTROL Discover]** prompt suggeriti |
| **Suggerimenti** | Correlato alla pagina Web di Campaign in cui ti trovi | Suggerimenti generali |
| **Navigazione** | Controlli del pannello per avviare una nuova chat, espanderlo e chiuderlo | Barra di navigazione con **[!UICONTROL Nuova chat]**, **[!UICONTROL Home]**, **[!UICONTROL Chat]**, **[!UICONTROL Artefatti]** e **[!UICONTROL Personalizzazioni]** e conversazioni recenti |
| **Competenze campagna** | Stesse abilità | Stesse abilità |

Per ulteriori informazioni sulle opzioni di accesso e sulla loro disponibilità, consulta [Introduzione a Chat con i collaboratori](https://experienceleague.adobe.com/en/docs/coworker/content/chat/ui-guide){target="_blank"}.

## Come funziona {#how-it-works}

Il server MCP di Campaign collega gli assistenti AI, come Coworker, direttamente all’istanza di Adobe Campaign.

1. Fai una domanda o descrivi un’attività nel linguaggio corrente.
1. Il collaboratore invia la richiesta al server Campaign MCP, che la trasforma in azioni Campaign sicure.
1. Il server MCP di Campaign esegue queste azioni sull’istanza Campaign (flussi di lavoro, consegne, rapporti, modello dati) e restituisce il risultato a Collaboratore.

Tutto viene eseguito sulla tua istanza. Ogni azione viene eseguita con l’accesso ad Adobe e con le tue autorizzazioni per Campaign, in modo da poter visualizzare ed eseguire solo ciò che è già consentito visualizzare ed eseguire in Campaign.

## Introduzione {#get-started}

1. **Connetti:** Collaboratore mostra le istanze di Campaign a cui puoi accedere.
1. **Esplora:** Inizia con domande: cosa è in esecuzione, cosa non è riuscito, come è stato eseguito?
1. **Genera:** flussi di lavoro e consegne in bozza e approva ogni modifica.

## Che cosa puoi fare {#what-you-can-do}

In Adobe Campaign, Collaboratore fornisce competenze su queste funzionalità:

* **Scopri:** Trova campagne, flussi di lavoro, consegne e modelli e ottieni informazioni complete su un oggetto.
* **Crea flussi di lavoro:** Descrivi un flusso di lavoro e ottieni una bozza convalidata da rivedere.
* **Esegui e monitora:** controlla i flussi di lavoro e capisci perché non riescono.
* **Consegne e contenuto:** crea e aggiorna consegne e-mail, SMS, push iOS e push Android.
* **Assets:** Carica, pubblica e allega immagini e file.
* **Generazione rapporti sulle prestazioni:** estrae come dati i 18 rapporti di consegna incorporati di Campaign.
* **Modello dati:** Esplora gli schemi ed estendi il modello dati con tabelle personalizzate.

Ogni funzionalità è descritta di seguito, con esempi di prompt che è possibile utilizzare.

### Scopri {#discover}

Cerca con i termini aziendali invece di creare query nella console.

* Trova campagne, flussi di lavoro e consegne per nome, cartella, stato, proprietario o data.
* Sfoglia i modelli di consegna e contenuto pronti per il riutilizzo per nuovi invii.
* Trova i flussi di lavoro in base a ciò che contengono, ad esempio ogni flusso di lavoro che invia SMS.
* Ottieni conteggi esatti, ad esempio quanti flussi di lavoro sono in esecuzione ora.
* Ottieni informazioni complete su un oggetto: le attività, il flusso e le consegne collegate.

+++**Prompt di esempio**

* &quot;Mostra flussi di lavoro modificati nell’ultima settimana&quot;.
* &quot;Quali flussi di lavoro inviano e-mail e vengono messi in pausa?&quot;
* &quot;Elencare le consegne nella campagna di vendita primaverile.&quot;

+++

### Creare flussi di lavoro {#build-workflows}

Descrivi il flusso di lavoro necessario e ottieni una bozza da rivedere. Non viene scritto nulla in Campaign fino all’approvazione della bozza.

1. **Descrivi:** Di&#39; ciò che il flusso di lavoro deve fare, con le tue parole.
1. **Bozza:** Viene creata una bozza, in genere in pochi minuti.
1. **Revisione:** Visualizza ogni passaggio e le relative condizioni in inglese semplice.
1. **Perfeziona:** Richiedi modifiche. La bozza viene aggiornata e viene nuovamente selezionata.
1. **Salva:** Scegli un nome e una cartella. Viene visualizzato un collegamento per aprire il flusso di lavoro.

Puoi anche modificare allo stesso modo i flussi di lavoro esistenti (mantenendo un backup), verificare la presenza di errori in qualsiasi flusso di lavoro prima che venga eseguito e reindirizzare le attività di consegna a un’altra consegna o modello. Il salvataggio di un flusso di lavoro non lo avvia mai.

+++**Prompt di esempio**

* &quot;Crea un flusso di lavoro del pubblico per i destinatari con un indirizzo e-mail.&quot;
* &quot;Mostra quali campi dell’ordine possono arricchire un pubblico, contrassegnando le relazioni uno-a-molti.&quot;
* &quot;Trova flussi di lavoro che eseguono il targeting di destinatari con indirizzi e-mail mancanti.&quot;

+++

### Eseguire e monitorare i flussi di lavoro {#run-monitor}

Mantieni i flussi di lavoro in esecuzione e scopri perché si interrompono.

**Controllo**

* Avviare, mettere in pausa, riprendere e interrompere un flusso di lavoro.
* Riavvia un flusso di lavoro o eseguilo come simulazione (esecuzione in prova).
* Attiva un flusso di lavoro in attesa.
* Pulire i registri precedenti e le attività completate.

**Monitoraggio e risoluzione dei problemi**

* Ottieni un riepilogo dello stato per un massimo di 10 flussi di lavoro alla volta.
* Leggere il registro degli errori per vedere il motivo per cui un&#39;esecuzione non è riuscita.
* Scopri quando e come è stato avviato un flusso di lavoro.
* Trovare flussi di lavoro non riusciti, in stallo o dimenticati.

+++**Prompt di esempio**

* &quot;Quali flussi di lavoro sono attualmente in errore?&quot;
* &quot;Spiega gli ultimi errori del flusso di lavoro in linguaggio semplice e suggerisci cosa controllare per primo.&quot;
* &quot;Quali flussi di lavoro pianificati appaiono scaduti in base alla pianificazione configurata?&quot;
* &quot;Quali flussi di lavoro sono in attesa di approvazione o di un evento esterno?&quot;

+++

### Consegne e contenuti {#deliveries}

Crea e ottimizza consegne e-mail, SMS, iOS push e Android push dai tuoi modelli.

* Crea consegne da un modello di consegna o nuovi modelli.
* Imposta il contenuto: oggetto, HTML, testo, mittente e risposta.
* Riutilizza le progettazioni delle e-mail salvate come corpo di una nuova e-mail.
* Aggiornare le bozze senza perdere il resto del contenuto.
* Imposta le opzioni e-mail: indirizzi non recapitati e di errore, codifica e annullamento dell’iscrizione con un solo clic.
* Aggiungi tag di analisi web alle consegne e-mail.
* Connettere una consegna all’attività di consegna di un flusso di lavoro.
* Prepara una consegna per verificare il targeting e la personalizzazione. Lo invii da Campaign.

+++**Prompt di esempio**

* &quot;Mostra le consegne inviate negli ultimi sette giorni con il loro stato e il volume di invio.&quot;
* &quot;Quali bozze di consegne e-mail hanno un oggetto vuoto o contenuto del messaggio mancante?&quot;
* &quot;Quali bozze di consegne e-mail contengono campi di personalizzazione che non è possibile risolvere dai dati di destinazione?&quot;
* &quot;Quali consegne preparate presentano ancora avvisi da rivedere?&quot;

+++

### Assets {#assets}

Inserisci immagini e file nei messaggi.

1. **Caricamento:** Importa un file da un collegamento pubblico, fino a 10 MB.
1. **Scegliere l&#39;archiviazione:** Utilizzare l&#39;archiviazione pubblica per le immagini visualizzate in un messaggio di posta elettronica o l&#39;archiviazione privata per gli allegati.
1. **Pubblicazione:** Rendere pubblico un file privato in un secondo momento, se necessario.
1. **Allega o collega:** Allega un file a una consegna o ottieni il relativo collegamento pubblico.

+++**Prompt di esempio**

* &quot;Carica questa immagine del banner e dammi il suo link pubblico.&quot;

+++

### Generazione di rapporti sulle prestazioni {#reporting}

Ottieni come dati i 18 rapporti di consegna incorporati in Campaign, per una consegna, un elenco di consegne o un’intera campagna. I tassi vengono ricalcolati dai totali reali, in modo che i rapporti combinati rimangano precisi.

* **Raggiungi:** Riepilogo consegne, statistiche per consegna, esclusioni e velocità effettiva di invio.
* **Recapito messaggi:** cause di mancato recapito, mancati recapiti per dominio e risultati per provider di posta elettronica.
* **Coinvolgimento:** apre e fa clic nel tempo, nell&#39;ora del giorno e del giorno feriale, nei collegamenti con clic più alto e nei dispositivi, sistemi e browser.
* **Condivisione:** condivisioni per social network e aperture mensili, visitatori e condivisioni.

+++**Prompt di esempio**

* &quot;Riepiloga le prestazioni di consegna e-mail negli ultimi sette giorni&quot;.
* &quot;Quali consegne di e-mail hanno registrato i tassi di mancato recapito più elevati negli ultimi sette giorni?&quot;
* &quot;Quali collegamenti hanno ricevuto il maggior numero di clic nelle consegne e-mail negli ultimi sette giorni?&quot;
* &quot;Confronta le consegne di e-mail inviate negli ultimi sette giorni con quelle inviate nei sette giorni precedenti.&quot;

+++

### Modello dati {#data-model}

Comprendere ed estendere il modello dati.

**Esplora**

* Visualizza ogni schema dell’istanza.
* Visualizzare campi, collegamenti, elenchi di valori e chiavi di una tabella.
* Leggi le righe di qualsiasi tabella.
* Vedere il modo in cui le tabelle si connettono, ad esempio i destinatari agli ordini.

**Estendi**

* Crea una tabella personalizzata da una semplice descrizione.
* Ogni definizione viene controllata prima di qualsiasi salvataggio.
* Visualizzare in anteprima la modifica del database, quindi applicarla.

+++**Prompt di esempio**

* &quot;Quali schemi personalizzati sono disponibili in questa istanza?&quot;
* &quot;Quali schemi personalizzati estendono lo schema del destinatario?&quot;
* &quot;Esistono riferimenti interrotti tra schemi?&quot;
* &quot;A quali schemi e campi fanno riferimento i flussi di lavoro?&quot;

+++

## Suggerimenti {#suggested-prompts}

Quando apri Collaboratore da una pagina dell’interfaccia di Campaign, vengono suggeriti i prompt relativi a tale pagina. Puoi utilizzarli così come sono o come punto di partenza per le tue domande.

+++**Home**

* &quot;Dammi una panoramica dello stato di questa istanza di Campaign.&quot;
* &quot;Quali problemi operativi richiedono la mia attenzione in questo momento?&quot;
* &quot;Riepiloga l’attività del flusso di lavoro negli ultimi sette giorni&quot;.
* &quot;Quali flussi di lavoro e schemi sono stati modificati di recente?&quot;
* &quot;Quali consegne hanno registrato i tassi di errore più elevati negli ultimi sette giorni?&quot;
* &quot;Perché i destinatari sono stati esclusi dalle consegne negli ultimi sette giorni?&quot;
* &quot;Quali oggetti non hanno registrato attività negli ultimi 90 giorni?&quot;
* &quot;Proponi una revisione di pulizia con prove a supporto, senza eliminare nulla.&quot;

+++

+++**Flussi di lavoro**

* &quot;Quali flussi di lavoro sono attualmente in errore?&quot;
* &quot;Quali flussi di lavoro hanno registrato il maggior numero di errori negli ultimi sette giorni?&quot;
* &quot;Quali flussi di lavoro vengono messi in pausa?&quot;
* &quot;Quali flussi di lavoro sono stati eseguiti oggi e quante volte?&quot;
* &quot;Quali flussi di lavoro richiedono più tempo rispetto alle esecuzioni recenti?&quot;
* &quot;Quali flussi di lavoro scrivono nello stesso elenco o destinazione di output?&quot;
* &quot;Quali flussi di lavoro sono stati modificati dall’ultima esecuzione?&quot;
* &quot;Crea un flusso di lavoro del pubblico per i destinatari con un indirizzo e-mail.&quot;

+++

+++**Schemi**

* &quot;Quali schemi personalizzati sono disponibili in questa istanza?&quot;
* &quot;Quali schemi sono stati modificati negli ultimi sette giorni?&quot;
* &quot;Quali campi destinatario sono personalizzati e a cosa servono?&quot;
* &quot;Quali schemi mancano le descrizioni?&quot;
* &quot;Quanti valori e-mail duplicati esistono nei dati dei destinatari?&quot;
* &quot;Quali schemi personalizzati non hanno riferimenti al flusso di lavoro rilevati?&quot;
* &quot;Proponi miglioramenti al modello dati e spiegane l’impatto senza applicare modifiche&quot;.

+++

+++**Consegne**

* &quot;Quali consegne sono pianificate per l’invio nei prossimi sette giorni?&quot;
* &quot;Quali consegne hanno registrato errori negli ultimi sette giorni?&quot;
* &quot;Quali consegne hanno escluso la quota più elevata del loro pubblico di destinazione?&quot;
* &quot;Quali errori di consegna si verificano più spesso, raggruppati per motivo di errore?&quot;
* &quot;Quali domini e-mail rappresentano il maggior numero di messaggi non riusciti negli ultimi sette giorni?&quot;
* &quot;Quali consegne hanno generato il maggior numero di annullamenti di abbonamenti negli ultimi 30 giorni?&quot;
* &quot;Suggerisci miglioramenti alle consegne future in base agli ultimi 30 giorni di risultati.&quot;

+++

+++**Campagne**

* &quot;Mostra le campagne pianificate per i successivi 30 giorni con il loro stato corrente.&quot;
* &quot;Quali campagne sono interessate da flussi di lavoro non riusciti o in pausa?&quot;
* &quot;Quali campagne hanno consegne in attesa di approvazione?&quot;
* &quot;Riepiloga i risultati della campagna degli ultimi 30 giorni, raggruppati per canale.&quot;
* &quot;Quali campagne si sovrappongono nelle date configurate nei successivi 30 giorni?&quot;
* &quot;Quali campagne hanno registrato i tassi di annullamento degli abbonamenti più elevati negli ultimi 30 giorni?&quot;
* &quot;Crea una bozza per una campagna di follow-up utilizzando i risultati del coinvolgimento recenti, senza salvare nulla.&quot;

+++

## Esempio: da idea a e-mail offerta {#example}

In una singola conversazione, puoi passare da un’idea a un’e-mail di offerta. Ad esempio, chiedi a Collaboratore: &quot;Effettua il targeting dei destinatari della California con una nuova e-mail di offerta&quot;.

1. **Trova:** Il collaboratore cerca i campi dei destinatari, ad esempio il codice di stato.
1. **Bozza:** Crea il flusso di lavoro di targeting e mostra un&#39;anteprima da rivedere.
1. **Crea:** Crea l&#39;e-mail dal modello e salva la progettazione.
1. **Verifica:** convalida il flusso di lavoro e prepara la consegna.
1. **Report:** dopo l&#39;invio, la consegna richiama le aperture, i clic e le mancate consegne.

Approva ogni passaggio che cambia qualcosa e invii la consegna da Campaign.

## Guardrail integrati {#guardrails}

Il tuo collega è potente e tu hai il controllo.

* **Approva ogni modifica:** Qualsiasi elemento che scrive in Campaign richiede prima l&#39;approvazione.
* **Anteprima:** le bozze, le simulazioni e le anteprime di database vengono visualizzate prima che tutto sia reale.
* **Si applicano le autorizzazioni:** L&#39;accesso ad Adobe e i diritti di Campaign decidono cosa è consentito.
* **Impossibile modificare gli oggetti protetti:** modelli e flussi di lavoro incorporati e flussi di lavoro in esecuzione. È possibile modificare solo le bozze di consegne e i flussi di lavoro interrotti.
* **Nessun invio accidentale:** il collaboratore può preparare una consegna, ma non può inviarla o pianificarla. Invio di soggiorni in Campaign.
* **Modifiche sicure:** I backup vengono mantenuti quando si sovrascrive un oggetto e le modifiche vengono rifiutate se un altro utente ha modificato l&#39;oggetto nel frattempo.
* **Convalida prima della scrittura:** I collegamenti, i riferimenti, i canali e le definizioni dello schema vengono controllati prima del salvataggio.
* **Minimizzazione dati:** Per impostazione predefinita, gli esempi di registro sono disattivati, perché il testo di registro può citare i dati del cliente.

## Ambito corrente {#scope}

**Supportato oggi**

* Consegne push di e-mail, SMS, iOS e Android.
* Consegne e modelli di marketing.
* Qualsiasi istanza di Campaign a cui puoi accedere.

**Non ancora supportato o per progettazione**

* Invio e pianificazione di un soggiorno in Campaign.
* I canali direct mailing e social non sono ancora supportati.
* I messaggi transazionali (Centro messaggi) saranno presto disponibili.
* Rivedi le bozze generate da AI: i filtri complessi potrebbero aver bisogno di una regolazione finale in Campaign.

## Domande frequenti {#faq}

+++**Quali versioni di Campaign sono supportate da Coworker?**

Le abilità di collaboratore funzionano con Adobe Campaign v8. Campaign Classic v7 e Campaign Standard non sono supportati.

+++

+++**Collaboratore può inviare una consegna?**

No. Il collaboratore può creare e preparare una consegna che verifica il targeting e la personalizzazione, ma l’invio e la pianificazione rimangono in Campaign.

+++

+++**Collaboratore può modificare i dati senza la mia approvazione?**

No. Tutto ciò che scrive in Campaign richiede prima l’approvazione e le autorizzazioni Campaign si applicano a ogni azione.

+++

+++**Dove posso trovare l&#39;elenco completo delle abilità e degli strumenti di Campaign?**

Consulta [Casi di utilizzo di Chat con i collaboratori: Campaign](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"}.

+++
