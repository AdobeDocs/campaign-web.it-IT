---
title: Collaboratore nel web di Campaign
description: Scopri Adobe Coworker, come funziona con Adobe Campaign Web e come iniziare
feature: Overview
role: User
level: Beginner
mini-toc-levels: 2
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
source-git-commit: df4469c72d42165c5edc7cfe60d59a556322f2f4
workflow-type: tm+mt
source-wordcount: '444'
ht-degree: 1%
---
# Collaboratore nel web di Campaign {#ai-features}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri cos&#39;è Adobe Coworker, come funziona con Adobe Campaign e come iniziare. Poi scopri dove aprire Collaboratore, cosa puoi chiedergli di fare, cosa richiede di iniziare con, e quali protezioni ti tengono sotto controllo.

>[!ENDSHADEBOX]

Adobe Coworker è l’esperienza di conversazione di Adobe per il lavoro con la customer experience. In Campaign Web, descrivi ciò di cui hai bisogno nel linguaggio quotidiano e Collaboratore trova, crea, controlla e genera rapporti su oggetti reali di Campaign, come flussi di lavoro, consegne, rapporti e il modello di dati. Richiede la tua approvazione prima di apportare modifiche.

Coworker si connette alla tua istanza Campaign tramite il server MCP di Campaign e funziona sempre con le tue autorizzazioni di accesso e Campaign di Adobe.

## Navigazione rapida {#quick-navigation}

Utilizzare questi collegamenti raggruppati per passare all&#39;argomento desiderato:

* **IA per la conversazione e Collaboratore:** [Informazioni su Collaboratore](#about-cx-coworker), [Funzionamento](#how-it-works), [Introduzione](#get-started), [Accesso a Collaboratore](coworker-access.md)
* **Abilità:** [Operazioni possibili](coworker-what-you-can-do.md), [Suggerimenti](coworker-what-you-can-do.md#suggested-prompts), [Esempio: da idea a e-mail offerta](coworker-what-you-can-do.md#example)
* **Controllo e sicurezza:** [Guardrail incorporati](coworker-guardrails.md#guardrails), [Ambito corrente](coworker-guardrails.md#scope)
* **Guida:** [Domande frequenti](coworker-guardrails.md#faq)

## Informazioni su Collaboratore {#about-cx-coworker}

Collaboratore è l’esperienza di conversazione di Adobe che si integra con le applicazioni aziendali per consentirti di lavorare in modo più efficiente, automatizzando l’esperienza del cliente e i flussi di lavoro di marketing nelle applicazioni Adobe. Invece di eseguire i passaggi di configurazione manuali uno alla volta, descrivi un obiettivo di business in linguaggio naturale e Coworker pianifica, esegue e convalida il lavoro.

Per ulteriori informazioni, consulta la documentazione di Collaborator:

* [Inizia a usare Chat per collaboratori](https://experienceleague.adobe.com/it/docs/coworker/content/chat/ui-guide){target="_blank"}: come accedere e navigare in Chat per collaboratori e dove è disponibile ogni esperienza.
* [Casi di utilizzo di Chat con i collaboratori](https://experienceleague.adobe.com/it/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"}: tutte le abilità di Campaign, gli strumenti dietro di esse e i prompt di esempio.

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
