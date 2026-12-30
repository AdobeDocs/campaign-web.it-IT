---
title: Gestisci account esterno
description: Scopri come configurare gli account esterni
exl-id: 99648377-112b-428a-8faf-5268d730f19a
TQID: 'https://experienceleague.adobe.com/ZkfG6g4YYAkefJI1Pi7xsdulm1zS1BFJdXBTS37x2T8'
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
source-wordcount: '249'
ht-degree: 4%
---
# Account esterni per l’integrazione delle soluzioni Adobe {#integration-external-account}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come configurare l&#39;account esterno Adobe Experience Cloud definendo le impostazioni di connessione IMS, le credenziali client e i dettagli dell&#39;organizzazione, in modo da poterti connettere alla console Adobe Campaign utilizzando un Adobe ID.

>[!ENDSHADEBOX]

A seconda del tipo di account esterno Adobe Solution Integration selezionato, segui i passaggi seguenti per configurare le impostazioni di connessione e account per un’integrazione perfetta con i servizi Adobe.

## Adobe Experience Cloud

Per connetterti alla console Adobe Campaign utilizzando un Adobe ID, devi configurare l’account esterno Adobe Experience Cloud (MAC).

![Schermata che mostra i campi di configurazione dell&#39;account esterno Adobe Experience Cloud MAC.](assets/external-MAC.png)

Per configurare l&#39;account esterno **[!UICONTROL Adobe Experience Cloud]**, compila i campi seguenti:

* **[!UICONTROL Server IMS]**

  URL del server IMS. Assicurati che le istanze di stage e produzione puntino allo stesso endpoint di produzione IMS.

* **[!UICONTROL Ambito IMS]**

  Gli ambiti definiti qui devono essere un sottoinsieme di quelli per i quali è stato eseguito il provisioning da IMS.

* **[!UICONTROL Identificatore client IMS]**

  ID del client IMS.

* **[!UICONTROL Segreto client IMS]**

  Credenziali del segreto client IMS.

* **[!UICONTROL Server di richiamata]**

  URL di accesso dell’istanza di Adobe Campaign.

* **[!UICONTROL ID organizzazione IMS]**

  ID della tua organizzazione. Per trovare il tuo ID organizzazione, fai riferimento a [questa pagina](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=it){target=_blank}.

* **[!UICONTROL Maschera di associazione]**

  Sintassi che consentirà la sincronizzazione dei nomi di configurazione nel dashboard di Enterprise con i gruppi in Adobe Campaign.

* **[!UICONTROL Server]**

  URL dell’istanza Adobe Experience Cloud.

* **[!UICONTROL Tenant]**

  Nome del tenant Adobe Experience Cloud.
