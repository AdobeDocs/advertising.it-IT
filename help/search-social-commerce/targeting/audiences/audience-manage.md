---
title: Gestire i tipi di pubblico
description: Scopri la libreria del pubblico e come gestire i tipi di pubblico supportati per [!DNL Google Ads], [!DNL Microsoft Advertising] e [!DNL ChatGPT Ads].
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
subfeature_v2:
  - id: f3d33161-c519-436e-bbbd-730ba428736b
    internal-label: Campaign management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 939c2d3f0d6f9230313d7f68423a05bb39512c08
workflow-type: tm+mt
source-wordcount: '2121'
ht-degree: 0%
---
# Gestire i tipi di pubblico

Solo account *[!DNL Google Ads], [!DNL Microsoft Advertising] e [!DNL ChatGPT Ads]*

Un pubblico è un gruppo di utenti che puoi utilizzare come [target](audience-targets-manage.md) o [esclusione](audience-exclusions.md) per campagne e gruppi di annunci supportati nella stessa rete di annunci. La rete di annunci determina la dimensione del pubblico che deve essere targetizzabile.

Per [!DNL ChatGPT Ads], seleziona i tipi di pubblico da includere o escludere nelle [impostazioni della campagna](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md), anziché nelle visualizzazioni [!UICONTROL Targets] e [!UICONTROL Exclusions].

## Informazioni sulla visualizzazione [!UICONTROL Library] {#audience-view-about}

Nella visualizzazione [!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Library] sono elencati i tipi di pubblico per l&#39;inserzionista selezionato.

### Tipi di pubblico per rete

Utilizza il menu **[!UICONTROL Network]** per scegliere quali tipi di pubblico visualizzare:

* **[!UICONTROL All Other Network]:** tipi di pubblico [!DNL Google Ads] e [!DNL Microsoft Advertising], inclusi:

  * **[!DNL Google Ads]:** tipi di pubblico basati su dati del cliente, di mercato e simili.

  * **[!DNL Microsoft Advertising]:** remarketing, remarketing dinamico, personalizzato, corrispondenza cliente, sul mercato e tipi di pubblico simili.

* **[!UICONTROL ChatGPT Ads]:** tipi di pubblico nell&#39;elenco clienti che appartengono a singoli account [!DNL ChatGPT Ads].

### Autorizzazioni richieste

* **[!UICONTROL View Audiences]:** Visualizzare i dati sul pubblico.

* **[!UICONTROL Edit Audience Library]:** Crea e modifica i tipi di pubblico supportati, seleziona le righe ed elimina i tipi di pubblico supportati.

### Azioni disponibili

* [Crea un pubblico personalizzato  [!DNL ChatGPT Ads]  da un elenco di clienti](#audience-chatgpt-create)

* [Creare un pubblico di corrispondenza cliente da un elenco di dati cliente](#audience-customer-list-create)

* [Crea un pubblico  [!DNL Google Ads] da [!DNL Adobe] tipi di pubblico](#audience-adobe-create)

* [Creare un pubblico di remarketing dinamico per Microsoft Advertising](#audience-dynamic-create)

* [Aggiornare un pubblico di corrispondenza cliente utilizzando un elenco di dati cliente](#audience-customer-list-edit)

* [Modificare un pubblico di remarketing dinamico](#audience-dynamic-edit)

* [Eliminare un pubblico di remarketing dinamico](#audience-delete)

* [Copia tutti i dati nelle righe selezionate negli Appunti](#copy-to-clipboard)

## Origini dati del pubblico {#audience-data-sources}

Puoi utilizzare i tipi di pubblico in base alle seguenti origini dati:

* **Segmenti di pubblico di Adobe:** gli inserzionisti con account Adobe Audience Manager o Adobe Analytics con consenso possono utilizzare [!DNL Google Ads] tipi di pubblico con corrispondenza cliente in base ai segmenti [!DNL Adobe] esistenti.

  * Per gli inserzionisti con account [!DNL Analytics] che non dispongono di Audience Manager, il pubblico utilizza gli ID utente di [!DNL Analytics] segmenti condivisi con Adobe CX Enterprise.

  * Per gli inserzionisti con account Audience Manager, il pubblico utilizza gli ID utente dei segmenti Audience Manager con Search, Social e Commerce come destinazione. Possono includere [!DNL Analytics] segmenti pubblicati in Adobe CX Enterprise e segmenti creati utilizzando la Libreria tipi di pubblico di Adobe CX Enterprise.

  L&#39;account [!DNL Google Ads] deve essere [idoneo per customer match](https://support.google.com/adspolicy/answer/6299717) e ha acconsentito a [segmenti ID utente](https://support.google.com/google-ads/answer/9199250). L’account dell’inserzionista in Search, Social e Commerce deve essere configurato anche per consentire la creazione di tipi di pubblico in base ai clienti. Contatta il team del tuo account Adobe per abilitare questa funzione.

  [!DNL Adobe] i dati dei segmenti e i file di sincronizzazione dei cookie per i tipi di pubblico basati su dati del cliente vengono sincronizzati con [!DNL Google Ads] al giorno.

* **Elenchi e-mail di Adobe Campaign:** Il team dell&#39;account di Adobe può aiutarti a configurare un flusso di lavoro per creare e aggiornare un pubblico con corrispondenza cliente [!DNL Google Ads] da un elenco e-mail in [!DNL Campaign]. Il flusso di lavoro è configurato in [!DNL Campaign], non nella libreria del pubblico. Consulta &quot;[Creare un pubblico di corrispondenza cliente da un elenco e-mail di Adobe Campaign](/help/search-social-commerce/legacy-ui/campaign-management/campaigns/google-audience-from-campaign-email-list.md).&quot;

* **Elenchi dati cliente:** Gli inserzionisti con account idonei [!DNL Google Ads] o [!DNL Microsoft Advertising] possono utilizzare i tipi di pubblico di corrispondenza cliente basati su file CSV contenenti identificatori primari dai sistemi CRM (Customer Relationship Management). Gli account di [!DNL ChatGPT Ads] supportano [tipi di pubblico personalizzati creati da elenchi di clienti CSV o TXT](#audience-chatgpt-create).

* **Elenchi di remarketing dinamico:** gli inserzionisti con [!DNL Microsoft Advertising] account possono utilizzare tipi di pubblico in base agli utenti che hanno recentemente interagito con i loro prodotti, ad esempio i visualizzatori di prodotti o gli acquirenti precedenti. Questi tipi di pubblico richiedono il tag di conversione JavaScript e di tracciamento del pubblico della rete di annunci sulle relative pagine web.

  I tipi di pubblico di remarketing dinamico possono essere utilizzati con campagne di acquisto sulle reti di ricerca e pubblico per effettuare il retargeting degli utenti con annunci di prodotti e con campagne di ricerca per indirizzare nuovamente gli utenti con annunci di testo e annunci di ricerca dinamici.

  >[!NOTE]
  >
  >I modificatori di offerte per i target del pubblico di remarketing dinamico non sono ottimizzati nei portfolio con l&#39;impostazione [!UICONTROL Auto-optimize Bid Adjustment Values].

>[!NOTE]
>
>Per i tipi di pubblico [!DNL Google Ads] e [!DNL Microsoft Advertising], Search, Social e Commerce non memorizzano i dati dei clienti caricati o i dati dei clienti dai segmenti [!DNL Adobe] utilizzati per creare o modificare un pubblico.

## Crea un pubblico personalizzato [!DNL ChatGPT Ads] da un elenco di clienti {#audience-chatgpt-create}

*Gli annunci in [!DNL ChatGPT] sono una funzionalità pilota di[!DNL OpenAI]*

Crea un pubblico personalizzato da un elenco di clienti per includere o escludere persone nelle campagne [!DNL ChatGPT Ads]. La creazione di un pubblico richiede l&#39;autorizzazione [!UICONTROL Edit Audience Library].

Non puoi modificare un pubblico [!DNL ChatGPT Ads] dopo averlo creato. Per utilizzare un elenco clienti diverso, crea un nuovo pubblico e aggiorna le [impostazioni della campagna](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md).

### Preparare il file del pubblico

Utilizza un file CSV o TXT fino a 500 MB. Gli identificatori supportati includono indirizzi e-mail e numeri di telefono non elaborati o con hash SHA-256 e GAID (Android advertising ID) non elaborati.

* **CSV:** Includi intestazioni che identificano i dati in ogni colonna. Le intestazioni supportate sono `email`, `phone_number`, `phone`, `email_sha256`, `phone_number_sha256` e `gaid`.

* **TXT:** Includere un identificatore per riga, senza riga di intestazione. Al momento del caricamento del file, seleziona il tipo di identificatore.

### Carica l’elenco e crea il pubblico

1. Nel menu principale fare clic su **[!UICONTROL Targeting]>[!UICONTROL Audiences]** e quindi sulla scheda **[!UICONTROL Library]**.

1. Select **[!UICONTROL ChatGPT Ads]** dal menu **[!UICONTROL Network]**.

1. Fare clic su **[!UICONTROL Create Audience]**.

1. In **[!UICONTROL Basic Settings]**, selezionare [!DNL ChatGPT Ads] e l&#39;account.

1. In **[!UICONTROL Audience Details]**, immettere un **[!UICONTROL Audience Name]** e un **[!UICONTROL Description]** facoltativo.

1. Leggere le policy sulla privacy [!DNL Adobe] e [!DNL ChatGPT] collegate e selezionare la casella di controllo per indicare che si accettano le relative condizioni.

1. Per **[!UICONTROL Audience file]**, selezionare il file dal dispositivo o dalla rete.

1. (Solo file TXT) Select **[!UICONTROL Identifier type]**: *[!UICONTROL Email]*, *[!UICONTROL Phone]*, *[!UICONTROL Android advertising ID (GAID)]*, *[!UICONTROL Hashed Email (SHA-256)]* o *[!UICONTROL Hashed Phone (SHA-256)]*.

1. Fare clic su **[!UICONTROL Upload File]** e attendere il completamento del caricamento.

1. Fare clic su **[!UICONTROL Review and Save]**.

1. Controlla le impostazioni. Per modificare un&#39;impostazione, fare clic su **[!UICONTROL Edit]** nella sezione applicabile.

1. Fare clic su **[!UICONTROL Create]**.

L’elaborazione potrebbe richiedere del tempo. Nella visualizzazione [!UICONTROL Library], fai clic su **[!UICONTROL Refresh]** per aggiornare i dati sul pubblico.

Dopo l&#39;elaborazione, selezionare il pubblico in **[!UICONTROL Include audience]** o **[!UICONTROL Exclude audience]** nelle [impostazioni campagna](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md). Il pubblico deve appartenere allo stesso account della campagna e soddisfare i requisiti di idoneità per l’inclusione o l’esclusione.

## Creare un pubblico di corrispondenza cliente da un elenco di dati cliente {#audience-customer-list-create}

Account *[!DNL Google Ads]e [!DNL Microsoft Advertising] idonei solo per la corrispondenza cliente*

Per [!DNL Microsoft Advertising], il file può includere indirizzi di posta elettronica. Per [!DNL Google Ads], il file può includere indirizzi di posta elettronica, indirizzi postali, numeri di telefono, ID utente o ID dispositivo mobile.

1. Prepara un file CSV fino a 10 MB con i dati del cliente nel formato richiesto.

   È necessario eseguire l’hashing di nomi e cognomi, indirizzi e-mail e numeri di telefono utilizzando SHA-256. Segui i requisiti di formattazione della rete di annunci per il tipo di identificatore selezionato. Consulta le [linee guida per la formattazione di Google Ads](https://support.google.com/google-ads/answer/7476159) o le [istruzioni di Microsoft Advertising per la preparazione degli elenchi di corrispondenze dei clienti](https://help.ads.microsoft.com/#apex/ads/en/56921).

1. Nel menu principale fare clic su **[!UICONTROL Targeting]>[!UICONTROL Audiences]** e quindi sulla scheda **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** dal menu **[!UICONTROL Network]**.

1. Fare clic su **[!UICONTROL Create Audience]**.

1. In **[!UICONTROL Basic Settings]**, selezionare la rete di annunci e l&#39;account.

1. In **[!UICONTROL Data Source]**, selezionare l&#39;opzione dell&#39;elenco clienti.

1. Immettere **[!UICONTROL Audience Name]** e selezionare **[!UICONTROL Data Upload Type]**:

   * ([!DNL Microsoft Advertising]) **[!UICONTROL Emails]**.

   * ([!DNL Google Ads]) **[!UICONTROL Emails, Phones, and/or Mailing Addresses]**, **[!UICONTROL User IDs]** o **[!UICONTROL Mobile Device IDs]**.

     Utilizzare gli elenchi degli ID utente solo quando l&#39;account [!DNL Google Ads] è idoneo e ha prestato il consenso per i segmenti degli ID utente.

1. (Solo ID dispositivo mobile) Select **[!UICONTROL OS Type]** e immetti **[!UICONTROL App ID]**.

   Per un&#39;app Android, utilizzare il nome del pacchetto in [!DNL Google Play], ad esempio `com.example.game` da `https://play.google.com/store/apps/details?id=com.example.game`. Per un&#39;app iOS, usa il suo ID applicazione da [!DNL App Store], ad esempio `id284882215`. Il tuo team di sviluppo può fornire l’ID.

1. In **[!UICONTROL Select File]**, selezionare il file CSV dal dispositivo o dalla rete.

1. Select la casella di controllo per indicare che si è d&#39;accordo con le politiche sulla privacy di [!DNL Adobe] e della rete di annunci.

1. ([!DNL Google Ads]; facoltativo) Se svolgi attività commerciali nello Spazio economico europeo (SEE) o nel Regno Unito (UK) e hai raccolto tutti i consensi utente richiesti, seleziona la casella di controllo consenso per inviare lo stato del consenso come **[!UICONTROL GRANTED]** per la pubblicità e la personalizzazione degli annunci.

   Se lasci la casella di controllo deselezionata, lo stato del consenso viene inviato come **[!UICONTROL UNSPECIFIED]**. [!DNL Google Ads] ignora i dati per gli utenti del SEE e del Regno Unito con uno stato di consenso non specificato, che può causare discrepanze di dati e problemi di prestazioni.

1. Fare clic su **[!UICONTROL Upload File]** e attendere il completamento del caricamento.

1. Configurare le impostazioni del pubblico rimanente, incluso **[!UICONTROL Membership Days]** se disponibile.

   I giorni di appartenenza specificano per quanto tempo gli utenti<!-- cookies --> rimangono nel pubblico. Segui i limiti mostrati nel modulo per l’account e il tipo di pubblico selezionati.

1. Fare clic su **[!UICONTROL Review and Save]**.

1. Controlla le impostazioni. Per modificare un&#39;impostazione, fare clic su **[!UICONTROL Edit]** nella sezione applicabile.

1. Fare clic su **[!UICONTROL Create]**.

L’elaborazione del file da parte della rete di annunci potrebbe richiedere fino a 24 ore. Consulta la [documentazione di Google Ads sulla corrispondenza del cliente e le sue limitazioni](https://support.google.com/displayvideo/answer/9539301).

## Crea [!DNL Google Ads] tipi di pubblico di corrispondenza cliente da [!DNL Adobe] tipi di pubblico {#audience-adobe-create}

*Inserzionisti solo con integrazione Adobe Advertising-Adobe Audience Manager o Adobe Advertising-Adobe Analytics*

Viene creato un pubblico [!DNL Google Ads] separato per ogni segmento [!DNL Adobe] selezionato. Ogni nuovo pubblico ha lo stesso nome del pubblico [!DNL Adobe] originale. Non puoi modificare questi tipi di pubblico nella libreria.

1. Completa i prerequisiti:

   1. Chiedere a un amministratore [!DNL Adobe] o a un account manager di abilitare i tipi di pubblico di corrispondenza dei clienti per l&#39;inserzionista.

   1. Implementare il [servizio Adobe Experience Platform Identity](https://experienceleague.adobe.com/docs/id-service/using/home.html?lang=it){target="_blank"} versione 2.0 o successiva.

   1. Distribuisci il seguente tag il più in alto possibile sulle pagine web dell’inserzionista da cui monitorare il pubblico:

      `<script src="//pixel.everesttech.net/rlsa/<Advertising_Cloud_UserID>" type="text/javascript"> </script>`

      Sostituisci `Advertising_Cloud_UserID` con l&#39;ID utente numerico univoco dell&#39;inserzionista.

   1. Chiedi a un utente autorizzato [di configurare la sincronizzazione con l&#39;account organizzazione dell&#39;inserzionista in Adobe CX Enterprise](/help/search-social-commerce/legacy-ui/admin/sync-adobe-audiences.md).

1. Nel menu principale fare clic su **[!UICONTROL Targeting]>[!UICONTROL Audiences]** e quindi sulla scheda **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** dal menu **[!UICONTROL Network]** e quindi fare clic su **[!UICONTROL Create Audience]**.

1. In **[!UICONTROL Basic Settings]**, selezionare [!DNL Google Ads] e l&#39;account.

1. In **[!UICONTROL Data Source]**, selezionare l&#39;opzione di pubblico [!DNL Adobe].

   Se nel modulo viene richiesto di contattare l’Adobe Account Manager, la funzione non è abilitata per l’inserzionista. Non puoi continuare finché non viene abilitato.

1. In **[!UICONTROL Adobe Audience]**, selezionare uno o più segmenti disponibili. Puoi cercare nell’elenco.

1. Select l&#39;opzione ID utente dell&#39;elenco clienti disponibile in **[!UICONTROL Audience Type]**.

1. Select la casella di controllo per indicare che si è d&#39;accordo con le politiche sulla privacy di [!DNL Adobe] e della rete di annunci.

1. Configurare le impostazioni del pubblico rimanente, incluso **[!UICONTROL Membership Days]** se disponibile.

   Segui i limiti mostrati nel modulo per l’account e il tipo di pubblico selezionati.

1. Fare clic su **[!UICONTROL Review and Save]**, rivedere le impostazioni e quindi fare clic su **[!UICONTROL Create]**.

Search, Social e Commerce inviano automaticamente un URL di tracciamento [!DNL Google] a ciascun segmento di origine in modo che [!DNL Google] possa tracciare il pubblico. [!DNL Google] potrebbe richiedere fino a 24 ore per elaborare il pubblico.

>[!TIP]
>
>Per la segmentazione in tempo reale, utilizza tipi di pubblico creati da Audience Manager. [!DNL Analytics] segmenti sincronizzati in Adobe CX Enterprise potrebbero avere popolazioni più piccole perché sono sincronizzati ogni giorno. Gli utenti idonei per un segmento non possono essere inclusi fino al giorno successivo.

## Creare un pubblico di remarketing dinamico per Microsoft Advertising {#audience-dynamic-create}

Puoi creare più tipi di pubblico di remarketing dinamico utilizzando lo stesso tag di tracciamento.

1. Implementa il tag [UET (Universal Event Tracking) di Microsoft Advertising con l&#39;ID prodotto e i parametri del tipo di pagina richiesti](https://help.ads.microsoft.com/#apex/ads/en/56910/1/#exp85) nelle pagine Web pertinenti. Identifica il nome del tag.

1. Nel menu principale fare clic su **[!UICONTROL Targeting]>[!UICONTROL Audiences]** e quindi sulla scheda **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** dal menu **[!UICONTROL Network]** e quindi fare clic su **[!UICONTROL Create Audience]**.

1. In **[!UICONTROL Basic Settings]**, selezionare [!DNL Microsoft Advertising] e l&#39;account.

1. In **[!UICONTROL Data Source]**, selezionare l&#39;opzione dell&#39;elenco di remarketing dinamico.

1. Immettere **[!UICONTROL Audience Name]**.

1. In **[!UICONTROL Tag Name]**, selezionare il tag UET nelle pagine Web di cui fanno parte gli utenti del pubblico.

1. In **[!UICONTROL Whom to add to your audience]**, selezionare **[!UICONTROL General Visitors]**, **[!UICONTROL Product Searchers]**, **[!UICONTROL Product Viewers]**, **[!UICONTROL Past Buyers]** o **[!UICONTROL Shopping Cart Abandoners]**.

1. Configurare le impostazioni del pubblico rimanente, incluso **[!UICONTROL Membership Days]** se disponibile. Seguire i limiti indicati nel modulo.

1. Fare clic su **[!UICONTROL Review and Save]**, rivedere le impostazioni e quindi fare clic su **[!UICONTROL Create]**.

I tipi di pubblico di remarketing dinamico sono idonei al targeting una volta che includono almeno 300 utenti.

## Aggiornare un pubblico di corrispondenza cliente utilizzando un elenco di dati cliente {#audience-customer-list-edit}

Solo *[!DNL Google Ads]e [!DNL Microsoft Advertising] account*

È possibile aggiornare i tipi di pubblico di corrispondenza clienti creati da file di dati, ma non i tipi di pubblico [!DNL Google Ads] creati da [!DNL Adobe]. È possibile aggiungere o eliminare membri o sostituire tutti i membri esistenti. Non puoi modificare più tipi di pubblico della libreria contemporaneamente né modificare **[!UICONTROL Audience Name]**, **[!UICONTROL Data Source]** o **[!UICONTROL Data Upload Type]**.

1. Prepara un file CSV fino a 10 MB nel formato richiesto, utilizzando lo stesso tipo di dati dell’elenco originale.

   È necessario eseguire l’hashing di nomi e cognomi, indirizzi e-mail e numeri di telefono utilizzando SHA-256. Segui i requisiti di formattazione della rete di annunci per il tipo di identificatore selezionato. Consulta le [linee guida per la formattazione di Google Ads](https://support.google.com/google-ads/answer/7476159) o le [istruzioni di Microsoft Advertising per la preparazione degli elenchi di corrispondenze dei clienti](https://help.ads.microsoft.com/#apex/ads/en/56921).

1. Nel menu principale fare clic su **[!UICONTROL Targeting]>[!UICONTROL Audiences]** e quindi sulla scheda **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** dal menu **[!UICONTROL Network]**.

1. Select la casella di controllo accanto a un pubblico, quindi fare clic su **[!UICONTROL Edit]** nella barra degli strumenti Azioni collettive.

1. (Solo per ID dispositivo mobile) Select **[!UICONTROL OS Type]** e immetti di nuovo **[!UICONTROL App ID]**, utilizzando la stessa app e lo stesso sistema operativo dell&#39;elenco originale.

1. In **[!UICONTROL Select Action]**, selezionare:

   * **[!UICONTROL Add]:** Aggiungi membri dal file caricato che non sono già nel pubblico.

   * **[!UICONTROL Delete]:** Rimuovi dal pubblico i membri nel file caricato.

   * **[!UICONTROL Replace]:** Sostituisci tutti i membri del pubblico esistenti con i dati caricati.

1. In **[!UICONTROL Select File]**, seleziona il file CSV, accetta le informative sulla privacy e configura l&#39;impostazione di consenso applicabile.

   Ogni volta che aggiorni il pubblico, è necessario caricare un nuovo file e accettare le informative sulla privacy.

1. Fare clic su **[!UICONTROL Upload File]** e attendere il completamento del caricamento.

1. Fare clic su **[!UICONTROL Review and Save]**, rivedere le impostazioni e quindi fare clic su **[!UICONTROL Update]**.

L’elaborazione degli aggiornamenti del pubblico da parte della rete di annunci potrebbe richiedere del tempo.

## Modificare un pubblico di remarketing dinamico {#audience-dynamic-edit}

È possibile modificare il nome di un pubblico di remarketing dinamico [!DNL Microsoft Advertising], il tag UET e il tipo di visitatore. Non è possibile modificare più tipi di pubblico della libreria contemporaneamente.

1. Nel menu principale fare clic su **[!UICONTROL Targeting]>[!UICONTROL Audiences]** e quindi sulla scheda **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** dal menu **[!UICONTROL Network]**.

1. Select la casella di controllo accanto a un pubblico di remarketing dinamico e quindi fare clic su **[!UICONTROL Edit]** nella barra degli strumenti Azioni collettive.

1. Modifica **[!UICONTROL Audience Name]**, **[!UICONTROL Tag Name]** o **[!UICONTROL Whom to add to your audience]**.

1. Configura tutte le altre impostazioni modificabili nel modulo.

1. Fare clic su **[!UICONTROL Review and Save]**, rivedere le impostazioni e quindi fare clic su **[!UICONTROL Update]**.

## Eliminare un pubblico di remarketing dinamico {#audience-delete}

Puoi eliminare [!DNL Microsoft Advertising] tipi di pubblico di remarketing dinamico uno alla volta. Non puoi eliminare altri tipi di pubblico [!DNL Google Ads] o [!DNL Microsoft Advertising] dalla libreria.

1. Nel menu principale fare clic su **[!UICONTROL Targeting]>[!UICONTROL Audiences]** e quindi sulla scheda **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** dal menu **[!UICONTROL Network]**.

1. Select: seleziona la casella di controllo accanto a un pubblico di remarketing dinamico.

1. Nella barra degli strumenti Azioni in blocco fare clic su **[!UICONTROL Delete]**.

1. Nel messaggio di conferma, fare clic su **[!UICONTROL Confirm]**.

## Copia tutti i dati nelle righe selezionate negli Appunti {#copy-to-clipboard}

Copiare le informazioni visibili nelle righe selezionate, in base ai filtri applicati e alle colonne visibili nella vista. Le informazioni vengono salvate come valori separati da tabulazioni (TSV).

1. Select la casella di controllo accanto a ogni riga di cui si desidera copiare i dati.

1. Nella barra degli strumenti Azioni in blocco fare clic su **[!UICONTROL Copy]**.

>[!MORELIKETHIS]
>
>* [Gestisci destinazioni pubblico per [!DNL Google Ads] e [!DNL Microsoft Advertising]](audience-targets-manage.md)
>* [Gestire le esclusioni di pubblico per [!DNL Google Ads] e [!DNL Microsoft Advertising]](audience-exclusions.md)
