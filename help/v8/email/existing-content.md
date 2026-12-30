---
audience: end-user
title: Importare il contenuto dell’e-mail
description: Scopri come importare il contenuto dell’e-mail
exl-id: ef9c8e6f-f422-404e-9ebb-a89d1bd45e7f
TQID: 'https://experienceleague.adobe.com/tBeOFkGoxZ-QYEt6dse2-1KSiE318onNSEtGTYzTCO8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '370'
ht-degree: 42%
---
# Importare il contenuto dell’e-mail {#existing-content}

>[!CONTEXTUALHELP]
>id="acw_deliveries_email_import_content"
>title="Utilizzare un contenuto e-mail esistente"
>abstract="E-mail designer consente di importare contenuti HTML esistenti. Tali contenuti possono essere un file HTML con un foglio di stile incorporato o una cartella .zip con il file HTML, il foglio di stile (.css) e le immagini."

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come importare un file HTML o un pacchetto ZIP nel Designer e-mail, convertire il contenuto da modificare e salvare l&#39;e-mail risultante come modello, in modo da poter riutilizzare il contenuto HTML già in tuo possesso.

>[!ENDSHADEBOX]

Puoi importare i contenuti HTML esistenti in E-mail designer. Tali contenuti possono essere:

* un **file HTML** con un foglio di stile incorporato;
* Una cartella **.zip** con il file HTML, il foglio di stile (.css) e le immagini.

>[!NOTE]
>
>La struttura del file .zip non è soggetta a specifici vincoli. Tuttavia, i riferimenti devono essere relativi e coerenti con la struttura ad albero della cartella .zip.

>[!IMPORTANT]
>
>Non utilizzare il tag HTML `<base>` nel contenuto dell&#39;e-mail. Per motivi di sicurezza, questo tag non è supportato e può impedire il caricamento del contenuto nell’editor di contenuti. Utilizza invece URL assoluti per i collegamenti e le risorse esterne.

➡️ [Guarda un video su questa funzione](#video)

Per importare un file contenente contenuti HTML, attieniti alla procedura seguente.

1. Nella pagina Home di [E-mail designer](get-started-email-designer.md), seleziona **[!UICONTROL Importa HTML]**.

   ![Schermata che mostra l&#39;opzione Importa HTML nella home page di E-mail Designer.](assets/html-import.png){zoomable="yes"}

1. Trascina e rilascia il file HTML o .zip che contiene il tuo contenuto HTML e fai clic su **[!UICONTROL Importa]**.

1. Una volta caricato il contenuto HTML, questo sarà in **[!UICONTROL Modalità di compatibilità]**.

   In questa modalità, puoi personalizzare il testo, aggiungere collegamenti o includere risorse nel contenuto.

   ![Schermata che mostra il contenuto HTML caricato in modalità di compatibilità.](assets/html-imported.png){zoomable="yes"}

1. Per sfruttare i componenti di contenuto di E-mail Designer, accedi alla scheda **[!UICONTROL HTML converter]** e fai clic su **[!UICONTROL Converti]**.

   ![Schermata che mostra la scheda del convertitore HTML e il pulsante Converti.](assets/html-imported-2.png){zoomable="yes"}

   >[!NOTE]
   >
   >L’utilizzo di un tag `<table>` come primo livello in un file HTML può causare la perdita di stile, incluse le impostazioni di sfondo e larghezza nel tag del livello superiore.

1. Personalizza il file importato in base alle esigenze con le funzionalità di E-mail Designer. [Ulteriori informazioni](content-components.md)

## Video dimostrativo {#video}

Scopri come creare un’e-mail caricando HTML, renderla compatibile con E-mail Designer e convertirla in un modello.

>[!VIDEO](https://video.tv.adobe.com/v/3447040/?captions=ita&quality=12)