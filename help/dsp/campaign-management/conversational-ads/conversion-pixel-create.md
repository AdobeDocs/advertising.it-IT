---
title: Crea un pixel di tracciamento per [!DNL ChatGPT Ads]
description: Scopri come creare un pixel di tracciamento e copiarne il codice per misurare l’attività del sito web per gli annunci ChatGPT.
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 5c8abd9803b9b84634160c93c29da110e232b2a0
workflow-type: tm+mt
source-wordcount: '195'
ht-degree: 0%
---
# Crea un pixel di tracciamento per [!DNL ChatGPT Ads]

*funzionalità Beta*

Creare un pixel di tracciamento per inviare l&#39;attività del sito Web a [!DNL ChatGPT Ads]. Un pixel appartiene a un [account annuncio conversazionale](account-manage.md) e non può essere condiviso tra account. Dopo aver creato il pixel, [crea un evento di conversione che utilizza il pixel](conversion-event-create.md). Ogni campagna può specificare eventi di conversione da ottimizzare o monitorare.

Questi pixel di tracciamento vengono gestiti separatamente dalle metriche di conversione nella vista [!UICONTROL Settings] > [!UICONTROL Conversions] di DSP.

1. Nel menu principale, fare clic su **[!UICONTROL Conversational Ads Beta]**.

1. Nel sottomenu fare clic su **[!UICONTROL Conversions]**.

1. In alto a destra, seleziona un inserzionista e un account [!DNL ChatGPT Ads].

1. Fare clic sulla scheda **[!UICONTROL Pixels]**.

1. Fare clic su **[!UICONTROL Create pixel]**.

1. Immettere **[!UICONTROL Pixel name]** di 3-30 caratteri.

1. Fare clic su **[!UICONTROL Create pixel]**.

1. Nella finestra di dialogo **[!UICONTROL Copy pixel code]**, fai clic su **[!UICONTROL Copy pixel code]** per copiare il codice.

   Puoi anche fare clic su **[!UICONTROL Copy pixel ID]** per copiare l&#39;ID separatamente.

1. Fare clic su **[!UICONTROL Done]**.

1. Aggiungi il codice pixel a ogni pagina del sito web in cui desideri misurare l’attività.

Per informazioni sull&#39;implementazione del pixel e sull&#39;invio degli eventi, vedere la [!DNL OpenAI] [documentazione sulla misurazione della conversione](https://help.openai.com/en/articles/20001409-conversion-measurement){target="_blank"}.

Quindi, [crea un evento di conversione che utilizza il pixel](conversion-event-create.md).

>[!MORELIKETHIS]
>
>* [Informazioni su [!DNL ChatGPT Ads] in DSP](about.md)
>* [Crea un evento di conversione](conversion-event-create.md)
>* [Gestione campagne pubblicitarie conversazionali](campaign-manage.md)
