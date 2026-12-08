---
audience: end-user
title: Introduzione ai messaggi LINE
description: Scopri come creare e inviare messaggi LINE con l’interfaccia utente web di Adobe Campaign
feature: Line App
topic: Content Management
role: User
level: Beginner
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: d9d413df-4e9e-4906-bbbc-28c06c2ccf59
    internal-label: LINE App
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 7290952f735cb680130f7b8f2d09b781874c9508
workflow-type: tm+mt
source-wordcount: '213'
ht-degree: 17%
---
# Introduzione ai messaggi LINE {#get-started-line}

>[!CONTEXTUALHELP]
>id="acw_homepage_welcome_rn1"
>title="Canale LINE"
>abstract="Adobe Campaign ora supporta il canale LINE. Crea e invia messaggi LINE utilizzando contenuti di testo, immagini o video, in consegne autonome o in flussi di lavoro, insieme agli altri canali."
>additional-url="https://experienceleague.adobe.com/docs/campaign-web/v8/release-notes/release-notes.html?lang=it" text="Consulta le note sulla versione"

LINE è un’applicazione per la messaggistica istantanea gratuita, chiamate vocali e video, disponibile su tutti i dispositivi mobili e su PC. Puoi utilizzare Adobe Campaign per inviare messaggi LINE. Utilizza LINE nelle consegne autonome o nei flussi di lavoro, insieme agli altri canali.

![Esempio di messaggio LINE ricevuto su un dispositivo mobile](assets/line-message.png)

* **[!UICONTROL Consegne]**: crea una consegna LINE autonoma dal menu **[!UICONTROL Consegne]** nella barra a sinistra, in modo simile a SMS o push. [Ulteriori informazioni](send-line.md).

* **[!UICONTROL Flussi di lavoro]**: nell&#39;area di lavoro del flusso di lavoro, aggiungi un&#39;attività del canale **[!UICONTROL LINE]**, scegli un modello di consegna, quindi definisci il contenuto e le impostazioni nel dashboard di consegna. Ulteriori informazioni sulle attività dei canali in [questa sezione](../workflows/activities/channels.md).

  >[!NOTE]
  >
  >Nell&#39;attività **[!UICONTROL Genera pubblico]** che alimenta l&#39;attività del canale **[!UICONTROL LINE]**, modifica la dimensione di targeting in **[!UICONTROL Iscrizioni visitatore]**. Assicurati di abilitare **[!UICONTROL Mostra tutti gli schemi]** nel pannello laterale. Il selettore del modello di consegna diventa disponibile solo una volta impostata questa dimensione di targeting.
