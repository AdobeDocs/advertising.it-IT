---
title: Crea un pixel [!DNL ChatGPT Ads]
description: Scopri come creare un pixel per un account [!DNL ChatGPT Ads] e copiarne il codice di installazione.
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
source-wordcount: '230'
ht-degree: 0%
---
# Crea un pixel [!DNL ChatGPT Ads]

*Gli annunci in [!DNL ChatGPT] sono una funzionalità pilota di[!DNL OpenAI]*

Un pixel [!DNL ChatGPT Ads] misura l&#39;attività del sito Web per un account [!DNL ChatGPT Ads]. Dopo aver creato e implementato il pixel, è possibile utilizzarlo come origine dati per [eventi di conversione](conversion-event-chatgpt-create.md). Ogni pixel viene salvato per l&#39;inserzionista selezionato e non può essere condiviso tra gli inserzionisti.

Prima di iniziare, [connetti il tuo account annuncio](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#create-account) a Search, Social e Commerce. La creazione di un pixel richiede l’autorizzazione per modificare le conversioni.

Per ulteriori informazioni sul funzionamento della misurazione della conversione in [!DNL ChatGPT Ads] e sul miglioramento della qualità della misurazione, vedere la [[!DNL ChatGPT Ads] documentazione sulla misurazione della conversione](https://help.openai.com/en/articles/20001409-conversion-measurement).

1. Nel menu principale, fare clic su **[!UICONTROL Goals]>[!UICONTROL Conversions]**.

1. Fare clic sulla scheda **[!UICONTROL ChatGPT Ads]**.

1. Selezionare l&#39;account dall&#39;elenco **[!UICONTROL ChatGPT ad account]**.

1. Fare clic su **[!UICONTROL Pixel]** e quindi su **[!UICONTROL Create pixel]** in alto a destra.

1. Immettere **[!UICONTROL Pixel name]** con 3-30 caratteri.

1. Fare clic su **[!UICONTROL Create pixel]**.

1. Nella finestra di dialogo **[!UICONTROL Copy Pixel Code]**, fai clic su ![Copia codice pixel](/help/search-social-commerce/assets/clone-new.png "Copia codice pixel ")**[!UICONTROL Copy pixel code]**&#x200B;accanto al codice.

   Per copiare **[!UICONTROL Pixel ID]** separatamente, fai clic su ![Copia ID pixel](/help/search-social-commerce/assets/clone-new.png "Copia ID pixel ")**[!UICONTROL Copy pixel ID]**&#x200B;accanto all&#39;ID.

1. Aggiungi il codice copiato a ogni pagina del sito web in cui desideri misurare l’attività e le conversioni. Segui le [!DNL OpenAI] [istruzioni per la misurazione della conversione](https://help.openai.com/en/articles/20001409-conversion-measurement) per implementare il pixel e gli eventi di cui vuoi tenere traccia.

Successivamente, [crea un evento di conversione](conversion-event-chatgpt-create.md) che utilizza il pixel come origine dati.

>[!MORELIKETHIS]
>
>* [Crea un [!DNL ChatGPT Ads] evento di conversione](conversion-event-chatgpt-create.md)
>* [[!DNL ChatGPT Ads] impostazioni campagna](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)
