---
title: (Nuova interfaccia) Modificare lo stato di un portfolio
description: Scopri come modificare lo stato di un portfolio o eliminare uno o più portfolio inattivi senza aprire le impostazioni del portfolio.
feature: Search Portfolios, Search Optimization
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 893a7eac-45bd-56c2-a120-18db6d297dcc
    internal-label: Search Portfolios
  - id: ae57d55f-b168-5358-b114-c3974b1b3d77
    internal-label: Search Optimization
source-git-commit: 523beea4f9ddf150119d06c7f116fac4b4bac08b
workflow-type: tm+mt
source-wordcount: '457'
ht-degree: 0%
---
# (Nuova interfaccia) Modificare lo stato di un portfolio

*funzionalità Beta*

Puoi cambiare rapidamente lo stato di un [portfolio](/help/search-social-commerce/manage/portfolios/portfolio-about.md#portfolio-status) senza aprire le impostazioni complete del portfolio.

Per interrompere la raccolta dei dati su costi/clic/impression e ricavi per le campagne pertinenti, elimina il portfolio. L’eliminazione di un portfolio lo rende non disponibile in Search, Social e Commerce.

Tutte le modifiche allo stato del portfolio vengono registrate nella cronologia modifiche del portfolio.

>[!NOTE]
>
>È possibile modificare lo stato di più portfolio utilizzando [bulksheet portfolio](portfolio-bulksheets.md).

## Ottimizzare, attivare o disattivare un portfolio dalla visualizzazione [!UICONTROL Portfolios]

1. Nel menu principale, fare clic su **[!UICONTROL Manage]>[!UICONTROL Portfolios]**.

1. Posizionare il cursore sulla riga del portfolio e fare clic su ![Modifica](/help/search-social-commerce/assets/edit.png "Modifica") accanto a [!UICONTROL Portfolio Status].

1. Modifica lo stato:

   * Per attivare un portfolio inattivo o ottimizzato, selezionare **[!UICONTROL Active]**.

   * Per disattivare un portfolio attivo o ottimizzato, selezionare **[!UICONTROL Inactive]**.

   * Per ottimizzare (avviare) un portfolio attivo:

     1. Selezionare **[!UICONTROL Optimized]**.

     1. Nel messaggio di conferma, fare clic su **[!UICONTROL Update]**.

     1. Se vengono visualizzati messaggi di conferma aggiuntivi, segui le istruzioni per applicare la modifica.

     >[!NOTE]
     >
     >* Puoi cambiare lo stato in ottimizzato solo se il portfolio è già attivo e contiene almeno una campagna attiva con almeno un annuncio e una parola chiave/posizionamento attivi.
     >* Prima di cambiare lo stato in ottimizzato, devi implementare i tag di tracciamento della conversione nelle pagine web dell’inserzionista. Inoltre, la best practice prevede di [eseguire un&#39;analisi di base](portfolio-establish-baseline.md).
     >* Quando avvii un nuovo portfolio, assicurati che la data di inizio sia oggi o successiva.
     >* Evita di cambiare il portfolio nella prima settimana dopo l’ottimizzazione, anche se le prestazioni sono volatili.
     >* Quando Search, Social e Commerce iniziano a ottimizzare un portfolio, consentono di gestire tutto il budget futuro della campagna e (se applicabile) la modifica dell’offerta (se applicabile). Search, Social e Commerce sovrascriveranno tutte le modifiche apportate dall&#39;interno della rete di annunci.
     >* Puoi impostare temporaneamente le offerte manuali per qualsiasi campagna CPC ottimizzata nel portfolio creando e pubblicando i bulksheet delle campagne. Qualsiasi modifica dell’offerta derivante dai dati pubblicati è applicabile per un giorno. Successivamente, Search, Social e Commerce riprendono a impostare le offerte in base alla propria strategia di ottimizzazione.

## Elimina uno o più portfolio inattivi dalla visualizzazione [!UICONTROL Portfolios]

Puoi eliminare solo i portfolio inattivi. Se il portfolio è ottimizzato o attivo, devi prima modificarne lo stato su inattivo prima di poter scegliere di eliminarlo.

1. Nel menu principale, fare clic su **[!UICONTROL Manage]>[!UICONTROL Portfolios]**.

1. Effettuare una delle seguenti operazioni:

   * Per eliminare un singolo portfolio inattivo:

     1. Posizionare il cursore sulla riga del portfolio e fare clic su **[!UICONTROL ...]>[!UICONTROL Delete]**.

     1. Nel messaggio di conferma, fare clic su **[!UICONTROL Confirm]**.

   * Per eliminare uno o più portfolio inattivi:

     1. Select la casella di controllo accanto a ogni portfolio inattivo che si desidera eliminare.

     1. Nella barra degli strumenti Azioni in blocco, fare clic su ![Elimina](/help/search-social-commerce/assets/delete-new.png "Elimina").

     1. Nel messaggio di conferma, fare clic su **[!UICONTROL Confirm]**.

>[!MORELIKETHIS]
>
>* [Crea un portfolio](portfolio-create.md)
>* [(Nuova interfaccia) Modifica un portfolio](portfolio-edit.md)
>* [Informazioni sui portfolio](portfolio-about.md)
