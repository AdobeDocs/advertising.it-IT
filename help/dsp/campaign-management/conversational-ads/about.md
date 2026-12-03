---
title: Informazioni su [!DNL ChatGPT Ads] in DSP
description: Scopri gli annunci ChatGPT in DSP, tra cui idoneità, onboarding, tracciamento di Adobe Analytics, fatturazione e gestione delle campagne.
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 381a983bb0dd81bdf7eb169c5630cee59a127f42
workflow-type: tm+mt
source-wordcount: '431'
ht-degree: 0%
---
# Informazioni su [!DNL ChatGPT Ads] in DSP

*funzionalità Beta*

Tramite l&#39;integrazione di [!DNL Adobe] DSP con [!DNL OpenAI Ads], è possibile eseguire [!DNL ChatGPT Ads] annunci tramite chat card, visualizzati all&#39;interno di [!DNL ChatGPT] conversazioni. Per questa funzione, DSP crea un account di annuncio conversazionale e acquista contenuti multimediali per conto della tua organizzazione. Non potrai accedere all’account dell’annuncio da ads.openai.com. Utilizzare questa funzionalità per testare i supporti AI senza stabilire una relazione diretta con [!DNL ChatGPT Ads].

Gli account degli annunci conversazionali di [!DNL ChatGPT Ads], inclusi campagne, gruppi di annunci e annunci, verranno gestiti separatamente dalle normali campagne DSP, strutturate in modo diverso. [visualizzerai inoltre i dati sulle prestazioni per  [!DNL ChatGPT Ads] campagne, gruppi di annunci e annunci](campaign-manage.md#campaign-views-about) separatamente dalle campagne DSP.

In [!UICONTROL Conversational Ads], puoi anche [creare pixel di tracciamento](conversion-pixel-create.md) e [eventi di conversione](conversion-event-create.md), [gestire tipi di pubblico personalizzati](audience-manage.md) e [visualizzare la cronologia modifiche](change-history-view.md) per i tuoi account.

## Idoneità {#eligibility}

Di seguito è riportata l&#39;idoneità per questa funzione:

* **Clienti [!DNL Search, Social, & Commerce] esistenti:** Se l&#39;inserzionista utilizza già [!DNL Search, Social, & Commerce], [crea e gestisci le campagne  [!DNL ChatGPT Ads]  in Search, Social e Commerce](/help/search-social-commerce/manage/campaigns/campaign-manage.md) anziché in DSP.

* **Settori limitati:** gli inserzionisti di tutte le categorie possono creare account di annunci conversazionali. Le categorie limitate, ad esempio servizi finanziari e assistenza sanitaria, richiedono un&#39;ulteriore revisione di [!DNL OpenAI] e vengono approvate caso per caso. La creazione dell’account non garantisce la consegna degli annunci.

Se l&#39;inserzionista selezionato non è idoneo, il motivo è indicato nelle schede [!UICONTROL Accounts] e [!UICONTROL Campaigns]. Puoi comunque passare a un altro inserzionista utilizzando il selettore degli inserzionisti.

Per utilizzare questa funzione, contatta il tuo Account Team [!DNL Adobe] per iniziare il processo di onboarding.

## [!DNL Adobe Analytics] tracciamento per [!DNL ChatGPT Ads] {#analytics-tracking}

Con un&#39;integrazione di [!DNL Adobe Analytics for Advertising], puoi misurare l&#39;attività del sito Web associata alle campagne [!DNL ChatGPT Ads] in [!DNL Analytics]. DSP invia le seguenti informazioni a [!DNL Analytics]: le metriche aggregate della campagna (impression, clic e spesa multimediale) e i tracciatori a livello di clic (tra cui l&#39;identificatore univoco [ef_id] e gli identificatori a livello di annuncio [ad ID, ID gruppo di annunci, ID campagna e ID account annuncio]).

Chiedi al tuo account team di [!DNL Adobe] di confermare che l&#39;integrazione dell&#39;inserzionista è configurata per ricevere i dati di [!DNL ChatGPT Ads]. Per tenere traccia e segnalare i dati della campagna, specificare le suite di rapporti [!DNL Analytics] per ogni account [!DNL ChatGPT Ads] anziché utilizzare le suite di rapporti già specificate per l&#39;integrazione dell&#39;inserzionista con [!DNL Analytics].

Quando crei o modifichi un account, abilita il tracciamento e specifica la suite di rapporti nelle [impostazioni account](account-manage.md#account-settings). Puoi anche abilitare o disabilitare il tracciamento per le singole campagne nelle [impostazioni campagna](campaign-manage.md#campaign-settings).

Questa configurazione è separata dalla creazione di [!DNL OpenAI] [pixel di tracciamento](conversion-pixel-create.md) e [eventi di conversione](conversion-event-create.md).

## Fatturazione {#billing}

L&#39;utilizzo di [!DNL ChatGPT Ads] alla fine del mese viene fatturato con le altre fatture, utilizzando la valuta di fatturazione e il fuso orario di fatturazione per l&#39;account DSP (indipendentemente dalla [valuta e dal fuso orario utilizzati per l&#39;account [!DNL ChatGPT Ads] account](account-manage.md#account-settings)). Per le domande di fatturazione, contatta il tuo Account Team [!DNL Adobe].

>[!MORELIKETHIS]
>
>* [Gestisci [!DNL ChatGPT Ads] account di annunci conversational](account-manage.md)
>* [Gestisci [!DNL ChatGPT Ads] campagne pubblicitarie conversazionali, gruppi di annunci e annunci](campaign-manage.md)
