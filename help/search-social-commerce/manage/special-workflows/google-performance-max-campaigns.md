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
source-git-commit: e8b0ea68e69738457b4cd7b7384209ff92216736
workflow-type: tm+mt
source-wordcount: '762'
ht-degree: 0%
---
# Implementa [!DNL Google Ads] campagne con prestazione massima

Nelle campagne con prestazione massima di [!DNL Google Ads], non puoi impostare gruppi di annunci, annunci o parole chiave. Nelle impostazioni della campagna puoi invece specificare uno o più gruppi di risorse, che includono titoli, descrizioni e immagini caricate, loghi e [!DNL YouTube videos]. [!DNL Google Ads] combina automaticamente le risorse per distribuire annunci in base al canale (ad esempio [!DNL YouTube], [!DNL Gmail] o [!DNL Search]).

Nella vista [!UICONTROL Manage] > [!UICONTROL Campaigns] puoi visualizzare le campagne con prestazione massima esistenti, con i dati sulle prestazioni in formato tabella e grafico dell&#39;andamento. I dati sulle prestazioni a livello di campagna sono disponibili anche nei report e in Adobe Analytics (per gli inserzionisti con un&#39;integrazione di [Analytics](/help/integrations/analytics/overview.md)). I dati sulle prestazioni del gruppo di risorse sono disponibili in &quot;[[!UICONTROL Google Asset Group Performance Report]](/help/search-social-commerce/reports/management/specialty/google-asset-group-performance-report.md)&quot;. Per visualizzare i dati sulle prestazioni per le campagne con prestazione massima in [!DNL Analytics], la campagna deve utilizzare il [codice di tracciamento AMO ID aggiornato](https://experienceleague.adobe.com/it/docs/analytics/components/dimensions/amo-id#dimension-items) (che tiene traccia dell&#39;ID della campagna e dell&#39;ID del gruppo di annunci).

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

## Best practice

* Organizza ogni gruppo di risorse in base a un tema comune, ad esempio una categoria di prodotti o un tipo di servizio. Puoi combinare le risorse dello stesso gruppo per creare un annuncio, quindi assicurati che funzionino insieme. Fornisci una varietà di risorse di testo, immagini e video di alta qualità per supportare più formati e inventari di annunci. Consulta la guida di [!DNL Google Ads] &quot;[Come funzionano i gruppi di risorse](https://support.google.com/google-ads/answer/10724748?hl=en).&quot;

* Esegui nuove campagne per almeno sei settimane per dare a [!DNL Google Ads] il tempo di apprendimento automatico per raccogliere dati e ottimizzare le prestazioni prima di valutare i risultati. Evita frequenti modifiche ai budget, alle strategie di offerta o allo stato della campagna durante questo periodo di apprendimento iniziale. Consulta la [!DNL Google Ads] guida &quot;[Suggerimenti per l&#39;ottimizzazione per la campagna Prestazioni massime per tutti i tipi di business](https://support.google.com/google-ads/answer/11385582?hl=en).&quot;

## Interazione con le campagne di ricerca

Le campagne di ricerca basate su parole chiave sono completate da un massimo di prestazioni. [!DNL Google Ads] determina quale annuncio idoneo viene distribuito quando più campagne nello stesso account possono corrispondere a una ricerca:

* Una parola chiave di corrispondenza esatta idonea, identica al termine di ricerca, ha priorità rispetto alle campagne con prestazione massima. Non si tratta di una preferenza generica per parole chiave di ricerca di ogni tipo di corrispondenza.

* Frase identica e parole chiave di corrispondenza ampia e i temi di ricerca con prestazioni massime hanno il livello di priorità successivo. Per i candidati che non sono identici al termine di ricerca, [!DNL Google Ads] considera la rilevanza. Quando i candidati hanno la stessa priorità, viene data priorità all’annuncio con la classificazione più alta.

* Per le ricerche idonee sia per la corrispondenza dei termini di ricerca [!DNL AI Max] che per il livello massimo di prestazioni, [!DNL Google Ads] utilizza la classificazione dell&#39;annuncio per selezionare l&#39;annuncio da distribuire.

Queste preferenze dipendono dall’idoneità. Limitazioni di budget, targeting, volume di ricerca ridotto, annunci o pagine di destinazione non approvati possono impedire la riuscita di una campagna di ricerca. Inoltre, le preferenze non si applicano ai formati degli annunci di acquisto.

Per dettagli ed eccezioni, consulta la guida [!DNL Google Ads] &quot;[Informazioni sulla definizione di priorità per gruppi di annunci e gruppi di risorse in un account Google Ads](https://support.google.com/google-ads/answer/2756257?hl=en)&quot; e &quot;[Domande frequenti su IA Max per campagne Search](https://support.google.com/google-ads/answer/15913066?hl=en).&quot;

## Prestazioni massime per gli obiettivi di viaggio in [!DNL Google Ads]

[!DNL Google Ads] offre anche prestazioni massime per gli obiettivi di viaggio per aiutare gli hotel a effettuare prenotazioni attraverso i suoi canali pubblicitari. Queste campagne utilizzano gruppi di risorse specifici della proprietà e possono suggerire immagini, titoli, descrizioni e URL dai dati dell’hotel. È possibile creare elenchi di proprietà in [!DNL Google Ads] o collegare un account [!DNL Hotel Center] esistente e utilizzare rapporti specifici per le proprietà per valutare le prestazioni di ogni hotel. Configurare le campagne per gli obiettivi di viaggio direttamente in [!DNL Google Ads]. Per informazioni sulla configurazione e sul reporting specifici per le proprietà, vedere la [!DNL Google Ads] Guida &quot;[Informazioni sulle prestazioni massime per gli obiettivi di viaggio](https://support.google.com/google-ads/answer/12200336?hl=en)&quot; e &quot;[Informazioni sull&#39;onboarding degli obiettivi di viaggio](https://support.google.com/google-ads/answer/12415140?hl=en)&quot;.
