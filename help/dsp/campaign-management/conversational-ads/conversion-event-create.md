---
title: Crea un evento di conversione per [!DNL ChatGPT Ads]
description: Scopri come creare un evento di conversione basato su pixel per monitorare o ottimizzare le campagne ChatGPT Ads.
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
source-wordcount: '198'
ht-degree: 0%
---
# Crea un evento di conversione per [!DNL ChatGPT Ads]

*funzionalità Beta*

Un evento di conversione definisce un&#39;azione del sito Web da misurare per le campagne [!DNL ChatGPT Ads]. Quando configuri una [campagna](campaign-manage.md#campaign-settings), puoi selezionare gli eventi di conversione per definire quali azioni del sito web contano come conversioni per la campagna.

Prima di creare un evento, [crea un pixel di tracciamento](conversion-pixel-create.md) per lo stesso account di annuncio conversazionale da utilizzare come origine dell&#39;attività di conversione.

1. Nel menu principale, fare clic su **[!UICONTROL Conversational Ads Beta]**.

1. Nel sottomenu fare clic su **[!UICONTROL Conversions]**.

1. In alto a destra, seleziona un inserzionista e un account [!DNL ChatGPT Ads].

1. Fare clic sulla scheda **[!UICONTROL Conversion Events]**.

1. Fare clic su **[!UICONTROL Create event]**.

1. Specificare le impostazioni dell&#39;evento:

   * **[!UICONTROL Conversion name]:** Immettere un nome di 1-30 caratteri. Questo nome viene visualizzato nella generazione rapporti e nella configurazione della campagna.

   * **[!UICONTROL Data source]:** Select il pixel che invia l&#39;evento.

   * **[!UICONTROL Base event]:** Select l&#39;azione da tracciare, ad esempio *Ordine creato* o *Lead creato*. Per specificare un&#39;azione personalizzata, selezionare **[!UICONTROL Enter custom event]**, quindi immettere **[!UICONTROL Custom event name]**. Utilizzare 1-64 lettere minuscole, numeri, trattini bassi (`_`) o trattini (`-`). Un nome evento personalizzato non può essere un nome evento predefinito o `custom`.

   * **[!UICONTROL Attribution window]:** Select *7 giorni*, *14 giorni* o *30 giorni* (impostazione predefinita).

1. Fare clic su **[!UICONTROL Create event]**.

>[!MORELIKETHIS]
>
>* [Informazioni su [!DNL ChatGPT Ads] in DSP](about.md)
>* [Crea un pixel di tracciamento](conversion-pixel-create.md)
>* [Gestione campagne pubblicitarie conversazionali](campaign-manage.md)
