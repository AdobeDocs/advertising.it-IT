---
title: Gestisci tipi di pubblico personalizzati per [!DNL ChatGPT Ads]
description: Scopri come creare ed eliminare i tipi di pubblico nell’elenco dei clienti per le campagne ChatGPT Ads.
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 5c8abd9803b9b84634160c93c29da110e232b2a0
workflow-type: tm+mt
source-wordcount: '402'
ht-degree: 0%
---
# Gestisci tipi di pubblico personalizzati per [!DNL ChatGPT Ads]

*funzionalità Beta*

Crea tipi di pubblico personalizzati dagli elenchi dei clienti per indirizzare o escludere persone nelle campagne [!DNL ChatGPT Ads]. Questi tipi di pubblico appartengono all&#39;[account dell&#39;annuncio conversazionale](account-manage.md) selezionato e vengono gestiti separatamente dai tipi di pubblico DSP normali.

Nella vista [!UICONTROL Conversational Ads Beta] > [!UICONTROL Audiences] sono elencati lo stato di ogni pubblico, il conteggio degli utenti corrispondenti, la descrizione e l&#39;ID del pubblico. I conteggi degli utenti corrispondenti vengono visualizzati come intervalli, non come numero di identificatori caricati.

## Creare un pubblico personalizzato {#audience-create}

Non puoi modificare un pubblico dopo averlo creato. Per utilizzare un elenco clienti diverso, crea un nuovo pubblico e aggiorna il [targeting campagna](campaign-manage.md#campaign-settings).

### Preparare il file del pubblico

Utilizza un file CSV o TXT non vuoto fino a 500 MB. Gli identificatori supportati includono indirizzi e-mail e numeri di telefono non elaborati o con hash SHA-256 e GAID (Android advertising ID) non elaborati.

* **CSV:** Includi intestazioni che identificano i dati in ogni colonna. Le intestazioni supportate sono `email`, `phone_number`, `phone`, `email_sha256`, `phone_number_sha256` e `gaid`.

* **TXT:** Includere un identificatore per riga. Al momento del caricamento del file, seleziona il tipo di identificatore.

### Carica l’elenco e crea il pubblico

1. Nel menu principale, fare clic su **[!UICONTROL Conversational Ads Beta]**.

1. Nel sottomenu fare clic su **[!UICONTROL Audiences]**.

1. In alto a destra, seleziona un inserzionista e un account [!DNL ChatGPT Ads].

1. Fare clic su **[!UICONTROL Create audience]**.

1. Immettere un **[!UICONTROL Audience name]** e un **[!UICONTROL Description]** facoltativo.

1. Per **[!UICONTROL Audience file]**, fare clic su **[!UICONTROL Choose file]**, quindi individuare e selezionare il file.

1. (Solo file TXT) Select **[!UICONTROL Identifier type]**: *E-mail*, *Telefono*, *ID Android advertising (GAID)*, *E-mail con hash (SHA-256)* o *Telefono con hash (SHA-256)*.

1. Leggere le informative sulla privacy collegate e selezionare **[!UICONTROL I agree to these privacy policies.]**.

1. Fare clic su **[!UICONTROL Create audience]**.

L’elaborazione potrebbe richiedere del tempo. Fare clic su **[!UICONTROL Refresh]** per aggiornare lo stato del pubblico e il conteggio degli utenti corrispondenti. Se la creazione richiede più tempo del solito, controlla di nuovo l’elenco dopo alcuni minuti prima di provare di nuovo a creare il pubblico.

### Utilizzare un pubblico in una campagna {#audience-eligibility}

Utilizza i campi [!UICONTROL Include audience] e [!UICONTROL Exclude audience] nelle [impostazioni campagna](campaign-manage.md#campaign-settings):

* **Inclusione:** Il pubblico deve essere pronto e disporre di almeno 25.000 utenti corrispondenti.

* **Esclusione:** Il pubblico deve essere pronto, ma non esiste un numero minimo di utenti corrispondenti.

Non è possibile selezionare i tipi di pubblico che sono ancora in elaborazione, con elaborazione non riuscita o che non hanno utenti corrispondenti. Non puoi includere ed escludere entrambi lo stesso pubblico.

## Eliminare un pubblico personalizzato {#audience-delete}

Se si elimina un pubblico, questo viene archiviato in [!DNL OpenAI]. Non è possibile annullare l&#39;azione.

1. Nel menu principale, fare clic su **[!UICONTROL Conversational Ads Beta]**.

1. Nel sottomenu fare clic su **[!UICONTROL Audiences]**.

1. In alto a destra, seleziona un inserzionista e un account [!DNL ChatGPT Ads].

1. Nella colonna **[!UICONTROL Actions]** per il pubblico, fai clic su **[!UICONTROL ...]>[!UICONTROL Delete]**.

1. Nel messaggio di conferma, fare clic su **[!UICONTROL Delete audience]**.

>[!MORELIKETHIS]
>
>* [Informazioni su [!DNL ChatGPT Ads] in DSP](about.md)
>* [Gestione campagne pubblicitarie conversazionali](campaign-manage.md)
>* [Gestione account di annunci conversazionali](account-manage.md)
