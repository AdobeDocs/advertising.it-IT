---
title: Implementa [!DNL Google Ads] campagne acquisti
description: Scopri il flusso di lavoro per la configurazione di [!DNL Google Ads] campagne di acquisto.
exl-id: d80370d9-534d-4854-b7d3-1384a84320ad
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/9xk2sCRBNJdRI1az99RyUkAlL-8P9s3OD70Htmnt4r8'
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
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '467'
ht-degree: 0%
---
# Implementa [!DNL Google Ads] campagne acquisti

Gli annunci nelle campagne di acquisto utilizzano i dati sui prodotti nel feed di prodotto [!DNL Google Merchant Center] esistente, invece delle parole chiave, per decidere come e dove visualizzare gli annunci.

[!DNL Google Ads] campagne possono eseguire il targeting di [!DNL Google Shopping Network] utilizzando [!UICONTROL Campaign Type] &quot;[!UICONTROL Shopping Network].&quot; Le impostazioni per le campagne [!DNL Google Shopping] includono una priorità ([!UICONTROL High], [!UICONTROL Medium] o [!UICONTROL Low]). Facoltativamente, puoi visualizzare le informazioni sull’inventario locale negli annunci di acquisto utilizzando un’impostazione a livello di campagna.

Puoi controllare quali prodotti vengono visualizzati con gli annunci di acquisto configurando *[gruppi di prodotti](/help/search-social-commerce/manage/product-groups-manage.md)* a livello di gruppo di annunci. I gruppi di prodotti si basano su qualsiasi attributo di prodotto (categoria, tipo di prodotto, marchio, condizione, ID prodotto ed etichette personalizzate) ed è possibile creare fino a sette livelli di gruppi di prodotti da includere o escludere dalla gara, escluso &quot;[!UICONTROL All Products]&quot;. Puoi impostare le offerte al livello più basso dei gruppi di prodotti, utilizzando la stessa offerta per tutti i prodotti corrispondenti. Se lo stesso prodotto è incluso in più campagne, [!DNL Google Ads] utilizza prima la priorità a livello di campagna per determinare quale campagna (e l&#39;offerta associata) è idonea per l&#39;asta di annunci. Se tutte le campagne hanno la stessa priorità, la campagna con l’offerta più elevata è idonea.

## Passaggi per configurare [!DNL Google Ads] campagne di acquisto

Puoi impostare le campagne di acquisto utilizzando [modelli di feed inventario](/help/search-social-commerce/legacy-ui/campaign-management/inventory-feeds/inventory-feeds-about.md) per [!DNL Google Shopping] (interfaccia utente legacy), [bulksheet](/help/search-social-commerce/set-up/bulksheets/about.md) o singolarmente. Le istruzioni seguenti includono collegamenti alla creazione di singole entità.

1. Configura il tuo account [!DNL Google Merchant Center] e compilalo con i dati di prodotto.

1. [Consenti a Search, Social e Commerce di scaricare dati dall&#39;account [!DNL Google Merchant Center] &#x200B;](/help/search-social-commerce/library/merchant-account-manage.md#create-merchant-account).

1. [Crea una campagna](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create) con **[!UICONTROL Campaign Type]** impostato su **[!UICONTROL Shopping Network]** nella scheda [!UICONTROL Basic Settings].

1. [Crea un gruppo di annunci](/help/search-social-commerce/manage/ad-groups/ad-group-manage.md#ad-group-create) all&#39;interno della campagna e imposta il **[!UICONTROL Bid]** predefinito nella scheda [!UICONTROL Budget Options].

   Puoi sovrascrivere l’offerta predefinita per i singoli gruppi di prodotti.

1. Crea gruppi di prodotti per il gruppo di annunci:

   1. [Crea un gruppo di prodotti [!UICONTROL All Products]](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-all-products).

   1. (Facoltativo) [Crea gruppi di prodotti secondari](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-child).

   >[!NOTE]
   >Non è necessario creare annunci commerciali. Anche se il gruppo di annunci non include entità pubblicitarie, [!DNL Google Ads] visualizza comunque gli annunci per i prodotti.

1. (Facoltativo) Per tenere traccia dei clic sull&#39;annuncio, crea un URL di tracciamento utilizzando il formato del modello di tracciamento [per gli annunci per acquisti](/help/search-social-commerce/tracking/formats-click-tracking-google.md), quindi aggiungilo a **[!UICONTROL Tracking Template]** nelle impostazioni dell&#39;account, della campagna o del gruppo di prodotti.

1. Monitora le prestazioni [generando report](/help/search-social-commerce/reports/management/report-manage.md): &quot;[[!UICONTROL AdWords Shopping Performance Report]](/help/search-social-commerce/reports/management/specialty/adwords-shopping-performance-report.md)&quot; e &quot;[[!UICONTROL Product Group Report]](/help/search-social-commerce/reports/management/basic-advanced/product-group-report.md)&quot;.&quot;

1. Se necessario:

   1. [Modifica le impostazioni della campagna](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-edit) per regolare il budget della campagna.

      Se la campagna fa parte di un portfolio, l&#39;impostazione del portfolio &quot;[!UICONTROL Auto adjust campaign budget limits]&quot; consente a Search, Social e Commerce di ottimizzare i budget per tutte le campagne del portfolio.

   1. [Modifica l&#39;offerta massima per i gruppi di prodotti esistenti](/help/search-social-commerce/manage/product-groups-manage.md#node-edit-maxcpc), [elimina i gruppi di prodotti](/help/search-social-commerce/manage/product-groups-manage.md#node-delete) per i quali non desideri più creare annunci, oppure aggiungi un [nuovo gruppo di prodotti &quot;[!UICONTROL All Products]&quot;](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-all-products) o [nuovi gruppi di prodotti secondari](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-child) per creare annunci per altri prodotti.

>[!NOTE]
>
>* Vedi i campi obbligatori per la gestione di [!DNL Google Shopping] campagne e gruppi di prodotti utilizzando [bulksheet](/help/search-social-commerce/set-up/bulksheets/bulksheet-data-formats/bulksheet-data-google.md) e [modelli di feed inventario](/help/search-social-commerce/legacy-ui/campaign-management/inventory-feeds/ad-templates/template-google-shopping.md) (interfaccia utente legacy).
>* Per ulteriori informazioni sulle campagne [!DNL Google Shopping], consulta la [[!DNL Google Ads] documentazione](https://support.google.com/google-ads/answer/2454022).
