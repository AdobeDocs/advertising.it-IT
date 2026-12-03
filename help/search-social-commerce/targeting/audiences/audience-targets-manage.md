---
title: Gestisci destinazioni pubblico per [!DNL Google Ads] e [!DNL Microsoft Advertising]
description: Scopri come gestire i target di pubblico e le relative regolazioni delle offerte per Google Ads e Microsoft Advertising.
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
source-wordcount: '787'
ht-degree: 0%
---
# Gestisci destinazioni pubblico per [!DNL Google Ads] e [!DNL Microsoft Advertising]

Solo *[!DNL Google Ads]e [!DNL Microsoft Advertising] account*

>[!NOTE]
>
>Le procedure in questa pagina non si applicano a [!DNL ChatGPT Ads]. Per eseguire il targeting dei tipi di pubblico personalizzati in una campagna [!DNL ChatGPT Ads], selezionarli nell&#39;impostazione &quot;[!UICONTROL Include audience]&quot; nelle [impostazioni campagna](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md), anziché nella visualizzazione [!UICONTROL Targets].

[!DNL Google Ads] campagne e gruppi di annunci e [!DNL Microsoft Advertising] gruppi di annunci possono eseguire il targeting di [tipi di pubblico](audience-manage.md) specifici dalla stessa rete di annunci. La rete di annunci determina la dimensione del pubblico che deve essere targetizzabile.

Un target di pubblico associa un pubblico esistente a una campagna o a un gruppo di annunci. Puoi modificare la regolazione dell’offerta e lo stato delle destinazioni esistenti.

>[!NOTE]
>
>[Le esclusioni di pubblico](audience-exclusions.md) sovrascrivono sempre le destinazioni.

## Informazioni sulla visualizzazione [!UICONTROL Targets] {#audience-targets-view-about}

Nella vista [!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Targets] sono elencati i target del pubblico nella vista filtrata per l&#39;inserzionista selezionato.

La visualizzazione dei dati richiede l&#39;autorizzazione [!UICONTROL View Audiences]. La creazione, la modifica, la modifica dello stato e l&#39;eliminazione delle destinazioni richiedono l&#39;autorizzazione [!UICONTROL Edit Audience Targets].

### Azioni disponibili

* [Configurare i target del pubblico](#audience-targets-create)

* [Modifica regolazioni e stato dell’offerta di destinazione del pubblico](#audience-targets-edit)

* [Modificare lo stato o eliminare i target di pubblico](#audience-targets-status)

* [Copia tutti i dati nelle righe selezionate negli Appunti](#copy-to-clipboard)

## Configurare i target del pubblico {#audience-targets-create}

La creazione delle destinazioni richiede l&#39;autorizzazione [!UICONTROL Edit Audience Targets].

1. Nel menu principale fare clic su **[!UICONTROL Targeting]>[!UICONTROL Audiences]** e quindi sulla scheda **[!UICONTROL Targets]**.

1. Fare clic su **[!UICONTROL Create Target]**.

1. In **[!UICONTROL Basic Settings]**, selezionare la rete di annunci e l&#39;account.

1. Select uno o più tipi di pubblico dall’account. Puoi cercare nell’elenco.

   I tipi di pubblico di [!DNL Google Ads] customer match sono disponibili solo per le campagne di ricerca e shopping.

1. Select: almeno una campagna o un gruppo di annunci di destinazione:

   * Per selezionare una campagna, fare clic sul cerchio di selezione accanto ad essa nella colonna **[!UICONTROL Campaigns]**.

   * Per selezionare singoli gruppi di annunci, fai clic sulla freccia accanto a una campagna per visualizzare la colonna **[!UICONTROL Adgroups]**, quindi fai clic sul cerchio di selezione accanto a ciascun gruppo di annunci applicabile.

   * Per trovare campagne o gruppi di annunci specifici, fai clic sull’icona del filtro nell’intestazione di colonna applicabile e immetti il testo da cercare.

   Le selezioni sono visualizzate in **[!UICONTROL Included]** nell&#39;area **[!UICONTROL Selection]**. Puoi selezionare le campagne e i relativi gruppi di annunci in modo indipendente.

1. Fare clic su **[!UICONTROL Review and Save]**.

1. Rivedi le selezioni. Per apportare modifiche, fare clic su **[!UICONTROL Edit]** nella sezione applicabile.

1. Fare clic su **[!UICONTROL Create]**.

Per impostare facoltativamente un adeguamento dell&#39;offerta dopo la creazione delle destinazioni, [modificare le destinazioni](#audience-targets-edit).

## Modifica regolazioni e stato dell’offerta di destinazione del pubblico {#audience-targets-edit}

Puoi modificare uno o più target di pubblico alla volta. Le modifiche vengono applicate a tutte le destinazioni selezionate.

È inoltre possibile modificare la regolazione dell&#39;offerta di un singolo target direttamente nella tabella di dati facendo clic sul relativo valore nella colonna **[!UICONTROL Bid Adjustment]**.

>[!NOTE]
>
>Search, Social e Commerce ottimizzano automaticamente il modificatore di offerta quando la campagna principale utilizza la strategia di offerta CPC ed è in un portfolio configurato per ottimizzare automaticamente i valori di regolazione delle offerte per i target di pubblico. I modificatori di offerte per [!DNL Microsoft Advertising] target del pubblico di remarketing dinamico non sono ottimizzati.

1. Nel menu principale fare clic su **[!UICONTROL Targeting]>[!UICONTROL Audiences]** e quindi sulla scheda **[!UICONTROL Targets]**.

1. Select la casella di controllo accanto a ogni destinazione da modificare.

   Per suggerimenti sulla selezione di più righe, vedere &quot;[Select multiple rows](/help/search-social-commerce/common-tasks/navigation-editing-selection/multiple-rows-select.md)&quot;.

1. Nella barra degli strumenti Azioni in blocco fare clic su **[!UICONTROL Edit]**.

1. Modifica le [impostazioni di destinazione del pubblico](#audience-targets-edit-settings).

   Lascia un campo invariato per mantenere il valore esistente.

1. Fare clic su **[!UICONTROL Save]**.

## Modificare lo stato o eliminare i target di pubblico {#audience-targets-status}

Puoi mettere in pausa un target di pubblico attivo per disabilitare l’offerta per tale target e successivamente riprendere l’offerta attivandola. È inoltre possibile eliminare le destinazioni attive o in pausa.

1. Nel menu principale fare clic su **[!UICONTROL Targeting]>[!UICONTROL Audiences]** e quindi sulla scheda **[!UICONTROL Targets]**.

1. (Facoltativo) Filtra l’elenco per includere target di pubblico specifici.

1. Select la casella di controllo accanto a ogni oggetto di cui si desidera modificare lo stato.

1. Nella barra degli strumenti Azioni in blocco, fare clic su una delle opzioni seguenti:

   * **[!UICONTROL Activate]** per attivare le destinazioni selezionate.

   * **[!UICONTROL Pause]** per sospendere le destinazioni selezionate.

   * **[!UICONTROL Delete]** per eliminare le destinazioni selezionate.

1. Nel messaggio di conferma, fare clic su **[!UICONTROL Confirm]**.

## Copia tutti i dati nelle righe selezionate negli Appunti {#copy-to-clipboard}

Copiare le informazioni visibili nelle righe selezionate, in base ai filtri applicati e alle colonne visibili nella vista. Le informazioni vengono salvate come valori separati da tabulazioni (TSV).

1. Select la casella di controllo accanto a ogni riga di cui si desidera copiare i dati.

1. Nella barra degli strumenti Azioni in blocco fare clic su **[!UICONTROL Copy]**.

## Impostazioni destinazione pubblico {#audience-targets-edit-settings}

*Destinazioni pubblico esistenti*

**[!UICONTROL Bid Modifier]:** Come modificare la regolazione dell&#39;offerta di pubblico:

* *[!UICONTROL Set To]:* Sostituisci l&#39;adeguamento dell&#39;offerta esistente con la percentuale specificata.

* *[!UICONTROL Increase]:* Aumentare il valore esistente della percentuale specificata.

* *[!UICONTROL Decrease]:* Diminuire il valore esistente della percentuale specificata.

Per [!UICONTROL Increase] e [!UICONTROL Decrease], immettere un valore non negativo.

Per un valore impostato, 0% non regola l&#39;offerta. Gli altri valori supportati sono compresi tra -90% e 900%. Ad esempio, se l’offerta a livello di parola chiave è 1 USD e la regolazione dell’offerta del pubblico è del 50%, l’offerta per quel pubblico aumenta a 1,50 USD.

**[!UICONTROL Status]:** Select **[!UICONTROL Active]** per abilitare l&#39;offerta o **[!UICONTROL Paused]** per disabilitare l&#39;offerta per la destinazione.

Quando si modifica una singola destinazione, viene selezionato il relativo stato corrente. Quando si modificano più destinazioni, il campo mostra inizialmente **[!UICONTROL No change]**.

**[!UICONTROL Project Name]:** Nome facoltativo per il processo di modifica, disponibile in **[!UICONTROL ADDITIONAL DETAILS]**. Viene generato automaticamente un nome che puoi modificare.

**[!UICONTROL Description]:** Descrizione facoltativa del processo di modifica, disponibile in **[!UICONTROL ADDITIONAL DETAILS]**.

>[!MORELIKETHIS]
>
>* [Gestione tipi di pubblico](audience-manage.md)
>* [Gestire le esclusioni di pubblico per [!DNL Google Ads] e [!DNL Microsoft Advertising]](audience-exclusions.md)
