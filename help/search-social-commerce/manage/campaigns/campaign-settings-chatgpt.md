---
title: '[!DNL ChatGPT Ads] impostazioni campagna'
description: Fai riferimento alle impostazioni per [!DNL ChatGPT Ads] campagne.
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
subfeature_v2:
  - id: f3d33161-c519-436e-bbbd-730ba428736b
    internal-label: Campaign management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 260819c710e974348b01d83e22f8031bf0f5f27a
workflow-type: tm+mt
source-wordcount: '543'
ht-degree: 0%
---
# [!DNL ChatGPT Ads] impostazioni campagna

*Gli annunci in [!DNL ChatGPT] sono una funzionalità pilota di[!DNL OpenAI]*

## Scheda [!UICONTROL Basic Settings]

*Solo nuove campagne*

**[!UICONTROL Network]:** La rete di annunci.

**[!UICONTROL Account]:** L&#39;account di rete dell&#39;annuncio.

**[!UICONTROL Campaign Type]:** Dove inserire gli annunci: l&#39;unica opzione è *[!UICONTROL Standard]* per visualizzare gli annunci in [!DNL ChatGPT].

## Scheda [!UICONTROL Campaign Details]

**[!UICONTROL Campaign Name]:** Nome di campagna univoco all&#39;interno dell&#39;account.

**[!UICONTROL Status]:** Lo stato di visualizzazione della campagna: *Attivo* o *In pausa*. Il valore predefinito per le nuove campagne pubblicitarie è *Attivo*.

**[!UICONTROL Objective]:** Obiettivo della campagna: *[!UICONTROL Reach]*, *[!UICONTROL Clicks]* o *[!UICONTROL Conversions]*. L&#39;obiettivo determina le [opzioni di offerta per gruppi di annunci](/help/search-social-commerce/manage/ad-groups/ad-group-settings-chatgpt.md) disponibili: l&#39;offerta CPC di destinazione è supportata per i clic e l&#39;offerta CPA di destinazione è supportata per le conversioni. Le offerte CPC di Target e CPA di Target non sono disponibili per le campagne REACH. Non puoi modificare l’obiettivo dopo aver salvato la campagna.

**[!UICONTROL Billing Event]:** (campagne con l&#39;obiettivo [!UICONTROL Conversions]) Se sei addebitato in base a *[!UICONTROL Impressions (CPM)]* o *[!UICONTROL Clicks (CPC)]*. Il valore predefinito per le nuove campagne è *[!UICONTROL Impressions (CPM)]*. L’obiettivo determina il tipo di ottimizzazione della campagna; l’evento di fatturazione determina la modalità di addebito.

**[!UICONTROL Conversion events]:** eventi di conversione esistenti per l&#39;account da associare alla campagna:

* Per una nuova campagna con obiettivo *[!UICONTROL Conversions]*, selezionare esattamente un evento. Non puoi modificare l’evento dopo aver salvato la campagna.

* Per le campagne con l&#39;obiettivo *[!UICONTROL Clicks]* o *[!UICONTROL Reach]*, è possibile selezionare più eventi.

È possibile [creare un evento di conversione](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md) da [!UICONTROL Goals] > [!UICONTROL Conversions] > [!UICONTROL ChatGPT Ads]. Per visualizzare le prestazioni, [aggiungi le metriche di conversione alla visualizzazione della campagna](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-set-edit-sort-icon.md).

**[!UICONTROL Location Targets]:** posizioni geografiche dell&#39;utente supportate da includere come destinazioni o escludere dalla campagna. Per impostazione predefinita, tutte le posizioni supportate sono impostate come destinazione.

* Per eseguire il targeting di tutte le posizioni, non selezionare alcuna posizione.

* Per includere una posizione e le relative posizioni figlio, fate clic una volta sul cerchio adiacente.

* Per escludere una posizione e le relative posizioni figlio, fate clic due volte sul cerchio adiacente.

* Per espandere una posizione nei relativi sottocomponenti, ad esempio regioni, territori o città, fare clic sul nome della posizione.

* Per cercare una posizione, immetti o incolla almeno i primi tre caratteri della posizione nel campo di input.

**[!UICONTROL Platform Targets]:** (Facoltativo) Piattaforme dispositivo su cui è possibile eseguire gli annunci: *[!UICONTROL Android app]*, *[!UICONTROL Android web]*, *[!UICONTROL Desktop web]*, *[!UICONTROL iOS app]* e *[!UICONTROL iOS web]*. Per impostazione predefinita, sono selezionate tutte le piattaforme. Per limitare il targeting, rimuovi le piattaforme di cui non desideri eseguire il targeting. Devi indirizzare almeno una piattaforma.

**[!UICONTROL Landing Page Suffix]:** (facoltativo) eventuali parametri da aggiungere alla fine degli URL della pagina di destinazione per tenere traccia delle informazioni. Esempio: `param1=value1&param2=value2`.

**[!UICONTROL Include audience]:** (facoltativo) [tipi di pubblico personalizzati](/help/search-social-commerce/targeting/audiences/audience-manage.md#audience-chatgpt-create) esistenti per l&#39;account i cui utenti sono idonei per visualizzare gli annunci nella campagna. È possibile selezionare solo i tipi di pubblico pronti e con almeno 25.000 utenti corrispondenti. Le dimensioni del pubblico vengono visualizzate come intervalli, non come conteggi esatti.

**[!UICONTROL Exclude audience]:** (Facoltativo) [tipi di pubblico personalizzati](/help/search-social-commerce/targeting/audiences/audience-manage.md#audience-chatgpt-create) esistenti per l&#39;account i cui utenti non devono visualizzare annunci nella campagna. È possibile selezionare solo i tipi di pubblico pronti. I tipi di pubblico pronti con meno di 25.000 utenti corrispondenti possono essere esclusi anche se non possono essere inclusi.

I tipi di pubblico ancora in elaborazione, senza utenti corrispondenti o con elaborazione non riuscita non sono disponibili per l’inclusione o l’esclusione.

**[!UICONTROL Budget type]:** Tipo di budget campagna: *[!UICONTROL Daily budget]* o *[!UICONTROL Campaign total budget]*. Non puoi modificare il tipo di budget dopo aver salvato la campagna.

**[!UICONTROL Budget]:** Il budget per il tipo di budget specificato, nella valuta del conto. Il minimo è 25 per un budget giornaliero o 100 per un budget totale della campagna.

<!-- **[!UICONTROL Start Date]:** -->

{{$include /help/_includes/start-date.md}}

<!-- **[!UICONTROL End Date]:** -->

{{$include /help/_includes/end-date.md}}

## Scheda [!UICONTROL Campaign Tracking]

**[!UICONTROL Enable Tracking]:** se abilitare il tracciamento basato sul suffisso della pagina di destinazione da [!UICONTROL Search, Social, & Commerce Tracking] per la campagna. Le nuove campagne utilizzano inizialmente l’impostazione di tracciamento dell’account. Puoi modificare l’impostazione per una singola campagna.

Per inviare i dati della campagna a [!DNL Adobe Analytics], selezionare anche le suite di rapporti nella scheda [[!UICONTROL Set up Adobe Analytics] nelle impostazioni account](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#adobe-analytics).

>[!MORELIKETHIS]
>
>* [Gestisci campagne](campaign-manage.md)
>* [Crea un [!DNL ChatGPT Ads] pixel](/help/search-social-commerce/goals/conversions/conversion-pixel-chatgpt-create.md)
>* [Crea un [!DNL ChatGPT Ads] evento di conversione](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md)
