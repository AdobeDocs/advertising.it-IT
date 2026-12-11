---
title: Implementa [!DNL Google Ads] annunci per ricerca dinamica
description: Scopri il flusso di lavoro per la configurazione di [!DNL Google Ads] annunci per ricerca dinamica.
exl-id: 69e5069f-3f82-4ee3-841a-0c1292677223
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/2HsYFUdcvlEr9-LZHMtgS07jZ5A0DOMEj-byGZlf6aE'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '599'
ht-degree: 0%
---
# Implementa [!DNL Google Ads] annunci per ricerca dinamica

*[!DNL Google Ads]campagne di sola ricerca con solo tracciamento a livello creativo o di parola chiave e a livello creativo*

Gli annunci per ricerca dinamica utilizzano il contenuto del sito web, invece delle parole chiave, per decidere quando visualizzare gli annunci. Puoi definire le pagine dei tuoi siti web il cui contenuto viene utilizzato per eseguire il targeting degli annunci per ricerca dinamica impostando target di ricerca dinamica separati per il gruppo di annunci o scegliendo un’impostazione a livello di campagna per eseguire il targeting degli annunci utilizzando i contenuti del sito web.

È possibile impostare annunci per la ricerca dinamica singolarmente o utilizzando i bulksheet. Le istruzioni seguenti includono collegamenti alla creazione di singole entità.

## Passaggi per impostare [!DNL Google Ads] annunci per ricerca dinamica

1. [Crea una campagna](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create) per annunci di ricerca dinamica:

   1. Nella scheda [!UICONTROL Budget Options], imposta inizialmente il budget della campagna sul 10% della spesa giornaliera per la campagna di ricerca.

      In seguito puoi aumentare il budget dopo che gli annunci dimostreranno il loro valore.

   1. Se si desidera che [!DNL Google Ads] mostri gli annunci di ricerca dinamica in base al contenuto del sito Web, specificare il dominio radice in **[!UICONTROL Website Domain]** e la lingua per il dominio in **[!UICONTROL DSA Language]** nella scheda [!UICONTROL DSA Options].

      >[!NOTE]
      >
      >Il dominio deve essere indicizzato dall&#39;indice di ricerca organica [!DNL Google Ads] per essere destinato. Inoltre, se il dominio contiene pagine in più lingue e desideri eseguirne il targeting per tutte, crea una campagna separata per ciascuna lingua.

      Se non utilizzi il dominio del sito web per eseguire il targeting degli annunci, crea destinazioni di ricerca dinamica (vedi il passaggio 4) per ogni gruppo di annunci. Puoi creare le destinazioni [singolarmente](/help/search-social-commerce/targeting/dynamic-search-target-manage.md#auto-target-create) o utilizzando [bulksheet](/help/search-social-commerce/set-up/bulksheets/about.md).

   1. Nella scheda [!UICONTROL Basic Settings], impostare **[!UICONTROL Campaign Type]** su **[!UICONTROL Search Network Only]** (non la rete di visualizzazione).

   1. (Facoltativo) Escludere le parole chiave in **[!UICONTROL Negative Keywords]** nella scheda [!UICONTROL Additional Campaign Information].

   1. (Facoltativo) Configurare un **[!UICONTROL Tracking Template]** a livello di campagna nella scheda [!UICONTROL URL Options], che sostituisce il modello di tracciamento a livello di account ma può essere sostituito ai livelli inferiori.

      (Inserzionisti con Adobe Analytics senza tracciamento lato server) Per includere il tracciamento per il feed di dati da Search, Social e Commerce a [!DNL Analytics], aggiungi il codice di tracciamento AMO ID al livello account [!UICONTROL Landing Page Suffix], che aggiunge il codice all’URL finale. I suffissi di livello inferiore sovrascrivono il suffisso a livello di account, pertanto includi l’AMO ID in qualsiasi suffisso sostitutivo. Consulta &quot;[Adobe Advertising ID utilizzati da [!DNL Analytics]](/help/integrations/analytics/ids.md).&quot;

1. [Crea un gruppo di annunci](/help/search-social-commerce/manage/ad-groups/ad-group-manage.md#ad-group-create) all&#39;interno della campagna, inclusi i seguenti passaggi:

   1. Nella scheda [!UICONTROL Ad Group Details], impostare **[!UICONTROL Ad Group Type]** su **[!UICONTROL Search Dynamic]**.

   1. Nella scheda [!UICONTROL Budget Options], imposta il **[!UICONTROL Bid]** predefinito per tutti gli annunci.

      Se configuri le singole destinazioni di ricerca dinamica, puoi sovrascrivere l’offerta predefinita.

   1. (Facoltativo) Configurare un gruppo di annunci **[!UICONTROL Tracking Template]** nella scheda [!UICONTROL URL Options], che sostituisce tutti i modelli di tracciamento ai livelli superiori ma può essere sostituito a livello di annuncio.

1. [Crea ogni annuncio di ricerca dinamica](/help/search-social-commerce/manage/ads/ad-manage.md#ad-create) all&#39;interno del gruppo di annunci.

   Select la rete, l&#39;account, la campagna, il gruppo di annunci e il tipo di annuncio in [!UICONTROL Basic Settings], quindi specificare le [impostazioni degli annunci di ricerca dinamica espansi](/help/search-social-commerce/manage/ads/ad-settings-google-dsa.md).

   [!DNL Google Ads] genera in modo dinamico il titolo, l&#39;URL di visualizzazione e l&#39;URL della pagina di destinazione per ogni annuncio. Facoltativamente, è possibile aggiungere reindirizzamenti e tracciamento al livello di annuncio **[!UICONTROL Tracking Template]** in [!UICONTROL Tracking URL], che sostituisce i modelli di tracciamento ai livelli superiori.

1. (Obbligatorio se non si includono il dominio radice e la lingua per il dominio nella scheda [!UICONTROL DSA Options] delle impostazioni della campagna; facoltativo in caso contrario) [Crea destinazioni di ricerca dinamica](/help/search-social-commerce/targeting/dynamic-search-target-manage.md#auto-target-create) per il gruppo di annunci. Facoltativamente, puoi sostituire l’offerta a livello di gruppo di annunci con le offerte a livello di target.

   Le destinazioni definiscono se la rete di annunci utilizza tutte o un sottoinsieme delle pagine del sito web per eseguire il targeting degli annunci di ricerca dinamica. Per tenere traccia in modo ottimale delle prestazioni, configura la campagna con un gruppo di annunci per destinazione di ricerca dinamica e includi un gruppo di annunci che esegue il targeting di tutti i criteri.

1. Se necessario, [modifica le impostazioni della campagna](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-edit) per regolare il budget della campagna e per perfezionare il traffico escludendo altre parole chiave dalla campagna.
