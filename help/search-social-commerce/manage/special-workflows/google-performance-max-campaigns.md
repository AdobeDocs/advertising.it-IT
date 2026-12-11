---
title: Implementa [!DNL Google Ads] campagne con prestazione massima
description: Scopri il flusso di lavoro per la configurazione di [!DNL Google Ads] campagne con prestazione massima.
exl-id: 4208774c-e4dd-499d-987e-933fe073c04f
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/2vNnyo0W66ZuIZ3cY1nlSYWTjEPOiNXkc-ppbuxNMnI'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '334'
ht-degree: 0%
---
# Implementa [!DNL Google Ads] campagne con prestazione massima

Nelle campagne con prestazione massima di [!DNL Google Ads], non puoi impostare gruppi di annunci, annunci o parole chiave. Nelle impostazioni della campagna puoi invece specificare uno o più gruppi di risorse, che includono titoli, descrizioni e immagini caricate, loghi e [!DNL YouTube videos]. [!DNL Google Ads] combina automaticamente le risorse per distribuire annunci in base al canale (ad esempio [!DNL YouTube], [!DNL Gmail] o [!DNL Search]).

Nella vista [!UICONTROL Manage] > [!UICONTROL Campaigns] puoi visualizzare le campagne con prestazione massima esistenti, con i dati sulle prestazioni in formato tabella e grafico dell&#39;andamento. I dati sulle prestazioni a livello di campagna sono disponibili anche nei report e in Adobe Analytics (per gli inserzionisti con un&#39;integrazione di [Analytics](/help/integrations/analytics/overview.md)). I dati sulle prestazioni del gruppo di risorse sono disponibili in &quot;[[!UICONTROL Google Asset Group Performance Report]](/help/search-social-commerce/reports/management/specialty/google-asset-group-performance-report.md)&quot;. Per visualizzare i dati sulle prestazioni per le campagne con prestazione massima in [!DNL Analytics], la campagna deve utilizzare il [codice di tracciamento AMO ID aggiornato](https://experienceleague.adobe.com/en/docs/analytics/components/dimensions/amo-id#dimension-items) (che tiene traccia dell&#39;ID della campagna e dell&#39;ID del gruppo di annunci).

>[!NOTE]
>
>* Puoi caricare immagini e loghi o selezionarli dal tuo [!UICONTROL Asset Library]. I collegamenti ai feed di prodotto [!DNL Google Merchant Center] non sono supportati.
>* Sono disponibili solo le impostazioni richieste. Per le impostazioni facoltative, accedere all&#39;editor [!DNL Google Ads].
>* Il supporto per i gruppi di voci non è disponibile. Per gestire e visualizzare i dati per l&#39;elenco dei gruppi, accedere all&#39;editor [!DNL Google Ads].

## Passaggi per impostare [!DNL Google Ads] campagne con prestazione massima

Puoi impostare le campagne con prestazione massima singolarmente dalla vista [!UICONTROL Manage] > [!UICONTROL Campaigns].

1. [Crea una campagna](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create) con **[!UICONTROL Campaign Type]** impostato su **[!UICONTROL Performance Max]** nella scheda [!UICONTROL Basic Settings].

   Specificare le impostazioni nelle schede [!UICONTROL Campaign Details], [!UICONTROL Budget Options], [!UICONTROL Campaign Targeting] e [!UICONTROL URL Options]. Nella scheda [!UICONTROL Additional Campaign Information], immettere **[!UICONTROL Negative Keywords]**, immettere **[!UICONTROL Negative Websites]** e/o ignorare le opzioni **[!UICONTROL Campaign Tracking]**.

1. Nella sezione [!UICONTROL Asset Groups] delle impostazioni della campagna, crea gruppi di risorse e specifica le risorse per la campagna:

   1. Specifica le impostazioni per il primo gruppo di risorse, inclusi immagini, loghi e video [!DNL YouTube] facoltativi. È possibile caricare immagini e loghi o selezionarli da [!UICONTROL Asset Library]; per i video, è possibile immettere URL o selezionare video da [!UICONTROL Asset Library].

      Per informazioni sui requisiti e le specifiche, consulta le [descrizioni delle impostazioni del gruppo di risorse](/help/search-social-commerce/manage/campaigns/campaign-settings-google.md).

   1. Se necessario, aggiungi altri gruppi di risorse.

1. Fare clic su **[!UICONTROL Review and Save]**, rivedere le impostazioni e quindi fare clic su **[!UICONTROL Create]**.

1. (Facoltativo) Aggiungi la campagna a un portfolio ibrido per l’ottimizzazione.
