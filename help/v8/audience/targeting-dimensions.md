---
title: Dimensioni di targeting e filtro
description: Ulteriori informazioni sulle dimensioni di targeting e filtro nell’interfaccia utente web di Adobe Campaign
exl-id: b910649a-7300-4f99-8f40-3a8965572ee9
TQID: 'https://experienceleague.adobe.com/MhYxb45yBenENo-YGBuRDE28l-0Rq891a5PyTS2FlFQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '623'
ht-degree: 15%
---
# Dimensioni di targeting e filtro {#targeting-dimensions}

>[!CONTEXTUALHELP]
>id="acw_orchestration_build_audience_dimension"
>title="Selezionare una dimensione targeting"
>abstract="La dimensione targeting consente di definire la popolazione target dell’operazione: destinatari, beneficiari del contratto, operatore, iscritti, ecc. Per impostazione predefinita, per le e-mail e gli SMS, la destinazione è selezionata dalla tabella incorporata Destinatari. Per le notifiche push, la dimensione di destinazione predefinita è Applicazioni in abbonamento."

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come utilizzare le dimensioni di targeting per definire la popolazione gestita dalle attività del flusso di lavoro e filtrare le dimensioni per applicare criteri dai dati correlati, in modo da poter perfezionare le query senza modificare la popolazione di destinazione.

>[!ENDSHADEBOX]

La dimensione di targeting, nota anche come mappatura target, è il tipo di dati che un’operazione gestisce. Definisce la popolazione target, ad esempio profili, beneficiari del contratto, operatori o abbonati. La dimensione di filtro consente di applicare filtri alla popolazione target facendo riferimento a criteri correlati senza modificare la dimensione di targeting principale.

## Dimensioni targeting {#targeting}

La dimensione di targeting di un flusso di lavoro è definita dalla prima attività **[!UICONTROL Genera pubblico]** e viene utilizzata in tutte le attività successive fino alla fine del flusso di lavoro. Ad esempio, quando esegui una query sui profili dal database, la transizione in uscita contiene dati di tipo &quot;destinatario&quot;, che vengono trasmessi all’attività successiva.

Cambiare la dimensione di targeting in un flusso di lavoro utilizzando [Cambia attività dimensione](../workflows/activities/change-dimension.md). Ciò consente di eseguire query sul database su una tabella specifica, ad esempio acquisti o abbonamenti, e quindi di modificare la dimensione di targeting in Destinatari per inviare le consegne ai profili corrispondenti.

Quando si seleziona una dimensione di targeting (nelle impostazioni del flusso di lavoro o in attività come **Genera pubblico**, **Riconciliazione** o **Modifica dimensione**), per impostazione predefinita viene visualizzato un elenco degli schemi comunemente utilizzati. Per visualizzare tutti gli schemi disponibili, attiva il pulsante **[!UICONTROL Mostra tutti gli schemi]**. La selezione delle opzioni viene salvata per ogni utente.

![Schermata che mostra l&#39;interfaccia della dimensione di targeting con il pulsante &quot;Mostra tutti gli schemi&quot; abilitato.](assets/targeting-dimension-show-all.png){zoomable="yes"}

Per impostazione predefinita, i modelli di consegna e-mail e SMS sono destinati ai profili. La dimensione di destinazione utilizza i campi della tabella **nms:recipient**. Per le notifiche push, la dimensione di destinazione predefinita è **Subscriber applications nms:appSubscriptionRcp**, collegata alla tabella dei destinatari.

Utilizza altre mappature di destinazione incorporate nei flussi di lavoro e nelle consegne, come elencato di seguito:

| Nome | Utilizza per consegnare a | Schema |
|-----------------------|-------------------------------------------------------|-------------------------|
| Destinatari | Profili/destinatari (tabella dei destinatari incorporata) | nms:recipient |
| Visitatori | Visitatori i cui profili sono stati raccolti tramite riferimento (viral marketing per ex) | nms:visitor |
| Abbonamenti | Profili abbonati a un servizio di informazioni, ad esempio una newsletter | nms:subscription |
| Abbonamenti visitatore | Visitatori abbonati a un servizio di informazioni | nms:visitorSub |
| Operatori | Operatori Adobe Campaign | nms:operator |
| File esterno | Consegna tramite un file contenente tutte le informazioni richieste | Nessuno schema collegato, nessuna destinazione immessa |
| Applicazioni in abbonamento | Profili abbonati a un’applicazione | nms:appSubscriptionRcp |

Inoltre, crea nuove mappature di destinazione in base a esigenze specifiche. Esegui questa operazione solo dalla console client. Ulteriori informazioni sono disponibili nella [documentazione di Campaign v8 (console client)](https://experienceleague.adobe.com/docs/campaign/campaign-v8/audience/add-profiles/target-mappings.html?lang=it#new-mapping){target="_blank"}.

## Filtrare le dimensioni {#filtering}

La dimensione di targeting ti consente di definire la popolazione target dell’operazione: destinatari, beneficiari del contratto, operatore, abbonati, ecc. La dimensione di filtro consente di applicare filtri a questa popolazione facendo riferimento a dati correlati senza modificare la dimensione di targeting principale. Ad esempio, puoi selezionare la popolazione in base a criteri specifici, come i titolari di contratto o gli abbonati alle newsletter.

Le dimensioni filtro sono disponibili solo nell&#39;attività **Genera pubblico**.

Per selezionare i clienti che hanno sottoscritto una polizza di assicurazione sulla vita per oltre 5 anni, scegliere quanto segue:

* Dimensione di targeting: **Client**
* Dimensione filtro: **Titolare del contratto**.

È quindi possibile definire le condizioni di filtro all&#39;interno dell&#39;attività **Genera pubblico**. Consulta [questa pagina](../workflows/activities/build-audience.md).

Durante la selezione delle dimensioni di targeting, nell’interfaccia vengono visualizzate solo le dimensioni di filtro compatibili. Queste due dimensioni devono essere correlate, pertanto il contenuto dell’elenco di dimensioni filtro dipende dalla dimensione di targeting selezionata nel primo campo.
