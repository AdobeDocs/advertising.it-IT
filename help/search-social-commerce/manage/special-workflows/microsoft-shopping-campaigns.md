---
title: Implementa [!DNL Microsoft Advertising] campagne acquisti
description: Scopri il flusso di lavoro per la configurazione di [!DNL Microsoft Advertising] campagne di acquisto.
exl-id: fd10237b-864d-4808-8644-3fcb18edebde
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/2SXWaNmPPcXmljB2DUKq9DNWgPv9Qb-0t3SJcdO6aR8'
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
source-wordcount: '601'
ht-degree: 0%
---
# Implementa [!DNL Microsoft Advertising] campagne acquisti

Gli annunci nelle campagne di acquisto utilizzano i dati sui prodotti nel feed di prodotto [!DNL Microsoft Merchant Center] esistente, invece delle parole chiave, per decidere come e dove visualizzare gli annunci.

[!DNL Microsoft] campagne di acquisto hanno come target [!DNL Microsoft Advertising Shopping Network]. Le impostazioni per le campagne di acquisto includono un paese specificato in cui i prodotti vengono venduti e una priorità ([!DNL High], [!DNL Medium] o [!DNL Low]). Facoltativamente, puoi filtrare l’inventario per pubblicizzare i prodotti con attributi specifici e individuare o escludere posizioni e tipi di dispositivi specifici.

Puoi controllare quali prodotti vengono visualizzati con gli annunci di acquisto configurando *[gruppi di prodotti](/help/search-social-commerce/manage/product-groups-manage.md)* a livello di gruppo di annunci. I gruppi di prodotti si basano su qualsiasi attributo di prodotto (categoria, tipo di prodotto, marchio, condizione, ID prodotto ed etichette personalizzate) ed è possibile creare fino a sette livelli di gruppi di prodotti da includere o escludere dalla gara, escluso &quot;[!UICONTROL All Products]&quot;. Puoi impostare le offerte al livello più basso dei gruppi di prodotti, utilizzando la stessa offerta per tutti i prodotti corrispondenti. Se lo stesso prodotto è incluso in più campagne, [!DNL Microsoft Advertising] utilizza prima la priorità a livello di campagna per determinare quale campagna (e l&#39;offerta associata) è idonea per l&#39;asta di annunci. Se tutte le campagne hanno la stessa priorità, la campagna con l’offerta più elevata è idonea.

## Passaggi per configurare [!DNL Microsoft Advertising] campagne di acquisto

Puoi impostare le campagne di acquisto utilizzando [modelli di feed inventario](/help/search-social-commerce/legacy-ui/campaign-management/inventory-feeds/inventory-feeds-about.md) per [!DNL Microsoft Advertising] (interfaccia utente legacy), [bulksheet](/help/search-social-commerce/set-up/bulksheets/about.md) o singolarmente. Le istruzioni seguenti includono collegamenti alla creazione di singole entità.

1. Configura il tuo account [!DNL Microsoft Merchant Center] e compilalo con i dati di prodotto.

1. [Consenti a Search, Social e Commerce di scaricare dati dall&#39;account [!DNL Microsoft Merchant Center] &#x200B;](/help/search-social-commerce/library/merchant-account-manage.md#create-merchant-account).

1. [Crea una campagna](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create) con **[!UICONTROL Campaign Type]** impostato su **[!UICONTROL Shopping Network]** nella scheda [!UICONTROL Basic Settings].

1. [Crea un gruppo di annunci](/help/search-social-commerce/manage/ad-groups/ad-group-manage.md#ad-group-create) all&#39;interno della campagna e imposta il **[!UICONTROL Bid]** predefinito nella scheda [!UICONTROL Budget Options].

   Puoi sovrascrivere l’offerta predefinita per i singoli gruppi di prodotti.

1. Crea gruppi di prodotti per il gruppo di annunci:

   1. [Crea un gruppo di prodotti [!UICONTROL All Products]](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-all-products).

   1. (Facoltativo) [Crea gruppi di prodotti secondari](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-child).

   1. (Facoltativo) Crea [annunci di prodotto](/help/search-social-commerce/manage/ads/ad-manage.md#ad-create) con [righe di promozione da includere potenzialmente in ogni annuncio di acquisto](/help/search-social-commerce/manage/ads/ad-settings-microsoft-product.md) all&#39;interno del gruppo di annunci.

      Microsoft Advertising genera in modo dinamico la copia dell’annuncio e l’URL della pagina di destinazione per ogni annuncio.

      >[!NOTE]
      >
      >Anche se il gruppo di annunci non include entità pubblicitarie, [!DNL Microsoft Advertising] visualizza comunque gli annunci per i prodotti.

1. (Facoltativo) Per tenere traccia dei clic sull&#39;annuncio, crea un URL di tracciamento utilizzando il formato del modello di tracciamento [per gli annunci di acquisto](/help/search-social-commerce/tracking/formats-click-tracking-microsoft.md). La procedura consigliata consiste nell&#39;aggiungere l&#39;URL di tracciamento a **[!UICONTROL Tracking Template]** nelle impostazioni dell&#39;account, della campagna o del gruppo di prodotti. Per semplificare la manutenzione, aggiungilo al livello più alto possibile.

   In alternativa, è possibile aggiungere l&#39;URL di tracciamento ai dati di prodotto nell&#39;account [!DNL Microsoft Merchant Center]. A questo scopo, includi l&#39;URL di tracciamento, insieme al valore nel campo &quot;link&quot; o &quot;mobile_link&quot;, a seconda dei casi, in una colonna personalizzata &quot;[bingads_redirect](https://help.ads.microsoft.com/#apex/3/en/51084)&quot; all&#39;interno del feed del prodotto. Il valore nel campo &quot;bingads_redirect&quot; sostituisce i valori nei campi &quot;link&quot; e &quot;mobile_link&quot;. Gli URL generati con questo metodo non includono parametri di tracciamento specificati nelle impostazioni dell’account o della campagna Search, Social e Commerce.

1. Monitora le prestazioni [generando](/help/search-social-commerce/reports/management/report-manage.md) il &quot;[[!UICONTROL Product Group Report]](/help/search-social-commerce/reports/management/basic-advanced/product-group-report.md)&quot;.

1. Se necessario:

   1. [Modifica le impostazioni della campagna](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-edit) per regolare il budget della campagna.

      Se la campagna fa parte di un portfolio, l&#39;impostazione del portfolio &quot;[!UICONTROL Auto adjust campaign budget limits]&quot; consente a Search, Social e Commerce di ottimizzare i budget per tutte le campagne del portfolio.

   1. [Modifica l&#39;offerta massima per i gruppi di prodotti esistenti](/help/search-social-commerce/manage/product-groups-manage.md#node-edit-maxcpc), [elimina i gruppi di prodotti](/help/search-social-commerce/manage/product-groups-manage.md#node-delete) per i quali non desideri più creare annunci, oppure aggiungi un [nuovo gruppo di prodotti &quot;[!UICONTROL All Products]&quot;](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-all-products) o [nuovi gruppi di prodotti secondari](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-child) per creare annunci per altri prodotti.

>[!NOTE]
>
>* Vedi i campi obbligatori per la gestione di [!DNL Microsoft Shopping] campagne e gruppi di prodotti utilizzando [bulksheet](/help/search-social-commerce/set-up/bulksheets/bulksheet-data-formats/bulksheet-data-microsoft.md) e [modelli di feed inventario](/help/search-social-commerce/legacy-ui/campaign-management/inventory-feeds/ad-templates/template-microsoft-shopping.md) (interfaccia utente legacy).
>* Per ulteriori informazioni sulle campagne [!DNL Microsoft Shopping], consulta la [[!DNL Microsoft Advertising] documentazione](https://help.ads.microsoft.com/#apex/3/en/50903).
