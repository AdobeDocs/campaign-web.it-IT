---
audience: end-user
title: Informazioni sulla quarantena
description: Comprendere la gestione degli indirizzi in quarantena
exl-id: 4fddabbe-39ab-418b-a87c-f86fe96fa28b
TQID: 'https://experienceleague.adobe.com/HRR7lWqh4GbMQiZ-Wm7EHr60452-HusFd0e4cG2G11E'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '469'
ht-degree: 1%
---
# Gestione della quarantena {#quarantines}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come utilizzare la quarantena, che esclude gli indirizzi non validi dalle destinazioni di consegna, il motivo per cui gli indirizzi vengono messi in quarantena e individuare gli indirizzi e-mail, i numeri di telefono e i token del dispositivo messi in quarantena per proteggere la reputazione del mittente.

>[!ENDSHADEBOX]

Adobe Campaign gestisce gli indirizzi in quarantena per i canali e-mail, push e SMS.

La quarantena si applica solo a un **indirizzo e-mail**, un **numero di telefono** o un **token dispositivo**, ma non al profilo stesso. Ad esempio, un profilo il cui indirizzo e-mail è in quarantena può essere aggiornato con un nuovo indirizzo. Il profilo potrebbe quindi essere nuovamente oggetto di targeting tramite azioni di consegna. Allo stesso modo, se due profili condividono lo stesso numero di telefono, entrambi saranno interessati se il numero viene messo in quarantena.

>[!CAUTION]
>
>In Adobe Campaign la quarantena è soggetta a distinzione maiuscole/minuscole.

## Cos’è la quarantena {#quarantines-what}

La quarantena è il metodo utilizzato per **gestire indirizzi non validi nelle consegne**.

Se una consegna ha un’alta percentuale di indirizzi non validi, può essere considerata spam. La gestione di tali indirizzi con la quarantena aiuta a evitare che vengano dai provider Internet. Questo è importante per mantenere la tua reputazione.

Quando un indirizzo viene messo in quarantena in Adobe Campaign, il profilo viene escluso automaticamente dal target durante l’analisi della consegna.

La quarantena riduce i costi di invio degli SMS escludendo numeri di telefono errati dalle consegne.

Ulteriori informazioni sulle quarantene sono disponibili nella [documentazione di Campaign v8 (console)](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/failures/quarantines){target="_blank"}.

## Perché un indirizzo viene messo in quarantena {#quarantines-why}

Molti motivi possono mettere un indirizzo in quarantena:

* Per gli SMS, numeri di telefono errati
* Per gli SMS, quando il profilo risponde a un messaggio SMS con una parola chiave come &quot;STOP&quot;
* Per l’e-mail, quando il messaggio viene segnalato come spam. Il messaggio viene automaticamente reindirizzato a una casella di posta tecnica gestita da Adobe. L’indirizzo e-mail dell’utente viene quindi messo automaticamente in quarantena con lo stato di.
* Un indirizzo e-mail può essere messo in quarantena, ad esempio, quando la cassetta postale è piena, se l’indirizzo non esiste o se il server e-mail non è disponibile.

Ulteriori informazioni sugli errori di consegna nella [documentazione di Campaign v8 (console)](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/failures/delivery-failures){target="_blank"}.

## Dove trovare gli indirizzi di quarantena {#quarantines-where}

Puoi visualizzare tutti gli indirizzi in quarantena nella tua istanza in **[!UICONTROL Explorer]** > **[!UICONTROL Amministrazione]** > **[!UICONTROL Gestione campagne]** > **[!UICONTROL Gestione non deliverable]** > **[!UICONTROL Indirizzi e non deliverable]**. In questa sezione sono elencati gli elementi messi in quarantena per i canali e-mail, SMS e di notifiche push.

![Posizione di quarantena nell&#39;interfaccia di Adobe Campaign](assets/quarantine_location.png){zoomable="yes"}

Puoi anche accedere a un rapporto sulla quarantena nella tua istanza:

![Quarantena rapporti nell&#39;interfaccia di Adobe Campaign](assets/quarantine_reports.png){zoomable="yes"}

Per ogni consegna, puoi controllare il rapporto di riepilogo della consegna. Mostra il numero di indirizzi in quarantena nel target di consegna:

![Rapporto di riepilogo delle consegne con indirizzi messi in quarantena](assets/quarantine_delivery.png){zoomable="yes"}

Puoi esplorare altre opzioni per gestire gli indirizzi in quarantena nella console Adobe Campaign. [Ulteriori informazioni](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/failures/quarantines#access-quarantined-addresses).