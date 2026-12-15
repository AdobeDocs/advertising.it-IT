---
title: Utilizzo di [!UICONTROL Spend Planner]
description: Scopri come generare, scaricare e applicare i consigli sul budget del portfolio per massimizzare la distribuzione della spesa nei portfolio.
feature: Search Optimization, Search Portfolios
exl-id: 966b8968-68b6-4385-9efb-e639a6729362
TQID: 'https://experienceleague.adobe.com/8BAQij06MRhxYoCoFNjhHsgC4o38lQnj9vpmTzYyqGg'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ae57d55f-b168-5358-b114-c3974b1b3d77
    internal-label: Search Optimization
  - id: 893a7eac-45bd-56c2-a120-18db6d297dcc
    internal-label: Search Portfolios
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 523beea4f9ddf150119d06c7f116fac4b4bac08b
workflow-type: tm+mt
source-wordcount: '1020'
ht-degree: 0%
---
# Utilizzo di [!UICONTROL Spend Planner]

[!UICONTROL Spend Planner] (denominato &quot;[!UICONTROL Spend Recommendation Tool]&quot; nell&#39;interfaccia utente legacy) identifica la distribuzione ottimale della spesa tra i portfolio ottimizzati e attivi con lo stesso obiettivo e la stessa valuta in modo da massimizzare i ricavi o gli obiettivi target per il set di portfolio.

Quando visualizzi un rapporto sui consigli di spesa per i portfolio con budget giornalieri, puoi convertire i budget per qualsiasi portfolio nei budget consigliati.

## Dati nel report [!UICONTROL Spend Planner]

Per i portfolio con l&#39;obiettivo [!UICONTROL Maximize Clicks], il report include i consigli di spesa e le proiezioni di clic. Per tutti gli altri obiettivi, la relazione include raccomandazioni di spesa e proiezioni sulle entrate.

I rapporti sui consigli di spesa includono i seguenti dati:

* Un grafico a linee a dispersione mostra i ricavi o i clic massimi previsti che possono essere raggiunti con un determinato costo totale per il portfolio impostato quando i singoli obiettivi di spesa sono impostati in modo ottimale. È incluso il costo previsto per ogni punto di ricavo o di clic.

* Due grafici ad anello che mostrano la spesa e i ricavi previsti o la distribuzione dei clic per portfolio per 1\) gli obiettivi di spesa correnti e 2\) gli obiettivi di spesa proposti.

* Un grafico a barre per ciascuno dei portfolio, che mostra la distribuzione consigliata della spesa giornaliera (costo) e dei ricavi previsti oppure la distribuzione dei clic quando si mantiene l&#39;obiettivo di spesa giornaliera totale corrente per tutti i portfolio selezionati o per un obiettivo di spesa totale proposto. Facoltativamente, puoi applicare gli obiettivi di spesa consigliati ai portfolio selezionati, che influiscono sulle offerte nel [ciclo di esecuzione dell&#39;offerta successiva](/help/search-social-commerce/manage/portfolios/portfolio-automated-bid-cycles.md).

## Azioni disponibili

* Genera un report [!UICONTROL Spend Planner] dalla [nuova interfaccia](#spend-recommendations-generate) o [interfaccia legacy](#spend-recommendations-generate-legacy)

* [Applica i consigli di spesa](#spend-recommendations-apply) ai portfolio corrispondenti.

* [Aprire o salvare i dati del rapporto sui consigli di spesa in un file](#spend-recommendations-download)

## (Nuova interfaccia) Genera un report [!UICONTROL Spend Planner] {#spend-recommendations-generate}

1. Nel menu principale, fare clic su **[!UICONTROL Plan]>[!UICONTROL Spend Planner]**.

1. Visualizza i dati utilizzando i budget correnti combinati per i portfolio selezionati:

   1. Fare clic su **[!UICONTROL Select Objective]**.

   1. Select l&#39;obiettivo del portfolio.

   1. Select la valuta.

   1. (Facoltativo) Select una strategia di spesa del portfolio per filtrare ulteriormente l’elenco dei portfolio.

   1. Select la casella di controllo accanto a ciascun portfolio da includere.

      Sono elencati solo i portfolio ottimizzati e attivi con i parametri selezionati.

   1. Fare clic su **[!UICONTROL Update]**.

   1. (Facoltativo) Per visualizzare i costi e i ricavi per qualsiasi punto del grafico, posizionare il cursore sul punto.

1. (Facoltativo) Per scaricare l&#39;allocazione proposta e i ricavi previsti per portfolio, fai clic su ![Scarica](/help/search-social-commerce/assets/download-spend-recommendation.png "Scarica") accanto a [!UICONTROL Portfolio Allocation] nella colonna di destra.

   Apri o salva il file in base alla normale procedura del browser. Per ulteriori informazioni, vedere la Guida in linea del browser.

1. (Facoltativo) Per visualizzare la spesa giornaliera consigliata e i ricavi previsti per ciascuno dei portfolio utilizzando un target di spesa totale diverso, immettere un target di spesa totale giornaliera proposto per tutti i portfolio nel campo [!UICONTROL Total Spend Target]. Quindi premere il tasto **Invio**.

   Lo strumento di raccomandazione della spesa utilizza dati provenienti da simulazioni settimanali, pertanto la spesa totale consigliata corrisponde maggiormente al target di spesa proposto con il mix di spesa ideale.

## (Interfaccia precedente) Genera un report [!UICONTROL Spend Recommendation] dalla visualizzazione [!UICONTROL Optimization] > [!UICONTROL Spend Recommendation] {#spend-recommendations-generate-legacy}

1. Nel menu principale, fare clic su **[!UICONTROL Search, Social, & Commerce]> [!UICONTROL Optimization] >[!UICONTROL Spend Recommendation]**.

1. Visualizza i dati utilizzando i budget correnti combinati per i portfolio selezionati:

   1. Select l&#39;obiettivo del portfolio.

   1. Select la valuta.

   1. (Facoltativo) Select una strategia di spesa del portfolio per filtrare ulteriormente l’elenco dei portfolio.

   1. Select la casella di controllo accanto a ciascun portfolio da includere. Per selezionare tutti i portfolio, selezionare la casella di controllo accanto a [!UICONTROL Portfolios].

      Sono elencati solo i portfolio ottimizzati e attivi con i parametri selezionati.

   1. Fare clic su **[!UICONTROL Update]**.

   1. (Facoltativo) Per visualizzare i costi e i ricavi per qualsiasi punto del grafico, posizionare il cursore sul punto.

1. (Facoltativo) Per visualizzare la spesa giornaliera consigliata e i ricavi previsti per ciascuno dei portfolio utilizzando un nuovo target di spesa totale, immettere un target di spesa giornaliera totale proposto per tutti i portfolio nel campo [!UICONTROL Total Spend Target]. Quindi premere il tasto **Invio**.

   Lo strumento di raccomandazione della spesa utilizza dati provenienti da simulazioni settimanali, pertanto la spesa totale consigliata corrisponde maggiormente al target di spesa proposto con il mix di spesa ideale.

## (Nuova interfaccia) Applicare i consigli di spesa {#spend-recommendations-apply}

*Portfolio con solo budget giornalieri*

>[!NOTE]
>
>* Se le modifiche applicate aumentano o riducono l’obiettivo di spesa di qualsiasi portfolio di oltre il 20%, devi approvare la modifica.
>* Quando l’obiettivo di spesa per un portfolio cambia di oltre il 20%, Search, Social e Commerce impiegano fino a 3-4 giorni per adeguare i propri modelli e raggiungere il nuovo obiettivo.

1. [Genera un report di consigli di spesa](#spend-recommendations-generate) per uno o più portfolio con budget giornalieri.

1. Select: la casella di controllo accanto a ciascun portfolio per il quale desideri applicare l’obiettivo di spesa consigliato. Per selezionare tutti i portfolio, selezionare la casella di controllo accanto a **[!UICONTROL Select All Recommendations]**.

1. Fare clic su **[!UICONTROL Apply Selected Recommendations]**.

1. (Se uno qualsiasi dei budget cambierà di oltre il 20%) Nel messaggio di conferma, fai clic su **[!UICONTROL Confirm]** per approvare le modifiche.

## (Interfaccia precedente) Applicazione dei consigli di spesa {#spend-recommendations-apply-legacy}

*Portfolio con solo budget giornalieri*

>[!NOTE]
>
>* Se le modifiche applicate aumentano o riducono l’obiettivo di spesa di qualsiasi portfolio di oltre il 20%, devi approvare la modifica.
>* Quando l’obiettivo di spesa per un portfolio cambia di oltre il 20%, Search, Social e Commerce impiegano fino a 3-4 giorni per adeguare i propri modelli e raggiungere il nuovo obiettivo.

1. [Genera un report di consigli di spesa](#spend-recommendations-generate-legacy) per uno o più portfolio con budget giornalieri.

1. Select: la casella di controllo accanto a ciascun portfolio per il quale desideri applicare l’obiettivo di spesa consigliato. Per selezionare tutti i portfolio, selezionare la casella di controllo accanto a **[!UICONTROL Select All Recommendations]**.

1. Fare clic su **[!UICONTROL Apply Selected Recommendations]**.

1. (Se uno qualsiasi dei budget cambierà di oltre il 20%) Nel messaggio di conferma, fai clic su **[!UICONTROL Yes]** per approvare le modifiche.

## (Nuova interfaccia) Aprire o salvare i dati come file di cartella di lavoro [!DNL Microsoft Excel] {#spend-recommendations-download}

Puoi aprire o salvare i dati da a) il grafico a linee che mostra i punti di costo e i ricavi previsti per ciascun costo e b) i grafici ad anello del mix multimediale corrente e proposto. [Sembra essere identico al report Allocazione Portfolio. Quali dovrebbero essere le differenze?]

1. [Genera un report di consigli di spesa](#spend-recommendations-generate) per i portfolio selezionati.

1. Sopra il report, fai clic su ![Scarica](/help/search-social-commerce/assets/download-spend-recommendation.png "Scarica").

   Apri o salva il file in base alla normale procedura del browser. Per ulteriori informazioni, vedere la Guida in linea del browser.

## (Interfaccia precedente) Aprire o salvare i dati come file di cartella di lavoro [!DNL Microsoft Excel] {#spend-recommendations-download-legacy}

1. Genera un rapporto di consigli di spesa per i portfolio selezionati.

1. Nell&#39;angolo superiore destro del report fare clic su ![Scarica](/help/search-social-commerce/assets/download-spend-recommendation.png "Scarica").

   Apri o salva il file in base alla normale procedura del browser. Per ulteriori informazioni, vedere la Guida in linea del browser.
