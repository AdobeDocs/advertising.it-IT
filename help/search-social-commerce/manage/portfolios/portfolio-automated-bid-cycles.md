---
title: Cicli di offerta automatizzati per i portafogli
description: Scopri quando le offerte, le regolazioni delle offerte e i budget delle campagne possono cambiare per i portfolio ottimizzati.
feature: Search Portfolios, Search Optimization
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 893a7eac-45bd-56c2-a120-18db6d297dcc
    internal-label: Search Portfolios
  - id: ae57d55f-b168-5358-b114-c3974b1b3d77
    internal-label: Search Optimization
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
source-wordcount: '360'
ht-degree: 0%
---
# Cicli di offerta automatizzati per i portafogli

Search, Social e Commerce possono modificare le offerte e le regolazioni automatizzate delle offerte per le campagne CPC nei portfolio ottimizzati nei seguenti momenti. Tutte le ore sono nel fuso orario dell&#39;inserzionista.

## Esecuzione rettifica offerta e offerta {#bid-execution}

| Tempo di esecuzione | Portafogli applicabili | Condizioni |
| --- | --- | --- |
| 00:00 (mezzanotte) | Tutti i portfolio ottimizzati idonei | Inizia il regolare ciclo di esecuzione delle offerte giornaliere. |
| 07:00-11:00, ogni ora | Portafogli legacy a livello di parola chiave con ottimizzazione infragiornaliera abilitata | Le modifiche vengono apportate in base alle esigenze per le unità di offerta nelle campagne [!DNL Google Ads] e [!DNL Microsoft Advertising]. |
| 12:00 (mezzogiorno) | Portafogli ottimizzati idonei | Quando [!UICONTROL Automatically adjust campaign budget limits] è abilitato, le modifiche apportate al target di spesa entro le 11:30 possono richiedere modifiche al budget e alle offerte tra i normali cicli di esecuzione. Per i portfolio con ottimizzazione infragiornaliera, questo ciclo viene ignorato quando non sono necessarie modifiche alle offerte. |
| 13:00-17:00, ogni ora | Portafogli legacy a livello di parola chiave con ottimizzazione infragiornaliera abilitata | Le modifiche vengono apportate in base alle esigenze per le unità di offerta nelle campagne [!DNL Google Ads] e [!DNL Microsoft Advertising]. |

Quando le regolazioni automatiche di dispositivo, posizione o offerta di pubblico sono abilitate, le regolazioni pertinenti possono cambiare negli stessi tempi di esecuzione.

>[!NOTE]
>
>Le offerte e le regolazioni delle offerte non vengono modificate quando le tendenze sono stabili e coerenti con le previsioni o quando i cambiamenti non influirebbero sui ricavi. Inoltre, non vengono modificati quando il portfolio spende più del 20% in più a causa di offerte senza impression.

## Adeguamenti budget campagna {#budget-adjustments}

Quando [!UICONTROL Automatically adjust campaign budget limits] è abilitato, gli adeguamenti del budget della campagna iniziano alle 21:00, prima dell&#39;esecuzione regolare delle offerte. Le modifiche al target di spesa del portfolio tra cicli di esecuzione regolari possono anche richiedere adeguamenti del budget della campagna a mezzogiorno.

Per i portfolio legacy a livello di parola chiave con [!UICONTROL Enable Intraday Model And Optimize], le modifiche necessarie ai budget per [!DNL Google Ads] e [!DNL Microsoft Advertising] campagne vengono eseguite nell&#39;ora successiva, invece di attendere fino a mezzogiorno. Ad esempio, una modifica apportata alle 10:30 può determinare un adeguamento del budget alle 11:00.

I portfolio ibridi hanno un&#39;opzione [!UICONTROL Enable Intraday Pacing] separata che regola i budget delle campagne più volte al giorno. Questa non è la pianificazione legacy per l’esecuzione di un’offerta infragiornaliera. Per l&#39;applicabilità e una panoramica di entrambe le opzioni, vedi &quot;[Informazioni sui portfolio](portfolio-about.md#intraday-bidding)&quot;.

Puoi rivedere le modifiche delle offerte utilizzando &quot;[Visualizzare la cronologia delle modifiche e la cronologia delle modifiche delle offerte di un portfolio](portfolio-view-change-history.md).&quot;

>[!MORELIKETHIS]
>
>* [Informazioni sui portfolio](portfolio-about.md)
>* [Impostazioni Portfolio](portfolio-settings.md)
>* [Visualizzare la cronologia delle modifiche e la cronologia delle modifiche delle offerte di un portfolio](portfolio-view-change-history.md)
>* [Monitoraggio e gestione delle prestazioni del portfolio](portfolio-monitor-manage-performance.md)
