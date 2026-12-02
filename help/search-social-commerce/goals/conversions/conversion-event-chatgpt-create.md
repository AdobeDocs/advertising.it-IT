---
title: Crea un evento di conversione [!DNL ChatGPT Ads]
description: Scopri come creare un evento di conversione per un account [!DNL ChatGPT Ads] e associarlo a una campagna.
feature: Conversions
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: e6916c1b-e939-4e0b-99f5-768e83e1e99f
    internal-label: Conversion tracking
subfeature_v2:
  - id: d068b149-b9d1-421c-9033-a51495366ddc
    internal-label: Conversions
source-git-commit: fe08aecf6e525edee125f7022160b14451492b25
workflow-type: tm+mt
source-wordcount: '314'
ht-degree: 0%
---
# Crea un evento di conversione [!DNL ChatGPT Ads]

*Gli annunci in [!DNL ChatGPT] sono una funzionalità pilota di[!DNL OpenAI]*

Un evento di conversione definisce l’azione che desideri misurare, ad esempio un acquisto o una registrazione. Creare l&#39;evento per un account [!DNL ChatGPT Ads] e associarlo a una campagna.

Prima di iniziare, [crea e implementa un pixel](conversion-pixel-chatgpt-create.md) per l&#39;account. La creazione di un evento di conversione richiede l’autorizzazione per modificare le conversioni.

## Creare un evento di conversione

1. Nel menu principale, fare clic su **[!UICONTROL Goals]>[!UICONTROL Conversions]**.

1. Fare clic sulla scheda **[!UICONTROL ChatGPT Ads]**.

1. Selezionare l&#39;account dall&#39;elenco **[!UICONTROL ChatGPT ad account]**.

1. Fare clic su **[!UICONTROL Conversion Events]** e quindi su **[!UICONTROL Create conversion event]** in alto a destra.

1. Specificare le [impostazioni evento di conversione](#conversion-event-settings).

1. Fare clic su **[!UICONTROL Create event]**.

La creazione di un evento in Search, Social e Commerce non implementa l’evento sul sito web. Segui le [!DNL OpenAI] [istruzioni per la misurazione della conversione](https://help.openai.com/en/articles/20001409-conversion-measurement) per inviare l&#39;evento corrispondente dal tuo sito Web.

## Impostazioni evento di conversione {#conversion-event-settings}

**[!UICONTROL Conversion name]:** Un nome con 1-30 caratteri. Il nome viene visualizzato nella generazione rapporti e nella configurazione della campagna.

**[!UICONTROL Data source]:** pixel che invia l&#39;evento. Select un pixel esistente per l’account. Se non sono disponibili pixel, [crea prima un pixel](conversion-pixel-chatgpt-create.md).

**[!UICONTROL Base event]:** Azione da tracciare, ad esempio *[!UICONTROL Order created]* o *[!UICONTROL Registration completed]*.

Per specificare un evento personalizzato, selezionare *[!UICONTROL Enter custom event]* e immettere il nome dell&#39;evento. Utilizza da 1 a 64 lettere minuscole, numeri, trattini bassi o trattini. Il nome non può essere un nome di evento predefinito e deve corrispondere all’evento personalizzato inviato dal sito web.

**[!UICONTROL Attribution window]:** Periodo utilizzato per attribuire conversioni alle interazioni degli annunci: *[!UICONTROL 7 days]*, *[!UICONTROL 14 days]* o *[!UICONTROL 30 days]*. Il valore predefinito è *[!UICONTROL 30 days]*.

## Associare l’evento a una campagna

Quando [crei o modifichi una campagna](/help/search-social-commerce/manage/campaigns/campaign-manage.md), seleziona l&#39;evento in **[!UICONTROL Conversion events]** nella scheda **[!UICONTROL Campaign Details]**.

* Per una nuova campagna con obiettivo *[!UICONTROL Conversions]*, selezionare esattamente un evento. Non puoi modificare l’evento dopo aver salvato la campagna.

* Per le campagne con l&#39;obiettivo *[!UICONTROL Clicks]* o *[!UICONTROL Reach]*, è possibile selezionare più eventi.

Per visualizzare le prestazioni di conversione, [aggiungi le metriche di conversione alla visualizzazione della campagna](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-set-edit-sort-icon.md).

>[!MORELIKETHIS]
>
>* [Crea un [!DNL ChatGPT Ads] pixel](conversion-pixel-chatgpt-create.md)
>* [[!DNL ChatGPT Ads] impostazioni campagna](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)
