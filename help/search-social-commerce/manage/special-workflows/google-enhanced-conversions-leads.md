---
title: Implementa [!DNL Google Ads] conversioni avanzate per i lead
description: Scopri il flusso di lavoro per impostare [!DNL Google Ads] conversioni avanzate per i lead.
feature: Search Campaign Management, Conversions
exl-id: b708c9f2-2962-45d9-8780-4e96ef2ae8f7
TQID: 'https://experienceleague.adobe.com/yFJJ662wcsm2KLzCIpxXo6F8nPsklVItHMTBk1h6wHg'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
  - id: e6916c1b-e939-4e0b-99f5-768e83e1e99f
    internal-label: Conversion tracking
subfeature_v2:
  - id: d068b149-b9d1-421c-9033-a51495366ddc
    internal-label: Conversions
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '430'
ht-degree: 0%
---
# Implementa [!DNL Google Ads] conversioni avanzate per i lead

Solo *[!DNL Google Ads]account*

[[!DNL Google Ads] le conversioni avanzate per i lead](https://support.google.com/google-ads/answer/9888656) ti consentono di mappare gli utenti alle conversioni offline utilizzando i dati di conversione di prime parti. Utilizza le conversioni avanzate per i lead in ambienti in cui gli ID clic non sono disponibili, ad esempio per monitorare le vendite tramite telefono o e-mail derivanti dai lead del sito web.

In Search, Social e Commerce puoi effettuare le seguenti operazioni:

* [Visualizza le conversioni avanzate esistenti per i lead](/help/search-social-commerce/goals/conversions/conversion-metrics-manage.md) in [!UICONTROL Goals] > [!UICONTROL Conversions] nella scheda [!UICONTROL Other Networks].

  Search, Social e Commerce sincronizzano le conversioni avanzate esistenti per i lead ogni giorno alle 05:00 nel fuso orario dell&#39;inserzionista.

* Creare conversioni avanzate per i lead.

* Carica dati di conversione offline di prime parti da mappare sulle conversioni avanzate per i lead.

* Includi le conversioni avanzate per i lead come metriche nei rapporti e come metriche ponderate negli obiettivi per l’ottimizzazione.

Per utilizzare questa funzione, completa i passaggi seguenti. I passaggi per creare i tag di tracciamento delle conversioni e per creare azioni di conversione possono facoltativamente essere annullati.

1. Entro [!DNL Google Ads], acconsentire alle conversioni avanzate per i lead:

   1. Apri le impostazioni di conversione dell’account.

   1. Select offre l’opzione per conversioni avanzate per i lead e accetta i termini di servizio.

   1. Select indica se utilizzare un tag [!DNL Google] o [!DNL Google Tag Manager] per creare il tag di conversione.

1. Configura e implementa un tag per tenere traccia dell’azione di conversione.

   Per istruzioni, vedere la Guida di [!DNL Google Ads] per creare tag per conversioni avanzate per lead [che utilizzano un  [!DNL Google] tag](https://support.google.com/google-ads/answer/11021502) o [che utilizzano [!DNL Google Tag Manager]](https://support.google.com/google-ads/answer/11347292).

1. Crea un&#39;azione di conversione per la conversione avanzata per i lead in [Search, Social e Commerce](/help/search-social-commerce/goals/conversions/conversion-action-google-create.md) o [Google Ads](https://support.google.com/google-ads/answer/12216226).

   Se crei l&#39;azione di conversione in Search, Social e Commerce, seleziona **[!UICONTROL Create Conversion]** come **[!UICONTROL Setup Method]** e **[!UICONTROL Import conversion]** come **[!UICONTROL Type of conversions]**. È possibile creare azioni di conversione per singoli account [!DNL Google Ads], non a livello di account manager.

1. Se necessario, carica dati di prime parti, inclusi indirizzi e-mail con hash o numeri di telefono, per attribuire la conversione a un account specificato. Puoi completare questo passaggio da [Search, Social e Commerce](/help/search-social-commerce/goals/conversions/conversions-upload-offline-enhanced-conversions.md) o utilizzando [!DNL Google Data Manager].

   * In Search, Social e Commerce è possibile scaricare un modello in formato [!DNL Microsoft Excel], immettere i dati di conversione e salvare il file localmente, quindi caricare il file modificato. Il modello include colonne per indicare se è stato fornito il consenso dell&#39;utente per il caricamento di dati in [!DNL Google] a scopo pubblicitario e di personalizzazione degli annunci.

     Tutti i dati caricati vengono sincronizzati in tempo reale in [!DNL Google Ads].

   * Per ulteriori informazioni sul caricamento di dati tramite [!DNL Google Data Manager], vedere &quot;[Informazioni sul gestore dati](https://support.google.com/google-ads/answer/14639041)&quot;.

>[!MORELIKETHIS]
>
>* [Crea un&#39;azione di conversione per  [!DNL Google Ads] conversione avanzata per lead](/help/search-social-commerce/goals/conversions/conversion-action-google-create.md)
>* [Carica dati di conversione offline per conversioni avanzate](/help/search-social-commerce/goals/conversions/conversions-upload-offline-enhanced-conversions.md)
