---
audience: end-user
title: Messaggistica transazionale
description: Informazioni sulla messaggistica transazionale con Adobe Campaign Web
exl-id: 90830dca-acff-4aa3-a88b-1005e349cf52
TQID: 'https://experienceleague.adobe.com/7PS3KXngsimgWdtbGMNbW6SR2XGB-hYYjkletiJR0nM'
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
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '294'
ht-degree: 11%
---
# Informazioni sulla messaggistica transazionale {#transactional-messaging}

>[!CONTEXTUALHELP]
>id="acw_transacmessages"
>title="Messaggistica transazionale"
>abstract="La messaggistica transazionale è un modulo specializzato di Adobe Campaign progettato per gestire i messaggi attivati."

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come utilizzare gli eventi dei tuoi sistemi informativi per attivare messaggi personalizzati e dove trovare elenchi di messaggi transazionali, modelli e cronologia di esecuzione, in modo da poter inviare notifiche come le conferme degli ordini.

>[!ENDSHADEBOX]

<!--
>[!CONTEXTUALHELP]
>id="acw_transacmessages_exclusionlogs"
>title="Transactional messaging exclusion logs"
>abstract="Transactional messaging exclusion logs" 
-->

La messaggistica transazionale è un modulo specializzato di Adobe Campaign progettato per gestire i messaggi attivati. Questi messaggi vengono generati automaticamente in risposta a eventi provenienti da sistemi di informazione. Esempi comuni di tali eventi includono clic su pulsanti o collegamenti, abbandono del carrello, richiesta di avvisi sulla disponibilità del prodotto, creazione di account o modifica.

I messaggi transazionali vengono utilizzati per inviare:

* Notifiche importanti, come conferme d’ordine o reimpostazioni di password,
* risposte in tempo reale alle azioni dei clienti, ad esempio creazione di un conto o completamento di un acquisto,
* Contenuti non promozionali critici per le interazioni dei clienti.

Il modulo di messaggistica transazionale si integra perfettamente con i sistemi informativi. Gli eventi, come le azioni dei clienti, vengono inviati ad Adobe Campaign, che invia il messaggio personalizzato corrispondente. Questi messaggi possono essere inviati singolarmente o in batch tramite vari canali, ad esempio e-mail, SMS o notifiche push.

Puoi trovare il modulo **[!UICONTROL Messaggio transazionale]** nella sezione **[!UICONTROL Messaggi attivati]**.

![Interfaccia di messaggistica transazionale con messaggi attivati e relativi stati](assets/transactional.png){zoomable="yes"}

Nella pagina **[!UICONTROL Messaggio transazionale]** sono presenti tre schede:

* **[!UICONTROL Sfoglia]**, in cui è disponibile l&#39;elenco dei messaggi transazionali con il relativo stato,
* **[!UICONTROL Modelli]**, in cui è possibile trovare e creare i modelli di messaggi transazionali,
* **[!UICONTROL Cronologia]**, in cui si dispone dei dettagli su tutti i messaggi transazionali eseguiti.

Scopri in questa documentazione come:

* [Crea messaggi transazionali](create-transactional.md) con l&#39;aiuto di un modello e scopri le impostazioni necessarie,
* [Convalida il contenuto dei messaggi transazionali](validate-transactional.md) e simula la personalizzazione,
* [Monitora i messaggi transazionali](monitor-transactional.md).