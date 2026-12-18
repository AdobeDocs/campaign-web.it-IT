---
audience: end-user
title: Utilizzare l’attività Fine flusso di lavoro
description: Scopri come utilizzare l’attività End workflow
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '233'
ht-degree: 45%
---
# Fine {#end}

>[!CONTEXTUALHELP]
>id="acw_orchestration_end"
>title="Attività Fine"
>abstract="L’attività **Fine** consente di contrassegnare graficamente la fine di un flusso di lavoro. Quando sono disponibili più transizioni in entrata, utilizza la sezione **Set da unire** per selezionare le transizioni da collegare all’attività."

>[!CONTEXTUALHELP]
>id="acw_orchestration_end_sets"
>title="Set da unire"
>abstract="Seleziona le attività precedenti che desideri collegare come transizioni in entrata dell’attività **Fine**. Le attività selezionate vengono quindi collegate a **Fine**. Questa sezione viene visualizzata solo quando sono disponibili più transizioni in entrata da collegare all’attività."

>[!CONTEXTUALHELP]
>id="acw_orchestration_signal"
>title="Segnale esterno"
>abstract="segnaposto per la sezione sul segnale esterno nei parametri dell’attività Fine. Disponibile solo per le campagne orchestrate. NON ELIMINARE"

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come contrassegnare la fine di un flusso di lavoro con l&#39;attività finale facoltativa e utilizzare i set per unire per connettere le attività precedenti selezionate come transizioni in entrata, in modo che l&#39;area di lavoro mostri chiaramente dove termina il processo.

>[!ENDSHADEBOX]

L&#39;attività **End** è un&#39;attività **Controllo flusso**. Consente di contrassegnare graficamente la fine di un flusso di lavoro. Questa attività è facoltativa.

L’attività supporta più transizioni in entrata quando è disponibile più di una transizione in entrata.

Nella sezione **Set per partecipare**, controllare le attività precedenti che si desidera connettere come transizioni in entrata dell&#39;attività **End**. Le attività selezionate sono quindi collegate alla **Fine** nell&#39;area di lavoro del flusso di lavoro.

![Processo di configurazione deduplicazione flusso di lavoro](../assets/workflow-end.png)
