---
title: Guardrail e domande frequenti
description: Scopri i guardrail che ti tengono sotto controllo quando utilizzi Adobe Coworker in Adobe Campaign, l’ambito corrente e le domande frequenti
feature: Overview
role: User
level: Beginner
mini-toc-levels: 2
exl-id: e0f68a8c-2c03-4305-bb89-19cd262f38c3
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
source-wordcount: '364'
ht-degree: 0%
---
# Guardrail e domande frequenti {#coworker-guardrails}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come Coworker ti mantiene sotto controllo, cosa è supportato oggi e come rispondere alle domande frequenti.

>[!ENDSHADEBOX]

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

* **Quali versioni di Campaign sono supportate da Coworker?**

  Le abilità di collaboratore funzionano con Adobe Campaign v8. Campaign Classic v7 e Campaign Standard non sono supportati.

* **Collaboratore può inviare una consegna?**

  No. Il collaboratore può creare e preparare una consegna che verifica il targeting e la personalizzazione, ma l’invio e la pianificazione rimangono in Campaign.

* **Collaboratore può modificare i dati senza la mia approvazione?**

  No. Tutto ciò che scrive in Campaign richiede prima l’approvazione e le autorizzazioni Campaign si applicano a ogni azione.

* **Dove posso trovare l&#39;elenco completo delle abilità e degli strumenti di Campaign?**

  Consulta [Casi di utilizzo di Chat con i collaboratori: Campaign](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"}.
