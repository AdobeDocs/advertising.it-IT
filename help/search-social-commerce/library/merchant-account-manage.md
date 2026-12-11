---
title: Gestisci account centro esercenti
description: Scopri come creare e gestire i dettagli dell’account per gli account Google Merchant Center e Microsoft Merchant Center.
feature: Search Campaign Management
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
source-wordcount: '705'
ht-degree: 0%
---
# Gestisci account centro esercenti

Search, Social e Commerce possono scaricare e visualizzare ogni giorno i dati dei prodotti per gli account [!DNL Google Merchant Center] e [!DNL Microsoft Merchant Center] dell&#39;inserzionista. Per lavorare direttamente con i dati di prodotto in Search, Social e Commerce, crea un record account corrispondente contenente le credenziali di accesso all’account e con l’accesso abilitato.

Per visualizzare gli account del centro commerciale, è necessario disporre dell&#39;autorizzazione [!UICONTROL View Products]. Per creare, modificare o autenticare nuovamente gli account, è necessario disporre dell&#39;autorizzazione [!UICONTROL Edit Products].

## Informazioni sulla scheda [!UICONTROL Accounts] {#account-view-about}

In [!UICONTROL Library] > [!UICONTROL Products], nella scheda [!UICONTROL Accounts] sono elencati gli account del centro commerciale. Da questa scheda puoi creare e modificare i dettagli dell’account. Nella scheda [!UICONTROL Products] sono elencati i dati di prodotto.

### Azioni disponibili

* [Crea dettagli account esercente](#create-merchant-account)

* [Modifica dettagli account esercente](#edit-merchant-account)

* [Autentica di nuovo un account esercente](#reauthenticate)

* [Abilitare o disabilitare l’accesso a un account esercente](#enable-disable-merchant-account)

## Crea dettagli account esercente {#create-merchant-account}

Per recuperare i dati di prodotto per un account esercente, crea un record account corrispondente e abilita l’accesso all’account.

>[!NOTE]
>
>Per creare un account effettivo sulla rete di esercenti, vai al sito web della rete.

1. Nel menu principale fare clic su **[!UICONTROL Library]>[!UICONTROL Products]** e quindi sulla scheda **[!UICONTROL Accounts]**.

1. Fare clic su **[!UICONTROL Create Account]** o **[!UICONTROL +]**.

   Il pulsante visualizzato dipende dalla larghezza del browser.

1. Select **[!UICONTROL Google Merchant Center]** o **[!UICONTROL Bing Merchant Center]** (per [!DNL Microsoft Merchant Center]), quindi fare clic su **[!UICONTROL Next]**.

1. Nella scheda [!UICONTROL Authenticate], completa l&#39;accesso nella finestra popup utilizzando le credenziali dell&#39;inserzionista e concedi l&#39;accesso all&#39;account richiesto.

   La schermata di installazione si aggiorna automaticamente e visualizza [!UICONTROL Authentication Successful] quando l&#39;autenticazione ha esito positivo. Per riaprire la finestra di accesso, fare clic su **[!UICONTROL Open login again]**. Se il browser blocca la finestra, modifica le impostazioni del browser per consentire la visualizzazione di popup per il sito.

1. Fare clic su **[!UICONTROL Next]**.

1. Nella scheda [!UICONTROL Create Account], specifica le [impostazioni account esercente](#merchant-account-settings), inclusi il nome account e l&#39;ID archivio. Lascia **[!UICONTROL EF Account Type]** impostato su **[!UICONTROL Enabled]** per recuperare i dati del prodotto.

1. Fare clic su **[!UICONTROL Save]**.

   I dati di prodotto sono disponibili dopo la successiva sincronizzazione giornaliera.

## Modifica dettagli account esercente {#edit-merchant-account}

Per modificare il nome dell&#39;account, abilitare o disabilitare l&#39;accesso o aggiornare la connessione, modificare i dettagli dell&#39;account. Puoi modificare un solo account esercente alla volta.

>[!NOTE]
>
>Per modificare un account effettivo sulla rete di esercenti, visitare il sito Web della rete.

1. Nel menu principale fare clic su **[!UICONTROL Library]>[!UICONTROL Products]** e quindi sulla scheda **[!UICONTROL Accounts]**.

1. Select l’account in uno dei seguenti modi:

   * Select la casella di controllo accanto al nome dell&#39;account, quindi fare clic su **[!UICONTROL Edit]** nella barra degli strumenti Azioni collettive.

   * Posizionare il cursore sul nome dell&#39;account, fare clic su **[!UICONTROL ...]** e quindi su **[!UICONTROL Edit]**.

1. Nella scheda [!UICONTROL Account Details], modifica le [impostazioni account esercente](#merchant-account-settings).

   Non puoi modificare l’origine del prodotto, l’ID store o il fuso orario per un account esistente.

1. Fare clic su **[!UICONTROL Save]**.

## Autentica di nuovo un account esercente {#reauthenticate}

Per aggiornare la connessione o le autorizzazioni di aggiornamento, autenticare nuovamente l&#39;account.

1. [Apri le impostazioni dell&#39;account esercente per la modifica](#edit-merchant-account).

1. In [!UICONTROL Account Authentication] nella scheda [!UICONTROL Account Details], fare clic su **[!UICONTROL Re authenticate]**.

1. Completa l’accesso nella finestra a comparsa e concedi l’accesso all’account richiesto.

   Al termine dell’autenticazione, le nuove credenziali vengono salvate.

1. Se hai anche modificato il nome dell&#39;account o lo stato abilitato, fai clic su **[!UICONTROL Save]** per salvare le modifiche.

## Abilitare o disabilitare l’accesso a un account esercente {#enable-disable-merchant-account}

Quando disattivi un account esercente, Search, Social e Commerce non vi accedono e di conseguenza non recupera i dati di prodotto aggiornati. I dati raccolti mentre l’account era abilitato vengono comunque memorizzati e gli annunci esistenti creati utilizzando i dati del prodotto non vengono aggiornati, messi in pausa o eliminati in base al modello di feed e alle impostazioni dei dati di feed. In seguito, potrai abilitare l’account per riprendere a recuperare i dati di prodotto.

1. [Apri le impostazioni dell&#39;account esercente per la modifica](#edit-merchant-account).

1. In [!UICONTROL Account Synchronization and Management] nella scheda [!UICONTROL Account Details], attivare o disattivare **[!UICONTROL Account Enabled]**.

1. Fare clic su **[!UICONTROL Save]**.

## Impostazioni account esercente {#merchant-account-settings}

### Scheda [!UICONTROL Create Account]

*Solo nuovi account*

**[!UICONTROL Account Name]:** (obbligatorio) il nome visualizzato per l&#39;account in Search, Social e Commerce.

**[!UICONTROL Store ID]:** (obbligatorio) ID dell&#39;account o dell&#39;archivio del centro commerciale.

**[!UICONTROL EF Account Type]:** se Search, Social e Commerce accedono all&#39;account:

* *[!UICONTROL Enabled]* (impostazione predefinita): Search, Social e Commerce possono accedere all&#39;account per recuperare i dati del prodotto.

* *[!UICONTROL Disabled]:* Search, Social e Commerce non accedono all&#39;account né recuperano i dati di prodotto aggiornati.

**[!UICONTROL Time Zone]:** Il fuso orario dell&#39;account. Il fuso orario dell&#39;inserzionista è selezionato per impostazione predefinita quando è disponibile un fuso orario corrispondente. Non puoi modificare il valore di un account esistente.

### Scheda [!UICONTROL Account Details]

*Solo account esistenti*

**[!UICONTROL Account Name]:** nome visualizzato per l&#39;account in Search, Social e Commerce.

**[!UICONTROL Store ID]:** (sola lettura) ID dell&#39;account o dell&#39;archivio del centro commerciale.

**[!UICONTROL Time Zone]:** (sola lettura) Il fuso orario dell&#39;account.

**[!UICONTROL Account Enabled]:** se Search, Social e Commerce accedono all&#39;account per recuperare i dati del prodotto.

**[!UICONTROL Re authenticate]:** Utilizzare per aggiornare la connessione o le autorizzazioni di aggiornamento.

>[!MORELIKETHIS]
>
>* [Informazioni sugli account di rete di annunci](/help/search-social-commerce/manage/accounts/ad-network-account-about.md)
>* [Implementa [!DNL Google Ads] campagne acquisti](/help/search-social-commerce/manage/special-workflows/google-shopping-campaigns.md)
>* [Implementa [!DNL Microsoft Advertising] campagne acquisti](/help/search-social-commerce/manage/special-workflows/microsoft-shopping-campaigns.md)
