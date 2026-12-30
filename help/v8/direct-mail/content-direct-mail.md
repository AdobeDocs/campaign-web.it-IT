---
audience: end-user
title: Progettare una consegna direct mail
description: Scopri come progettare la consegna di direct mailing con Adobe Campaign Web
exl-id: aefba651-4125-4b1e-992f-1fe90fd95e4c
TQID: 'https://experienceleague.adobe.com/fKC3OQ7C-LxYlcHO3IuQt-dI6Ju3jn8ywPxzLzhfbwg'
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
source-wordcount: '681'
ht-degree: 17%
---
# Progettare il file di estrazione {#design-direct-mail}

>[!CONTEXTUALHELP]
>id="acw_directmail_content"
>title="Contenuto del file di estrazione"
>abstract="Fai clic sul pulsante **Modifica contenuto** per iniziare a progettare il file di estrazione richiesto dal provider di direct mail. Questo consente di definire le proprietà del file, come l’etichetta e il formato, e di specificare le colonne che desideri includere nel file."

>[!CONTEXTUALHELP]
>id="acw_directmail_properties_file"
>title="Proprietà file"
>abstract="Configura le proprietà del file di estrazione, ad esempio il nome e il formato. Puoi personalizzare il nome del file utilizzando gli attributi del database utilizzando l’editor di espressioni."

>[!CONTEXTUALHELP]
>id="acw_directmail_properties_content"
>title="Contenuto"
>abstract="In questa sezione, specifica le colonne da visualizzare nel file di estrazione. Al termine, puoi visualizzare l’anteprima del file di estrazione utilizzando il pulsante **Simula contenuto**."

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come configurare le proprietà del file di estrazione, incluso un nome di file personalizzato con gli attributi del database e le relative colonne, in modo che il file contenga i dati di cui il provider di direct mailing ha bisogno.

>[!ENDSHADEBOX]

Per progettare il contenuto del file di estrazione generato dalla consegna di direct mailing, fai clic sul pulsante **[!UICONTROL Modifica contenuto]** nella pagina di consegna, quindi configura le proprietà e il contenuto del file.

## Configurare le proprietà del file di estrazione {#properties}

1. Nel campo **[!UICONTROL Nome file]**, specifica il nome desiderato per il file di estrazione. Puoi personalizzare il nome del file utilizzando gli attributi del database. A questo scopo, fai clic sull&#39;icona **[!UICONTROL Apri finestra di dialogo per personalizzazione]** per aprire l&#39;editor espressioni. [Scopri come personalizzare i contenuti](../personalization/personalize.md)

1. Nel campo **[!UICONTROL Formato file]** scegliere il formato desiderato per il file di estrazione: **Testo**, **Testo con colonne a larghezza fissa**, **CSV (Excel)** o **XML**.

1. Espandi la sezione **[!UICONTROL Formato estrazione]** per accedere a opzioni specifiche relative al formato del file di estrazione. I valori disponibili dipendono dal formato selezionato.

   +++ Opzioni di formato di estrazione disponibili

   * **[!UICONTROL Utilizza la prima riga come intestazione di colonna]** (formato Testo/CSV (Excel)): attiva questa opzione per utilizzare la prima colonna come intestazione.
   * **[!UICONTROL Separatore colonne]** (formato testo): specificare il carattere da utilizzare come separatore colonne nel file di estrazione.
   * **[!UICONTROL Delimitatore stringa]** (formato testo): specifica come delimitare le stringhe nel file di estrazione.
   * **[!UICONTROL Fine riga]** (formato testo): specifica come delimitare la fine delle righe nel file di estrazione.
   * **[!UICONTROL Codifica]**: scegli la codifica del file di estrazione. La codifica predefinita è **Latin-1 (1252)**. Durante la creazione delle consegne di direct mailing indirizzate a destinatari in lingue CJK (giapponese, coreano, cinese semplificato e cinese tradizionale), seleziona invece **UTF-8 (65001)**. Latin-1 non può rappresentare caratteri CJK e darà luogo a un’anteprima di file vuota.
   * **[!UICONTROL Formato data e separatori]**: specificare la modalità di formattazione delle date nel file di estrazione.
   * **[!UICONTROL Formato numero]**: specificare la modalità di formattazione dei numeri nel file di estrazione.
   * **[!UICONTROL Esporta etichette anziché valori interni delle enumerazioni]**: attiva questa opzione se esporti valori di enumerazione e desideri recuperare le etichette di colonna, che sono più facili da comprendere, anziché gli ID interni.

   +++

1. Attiva l&#39;opzione **[!UICONTROL Quantità richiesta]** per limitare il numero di destinatari per la consegna.

   ![Schermata che mostra le opzioni di configurazione dei dettagli del contenuto per il file di estrazione.](assets/dm-content-details.png){zoomable="yes"}

## Configurare le colonne del file di estrazione {#content}

Nella sezione **[!UICONTROL Contenuto]**, specifica le colonne da visualizzare nel file di estrazione. Per farlo, segui questi passaggi:

1. Fare clic sul pulsante **[!UICONTROL Aggiungi attributo]** per creare una nuova colonna.
1. Scegli l’attributo da visualizzare nella colonna, quindi conferma. È possibile utilizzare l&#39;editor espressioni per selezionare l&#39;attributo facendo clic sul pulsante **[!UICONTROL Modifica espressione]**. [Scopri come selezionare gli attributi e aggiungerli ai preferiti](../get-started/attributes.md)

   ![Schermata che mostra il pulsante Aggiungi attributo e le opzioni per l&#39;aggiunta di attributi al file di estrazione.](assets/dm-add-attribute.png)

1. Una volta aggiunta la colonna, puoi modificarne l’etichetta e l’attributo associato utilizzando l’icona Modifica.
1. Ripeti questi passaggi per aggiungere tutte le colonne necessarie per il file di estrazione.
1. Per ordinare il file di estrazione utilizzando una delle colonne, fare clic sull&#39;icona nella colonna **[!UICONTROL Ordinamento]** e selezionare il metodo di ordinamento desiderato.
1. Per modificare la posizione di una colonna, utilizzare le frecce su e giù.

![Schermata che mostra le opzioni di configurazione degli attributi per il file di estrazione.](assets/dm-content-attributes.png)

Ora puoi visualizzare in anteprima il file di estrazione e inviare la consegna per generare il file di estrazione. [Scopri come testare e inviare messaggi di direct mailing](send-direct-mail.md)
