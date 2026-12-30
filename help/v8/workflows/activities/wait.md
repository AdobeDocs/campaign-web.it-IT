---
audience: end-user
title: Utilizzare l’attività Attendi nei flussi di lavoro
description: Scopri come utilizzare l’attività Attendi nei flusso di lavoro
exl-id: 970953a1-0091-477c-9f52-596af3a8857d
TQID: 'https://experienceleague.adobe.com/pe-T3-3w5HaS0pNOZITNC1YS5hiJpj3H3P1eM0GmXb8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '224'
ht-degree: 38%
---
# Attendere {#wait}

>[!CONTEXTUALHELP]
>id="acw_orchestration_wait"
>title="Attività attendi"
>abstract="L’attività **Attendi** viene utilizzata per ritardare la transizione da un’attività a un’altra."

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come inserire un ritardo tra le attività del flusso di lavoro con Attendi, impostarne la durata e l&#39;unità di tempo e seguire un esempio di invio di un SMS dopo un invito e-mail in modo che i messaggi raggiungano i destinatari al momento giusto.

>[!ENDSHADEBOX]

L’attività **Attendi** è un’attività di **Controllo del flusso**. Consente di trascorrere un certo periodo di tempo tra l’esecuzione di due attività. Ad esempio, può essere utilizzato per attendere diversi giorni dopo un’attività di consegna e-mail, quindi per analizzare le aperture e i clic generati durante questo periodo prima di eseguire operazioni di follow-up, ad esempio l’invio di un promemoria e-mail o la creazione di un pubblico.

## Configurazione {#wait-configuration}

Per configurare l’attività **Attendi**, segui questi passaggi:

1. Aggiungi un’attività **Attendi** nel flusso di lavoro.

1. Specifica la **Durata** dell’attesa tra le transizioni in entrata e in uscita.

1. Select l&#39;unità di tempo nel campo **Periodi**: secondi, minuti, ore o giorni.

## Esempio {#wait-example}

L’esempio seguente illustra l’attività **Attendi** in un caso d’uso tipico. Viene inviato un invito e-mail a un evento. Dopo 24 ore, una consegna SMS viene inviata alla stessa popolazione.

![Esempio di flusso di lavoro che utilizza l&#39;attività Attendi per inviare un SMS 24 ore dopo un invito e-mail.](../assets/workflow-wait-example.png)