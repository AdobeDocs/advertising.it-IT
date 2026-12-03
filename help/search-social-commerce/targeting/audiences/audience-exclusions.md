---
title: Gestisci esclusioni di pubblico per [!DNL Google Ads] e [!DNL Microsoft Advertising]
description: Scopri le esclusioni di pubblico di Google Ads e Microsoft Advertising, tra cui come eliminare le esclusioni di Google Ads.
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
source-git-commit: cab5e6126ed2f5a2a5a5e2c67a56f54f98363129
workflow-type: tm+mt
source-wordcount: '458'
ht-degree: 0%
---
# Gestisci esclusioni di pubblico per [!DNL Google Ads] e [!DNL Microsoft Advertising]

Solo *[!DNL Google Ads]e [!DNL Microsoft Advertising] account*

>[!NOTE]
>
>Le procedure in questa pagina non si applicano a [!DNL ChatGPT Ads]. Per escludere tipi di pubblico personalizzati da una campagna [!DNL ChatGPT Ads], selezionarli nell&#39;impostazione &quot;[!UICONTROL Exclude audience]&quot; nelle [impostazioni campagna](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md) anziché nella visualizzazione [!UICONTROL Exclusions].

Un&#39;esclusione di pubblico impedisce che gli annunci in una campagna o in un gruppo di annunci vengano mostrati agli utenti di un [pubblico](audience-manage.md) specifico.

Non puoi modificare un’esclusione di pubblico esistente in questa vista.

Per gli account [!DNL Google Ads], è possibile escludere qualsiasi tipo di pubblico. Per gli account [!DNL Microsoft Advertising], è possibile escludere solo i tipi di pubblico di remarketing dinamico.

>[!NOTE]
>
>Le esclusioni sostituiscono sempre [destinazioni pubblico](audience-targets-manage.md).

## Informazioni sulla visualizzazione [!UICONTROL Exclusions] {#audience-exclusions-view-about}

Nella visualizzazione [!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Exclusions] sono elencate le esclusioni di pubblico nella visualizzazione filtrata per l&#39;inserzionista selezionato.

La visualizzazione dei dati richiede l&#39;autorizzazione [!UICONTROL View Audiences]. Per creare esclusioni, selezionare righe ed eliminare esclusioni supportate è necessaria l&#39;autorizzazione [!UICONTROL Edit Audience Exclusions].

### Azioni disponibili

* [Configurare le esclusioni di pubblico](#audience-exclusions-create)

* [Eliminare le esclusioni di pubblico](#audience-exclusions-delete)

* [Copia tutti i dati nelle righe selezionate negli Appunti](#copy-to-clipboard)

## Configurare le esclusioni di pubblico {#audience-exclusions-create}

La creazione delle esclusioni richiede l&#39;autorizzazione [!UICONTROL Edit Audience Exclusions].

1. Nel menu principale fare clic su **[!UICONTROL Targeting]>[!UICONTROL Audiences]** e quindi sulla scheda **[!UICONTROL Exclusions]**.

1. Fare clic su **[!UICONTROL Create Exclusion]**.

1. In **[!UICONTROL Basic Settings]**, selezionare la rete di annunci e l&#39;account.

1. Select uno o più tipi di pubblico dall’account. Puoi cercare nell’elenco.

   I tipi di pubblico di [!DNL Google Ads] customer match sono disponibili solo per le campagne di ricerca e shopping.

1. Select: almeno una campagna o un gruppo di annunci da cui escludere i tipi di pubblico:

   * Per selezionare una campagna, fare clic sul cerchio di selezione accanto ad essa nella colonna **[!UICONTROL Campaigns]**.

   * Per selezionare singoli gruppi di annunci, fai clic sulla freccia accanto a una campagna per visualizzare la colonna **[!UICONTROL Adgroups]**, quindi fai clic sul cerchio di selezione accanto a ciascun gruppo di annunci applicabile.

   * Per trovare campagne o gruppi di annunci specifici, fai clic sull’icona del filtro nell’intestazione di colonna applicabile e immetti il testo da cercare.

   Le selezioni sono visualizzate in **[!UICONTROL Excluded]** nell&#39;area **[!UICONTROL Selection]**. Puoi selezionare le campagne e i relativi gruppi di annunci in modo indipendente.

1. Fare clic su **[!UICONTROL Review and Save]**.

1. Rivedi le selezioni. Per apportare modifiche, fare clic su **[!UICONTROL Edit]** nella sezione applicabile.

1. Fare clic su **[!UICONTROL Create]**.

## Eliminare le esclusioni di pubblico {#audience-exclusions-delete}

*[!DNL Google Ads]esclusioni solo*

Puoi eliminare una o più esclusioni di pubblico [!DNL Google Ads]. L&#39;eliminazione di [!DNL Microsoft Advertising] esclusioni non è supportata in questa visualizzazione.

1. Nel menu principale fare clic su **[!UICONTROL Targeting]>[!UICONTROL Audiences]** e quindi sulla scheda **[!UICONTROL Exclusions]**.

1. (Facoltativo) Filtra l’elenco per includere specifiche esclusioni di pubblico.

1. Select la casella di controllo accanto a ogni esclusione di [!DNL Google Ads] da eliminare. Non includere nella selezione le esclusioni da un altro network pubblicitario.

   Per suggerimenti sulla selezione di più righe, vedere &quot;[Select multiple rows](/help/search-social-commerce/common-tasks/navigation-editing-selection/multiple-rows-select.md)&quot;.

1. Nella barra degli strumenti Azioni in blocco fare clic su **[!UICONTROL Delete]**.

1. Nel messaggio di conferma, fare clic su **[!UICONTROL Confirm]**.

## Copia tutti i dati nelle righe selezionate negli Appunti {#copy-to-clipboard}

Copiare le informazioni visibili nelle righe selezionate, in base ai filtri applicati e alle colonne visibili nella vista. Le informazioni vengono salvate come valori separati da tabulazioni (TSV).

1. Select la casella di controllo accanto a ogni riga di cui si desidera copiare i dati.

1. Nella barra degli strumenti Azioni in blocco fare clic su **[!UICONTROL Copy]**.

>[!MORELIKETHIS]
>
>* [Gestione tipi di pubblico](audience-manage.md)
>* [Gestisci destinazioni pubblico per [!DNL Google Ads] e [!DNL Microsoft Advertising]](audience-targets-manage.md)
