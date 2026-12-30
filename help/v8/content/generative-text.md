---
audience: end-user
title: Contenuto generativo
description: Scopri come generare esperienze di contenuto testuale utilizzando l’intelligenza artificiale
exl-id: da60d57e-d17f-40eb-9c24-0bfea940d236
TQID: 'https://experienceleague.adobe.com/yV28iGW0nS-R6ZgQnfOrpfZlCzQu-1Ng1TH6aWD8QOg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '1490'
ht-degree: 4%
---
# Genera testo {#generative-text}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come configurare i prompt e le impostazioni di testo per le e-mail e le pagine di destinazione in Adobe Campaign Web, perfezionare le varianti generate e produrre testo per le notifiche push e i messaggi SMS in linea con gli obiettivi di brand e comunicazione.

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>Prima di iniziare a utilizzare questa funzionalità, leggi le [protezioni e limitazioni](generative-gs.md#generative-guardrails) correlate.
></br>
>
>È necessario accettare un [contratto utente](https://www.adobe.com/it/legal/licenses-terms/adobe-dx-gen-ai-user-guidelines.html){target="_blank"} prima di utilizzare l&#39;intelligenza artificiale per generare contenuto in Adobe Campaign Web. Per ulteriori informazioni, contatta il rappresentante Adobe.

Utilizza l’intelligenza artificiale in Adobe Campaign Web per generare testo coinvolgente che risuona con il tuo pubblico. Sia che tu stia migliorando la copia delle e-mail, creando contenuti persuasivi per le pagine di destinazione, scrivendo messaggi di notifica push o componendo testo SMS, l’intelligenza artificiale ti aiuta a fornire una comunicazione chiara e di impatto.

## Per e-mail e pagine di destinazione {#email-web-channels}

Utilizza l’intelligenza artificiale per generare contenuti di testo di alta qualità per le consegne e-mail e le pagine di destinazione. Questa funzionalità ti consente di creare messaggi coinvolgenti e on-brand che si connettono con il tuo pubblico attraverso punti di contatto digitali.

### Accedere e configurare {#access-configure}

Prima di poter iniziare a generare contenuti di testo con AI, devi impostare la consegna e accedere all’editor di contenuti. Per preparare l’area di lavoro e aprire il pannello Genera contenuto, segui la procedura riportata di seguito.

1. Crea e configura la consegna:

   * **E-mail**: dopo aver creato e configurato la consegna e-mail, fai clic su **[!UICONTROL Modifica contenuto]**. [Ulteriori informazioni](../email/create-email-content.md)
   * **Pagina di destinazione**: dopo aver creato e configurato la pagina di destinazione, fai clic su **[!UICONTROL Modifica contenuto]**. [Ulteriori informazioni](../landing-pages/create-lp.md)

1. Select: **[!UICONTROL componente testo]** per eseguire il targeting di contenuto specifico e accedere al menu **[!UICONTROL Genera contenuto]**.

   ![Schermata che mostra la selezione di componenti di testo in Adobe Campaign Web](assets/text-genai-1.png){zoomable="yes"}

### Genera testo {#generate-content}

Scopri come creare messaggi chiari, mettere a punto le impostazioni e generare testo personalizzato utilizzando l’intelligenza artificiale, per garantire che i messaggi siano in linea con gli obiettivi del marchio e della comunicazione.

1. Seleziona il tuo **[!UICONTROL marchio]** per garantire che i contenuti generati dall&#39;intelligenza artificiale siano in linea con le specifiche del tuo marchio. [Ulteriori informazioni](brands.md) sui marchi.

1. Ottimizzare il contenuto descrivendo cosa si desidera generare nel campo **[!UICONTROL Prompt]**.

   Se hai bisogno di assistenza per creare il prompt, accedi alla **[!UICONTROL Libreria prompt]**, che fornisce una vasta gamma di idee per migliorare le consegne. [Ulteriori informazioni sulle best practice per i prompt](ai-assistant-prompting-guide.md)

   ![Schermata che mostra la libreria dei prompt in Adobe Campaign Web](assets/text-genai-2.png){zoomable="yes"}

1. Personalizza la richiesta utilizzando l&#39;opzione **[!UICONTROL Impostazioni testo]**:

   * **[!UICONTROL Strategia di comunicazione]**: scegli lo stile di comunicazione più adatto al testo generato.
   * **[!UICONTROL Lingue]**: scegli la lingua del contenuto generato.
   * **[!UICONTROL Tono]**: assicurati che il tono dell&#39;e-mail risuoni con il pubblico. Che tu voglia essere informativo, giocoso o persuasivo, l’intelligenza artificiale adatta il messaggio di conseguenza.
   * **Lunghezza testo**: utilizza il cursore per selezionare la lunghezza desiderata del testo.

     ![Schermata che mostra le opzioni delle impostazioni di testo in Adobe Campaign Web](assets/text-genai-4.png){zoomable="yes"}

1. Dal menu **[!UICONTROL Contenuto di riferimento]**, fai clic su **[!UICONTROL Carica file]** per aggiungere qualsiasi risorsa del brand contenente contenuti che possano fornire IA per l&#39;analisi del contesto aggiuntivo o selezionarne uno caricato in precedenza.

   I file precedentemente caricati sono disponibili nel menu a discesa **[!UICONTROL Contenuto di riferimento caricato]**. È sufficiente attivare o disattivare le risorse da includere nella generazione.

1. Una volta completato il prompt, fai clic su **[!UICONTROL Genera]**.

### Perfezionare e finalizzare {#refine-finalize}

Scopri come rivedere il testo generato, perfezionare e applicare la personalizzazione per finalizzare i contenuti, creando messaggi raffinati e coinvolgenti pronti per la consegna.

1. Sfoglia le **[!UICONTROL Varianti]** generate.

1. Fai clic sull&#39;icona percentuale per visualizzare il **[!UICONTROL punteggio di allineamento del brand]** e identificare eventuali disallineamenti con il brand.

   Ulteriori informazioni sul [Punteggio di allineamento del marchio](brands-score.md).

   ![](assets/text-genai-6.png){zoomable="yes"}

1. Fai clic su **[!UICONTROL Anteprima]** per visualizzare una versione a schermo intero della variante selezionata o su **[!UICONTROL Applica]** per sostituire il contenuto corrente.

1. Passa all&#39;opzione **[!UICONTROL Perfeziona]** nella finestra **[!UICONTROL Anteprima]** per accedere ad altre funzioni di personalizzazione:

   * **[!UICONTROL Utilizza come contenuto di riferimento]**: la variante scelta funge da contenuto di riferimento per la generazione di altri risultati.
   * **[!UICONTROL Elaborare]**: espandere argomenti specifici, fornendo ulteriori dettagli per una migliore comprensione e coinvolgimento.
   * **[!UICONTROL Riepiloga]**: riduci i punti chiave in riepiloghi chiari e concisi per attirare l&#39;attenzione e incoraggiare ulteriori letture.
   * **[!UICONTROL Riformula]**: riformula il messaggio in diversi modi, mantenendo la scrittura fresca e coinvolgente per diversi tipi di pubblico.
   * **[!UICONTROL Usa un linguaggio più semplice]**: semplifica la lingua per garantire chiarezza e accessibilità a un pubblico più ampio.
   * **[!UICONTROL Traduci]**: semplifica la lingua per garantire chiarezza e accessibilità a un pubblico più ampio.

   Puoi anche modificare il **[!UICONTROL Tono]** e la **[!UICONTROL Strategia di comunicazione]** del tuo testo.

   ![Schermata che mostra le opzioni di ottimizzazione in Adobe Campaign Web](assets/text-genai-5.png){zoomable="yes"}

1. Apri la scheda **[!UICONTROL Allineamento marchio]** per vedere come il contenuto si allinea alle [linee guida per il marchio](../content/brands.md).

1. Fare clic su **[!UICONTROL Select]** una volta individuato il contenuto appropriato.

1. Inserisci campi di personalizzazione per personalizzare il contenuto in base ai dati del profilo. Quindi, fai clic sul pulsante **[!UICONTROL Simula contenuto]** per controllare il rendering e controllare le impostazioni di personalizzazione con i profili di test. [Ulteriori informazioni](../preview-test/preview-content.md)

1. Rivedi e attiva il contenuto:
   * **E-mail**: una volta definiti il contenuto, il pubblico e la pianificazione, puoi preparare la consegna e-mail. [Ulteriori informazioni](../monitor/prepare-send.md)
   * **Pagina di destinazione**: quando la pagina di destinazione è pronta, puoi pubblicarla per renderla disponibile per l&#39;utilizzo in un messaggio. [Ulteriori informazioni](../landing-pages/create-lp.md)

## Per canali mobili {#mobile-channels}

Utilizza l’intelligenza artificiale per generare contenuti di testo coinvolgenti per le notifiche push e i messaggi SMS, aiutandoti a creare comunicazioni mobili coinvolgenti che si connettono con il pubblico in tutti i punti di contatto mobili.

### Accedere e configurare {#mobile-access-configure}

Prima di iniziare a generare il testo con AI per i canali mobili, è necessario impostare la consegna e accedere a Genera contenuto.

1. Crea e configura la consegna mobile:
   * **Notifiche push**: dopo aver creato e configurato la consegna delle notifiche push, fai clic su **[!UICONTROL Modifica contenuto]**. [Ulteriori informazioni](../push/create-push.md)
   * **SMS**: dopo aver creato e configurato la consegna SMS, fai clic su **[!UICONTROL Modifica contenuto]**. [Ulteriori informazioni](../sms/create-sms.md)

1. Personalizza il messaggio in base alle esigenze:
   * **Notifiche push**: [Ulteriori informazioni](../push/content-push.md)
   * **SMS**: [Ulteriori informazioni](../sms/content-sms.md)

1. Accedi al menu **[!UICONTROL Mostra contenuto generato]**.

   ![Schermata che mostra il menu Mostra contenuto generato](assets/sms-genai-1.png){zoomable="yes"}

### Genera testo {#mobile-generate-content}

Dopo aver effettuato l’accesso a Genera contenuto, puoi configurare le impostazioni di generazione per creare contenuti mobili che corrispondano agli obiettivi di brand e consegna. Personalizza i parametri di testo, aggiungi risorse del brand e fornisci prompt per guidare l’intelligenza artificiale nella generazione di varianti rilevanti.

1. Seleziona il tuo **[!UICONTROL marchio]** per garantire che i contenuti generati dall&#39;intelligenza artificiale siano in linea con le specifiche del tuo marchio. [Ulteriori informazioni](brands.md) sui marchi.

1. Ottimizzare il contenuto descrivendo cosa si desidera generare nel campo **[!UICONTROL Prompt]**.

   Se stai cercando assistenza per creare il prompt, accedi alla **[!UICONTROL Libreria prompt]** che fornisce una vasta gamma di idee per migliorare la consegna. [Ulteriori informazioni sulle best practice per i prompt](ai-assistant-prompting-guide.md)

   ![Genera contenuto con campo Prompt e opzioni](assets/sms-genai-2.png){zoomable="yes"}

1. **Per le notifiche push**, scegli il campo di testo da generare: **[!UICONTROL Titolo]**, **[!UICONTROL Sottotitolo]** e/o **[!UICONTROL Messaggio]**.

1. Personalizza la richiesta con l&#39;opzione **[!UICONTROL Impostazioni testo]**:

   * **[!UICONTROL Strategia di comunicazione]**: scegli lo stile di comunicazione più adatto al testo generato.
   * **[!UICONTROL Lingue]**: scegli la lingua del contenuto generato.
   * **[!UICONTROL Tono]**: il tono dovrebbe risuonare con il tuo pubblico. Che tu voglia essere informativo, giocoso o persuasivo, l’intelligenza artificiale può adattare il messaggio di conseguenza.
   * **[!UICONTROL Lunghezza]**: esegui il Select della lunghezza del contenuto utilizzando il cursore di intervallo.

     ![Pannello impostazioni testo](assets/sms-genai-3.png){zoomable="yes"}

1. Dal menu **[!UICONTROL Contenuto di riferimento]**, fai clic su **[!UICONTROL Carica file]** per aggiungere qualsiasi risorsa del brand contenente contenuti che possano fornire IA per l&#39;analisi del contesto aggiuntivo o selezionarne uno caricato in precedenza.

   I file precedentemente caricati sono disponibili nel menu a discesa **[!UICONTROL Contenuto di riferimento caricato]**. È sufficiente attivare o disattivare le risorse da includere nella generazione.

1. Una volta completato il prompt, fai clic su **[!UICONTROL Genera]**.

### Perfezionare e finalizzare {#mobile-refine-finalize}

Dopo aver generato varianti di testo per i messaggi mobili, puoi perfezionare i risultati per garantire che soddisfino esattamente le tue esigenze. Rivedi l’allineamento del brand, regola il tono e la lingua e prepara il contenuto per l’attivazione.

1. Dopo la generazione, sfoglia le **[!UICONTROL Varianti]**.

1. Fai clic sull&#39;icona percentuale per visualizzare il **[!UICONTROL punteggio di allineamento del brand]** e identificare eventuali disallineamenti con il brand.

   Ulteriori informazioni sul [Punteggio di allineamento del marchio](brands-score.md).

   ![Perfeziona menu](assets/sms-genai-4.png){zoomable="yes"}

1. Fai clic su **[!UICONTROL Anteprima]** per visualizzare una versione a schermo intero della variante selezionata oppure fai clic su **[!UICONTROL Applica]** per sostituire il contenuto corrente.

1. Passa all&#39;opzione **[!UICONTROL Perfeziona]** nella finestra **[!UICONTROL Anteprima]** per accedere ad altre funzioni di personalizzazione:

   * **[!UICONTROL Utilizza come contenuto di riferimento]**: la variante scelta fungerà da contenuto di riferimento per generare altri risultati.

   * **[!UICONTROL Riformulazione]**: riscrivere il messaggio conservandone il significato. Questa opzione consente di generare una formulazione alternativa, migliorare il flusso o regolare la formulazione senza modificare il messaggio principale.

   * **[!UICONTROL Usa un linguaggio più semplice]**: utilizza l&#39;intelligenza artificiale per modificare/perfezionare la tua lingua, garantendo chiarezza e accessibilità a un pubblico più ampio.

   * **[!UICONTROL Traduci]**: semplifica la lingua per garantire chiarezza e accessibilità a un pubblico più ampio.

   * **[!UICONTROL Cambia tono]**: regola il tono del messaggio per adattarlo al tuo stile di comunicazione, rendendolo più amichevole, professionale, urgente o ispiratore.

   * **[!UICONTROL Modifica strategia di comunicazione]**: modifica l&#39;approccio di messaggistica in base agli obiettivi, ad esempio la creazione di messaggi urgenti o l&#39;enfasi sull&#39;aspetto interessante.

     ![Varianti di testo generate con il punteggio di allineamento del marchio](assets/sms-genai-5.png){zoomable="yes"}

1. Apri la scheda **[!UICONTROL Allineamento marchio]** per vedere come il contenuto si allinea alle [linee guida per il marchio](brands.md).

1. Una volta trovato il contenuto appropriato, fai clic su **[!UICONTROL Seleziona]**.

1. Inserisci campi di personalizzazione per personalizzare il contenuto in base ai dati dei profili. Quindi, fai clic sul pulsante **[!UICONTROL Simula contenuto]** per controllare il rendering e controlla le impostazioni di personalizzazione con i profili di test. [Ulteriori informazioni](../personalization/personalize.md)

1. Rivedi e attiva il contenuto:
   * **Notifica push**: una volta definiti il contenuto, il pubblico e la pianificazione, puoi preparare la consegna della notifica push. [Ulteriori informazioni](../push/send-push.md)
   * **SMS**: una volta che il tuo SMS è pronto, puoi pubblicarlo per renderlo disponibile per l&#39;utilizzo in un messaggio. [Ulteriori informazioni](../sms/send-sms.md)
