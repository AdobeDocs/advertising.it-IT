---
title: Domande frequenti sui rapporti personalizzati
description: Ulteriori informazioni sui rapporti personalizzati, inclusi i rapporti sulla famiglia e i rapporti di analisi del percorso di conversione.
exl-id: 3ffd178e-de41-4663-b85f-bd8ce3eb0dad
TQID: https://experienceleague.adobe.com/3AN4vKu3BF-c4jwMusI402Z7lTLY0Nf30uwLZWBUE1E
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 1a2f941788dd063406ba3e8d02a995be21b319b4
workflow-type: tm+mt
source-wordcount: '1443'
ht-degree: 0%
---
# Domande frequenti sui rapporti personalizzati

## [!DNL Google Sheets] destinazioni connesse a [!DNL Google Data Studio]

### DSP si connette direttamente a [!DNL Google Data Studio]?

No. DSP distribuisce dati di report personalizzati a [!DNL Google Sheets] utilizzando una destinazione [!DNL Google Sheets]. È possibile connettere il foglio di calcolo a [!DNL Google Data Studio] utilizzando il connettore nativo [!DNL Google Sheets]. Vedi &quot;[Utilizzare dati report personalizzati in Google Data Studio](report-google-data-studio.md).&quot;

### Un nuovo rapporto DSP aggiorna immediatamente la dashboard?

La consegna dei report DSP e l&#39;aggiornamento dei dati [!DNL Google Data Studio] sono separati. Controllare i dati più recenti nel foglio di calcolo e le impostazioni di aggiornamento dell&#39;origine dati in [!DNL Google Data Studio].

### Posso arricchire i dati del rapporto con dati provenienti da altre origini?

Sì. Utilizza un foglio di lavoro dedicato per la consegna DSP e mantieni i dati e le formule di arricchimento in fogli di lavoro separati. Non configurare rapporti diversi per scrivere nello stesso foglio di lavoro di consegna.

## Rapporti sulla conversione

### Differenze tra il report [!UICONTROL Conversion] e il report [!UICONTROL DSP Self-Attributed Conversions]

Entrambi i rapporti utilizzano le stesse dimensioni, metriche e modelli di attribuzione, inclusi i raggruppamenti di click-through e view-through.

Nella maggior parte dei rapporti, incluso il rapporto [!UICONTROL Conversion], una conversione viene attribuita all&#39;ultimo clic prima della conversione. Quando un cliente vede un annuncio di DSP e successivamente fa clic su un annuncio di ricerca prima della conversione, quell’esposizione a DSP spesso non viene visualizzata nei numeri di conversione.

Il report [!UICONTROL DSP Self-Attributed Conversions], tuttavia, riconnette le conversioni alle impression e ai clic di DSP che le hanno precedute in modo da comprendere il contributo più ampio di DSP al percorso. Considera questo report come una visualizzazione complementare del contributo di DSP, non come una correzione al report [!UICONTROL Conversion]. È molto utile per gli inserzionisti che utilizzano sia Advertising DSP che Advertising Search, Social e Commerce.

Poiché i due rapporti utilizzano metodi diversi per collegare le conversioni agli annunci, i totali delle metriche non corrisponderanno. Questo è previsto, non una discrepanza.

## Rapporti sulla famiglia

### Il report [!UICONTROL Household Reach & Frequency]

#### Quali sono le differenze tra i report [!UICONTROL Household Reach & Frequency] e gli altri report personalizzati?

Il report [!UICONTROL Household Reach & Frequency] misura portata, impression e frequenza tra varie dimensioni a livello di famiglia in base all&#39;indirizzo IP. Gli altri rapporti personalizzati vengono generati a livello di dispositivo o cookie.

Ad esempio, anche se un’impression viene trasmessa a tre dispositivi all’interno di una famiglia, la metrica Raggiunto in famiglia univoca è pari a uno.

##### Dimensioni supportate

Il report [!UICONTROL Household Reach & Frequency] supporta le [dimensioni seguenti](/help/dsp/reports/report-columns.md): &quot;[!UICONTROL Campaign],&quot; &quot;[!UICONTROL Package],&quot; &quot;[!UICONTROL Placement],&quot; &quot;[!UICONTROL Site/Apps]&quot; (che non fornisce l&#39;accesso alle metriche di sovrapposizione), &quot;[!UICONTROL Media Type],&quot; &quot;[!UICONTROL Feed Type],&quot; &quot;[!UICONTROL Device],&quot; &quot;[!UICONTROL Publisher],&quot; &quot;[!UICONTROL Audience],&quot; &quot;[!UICONTROL Creative Length]&quot; e il posizionamento creato dall&#39;utente &quot;[!UICONTROL Tags].&quot; |

##### Metriche supportate

Le [metriche disponibili](/help/dsp/reports/report-columns.md) includono:

* Metriche di sovrapposizione: [!UICONTROL Frequency Overlap], [!UICONTROL Measurable Impressions (Overlap)] e [!UICONTROL Unique Household (Overlap)].

  Le metriche di sovrapposizione sono i valori che si verificano solo per la dimensione o la combinazione di dimensioni segnalata e non per altre dimensioni. <!-- For example, it might show the ?? -->

* Metriche non di sovrapposizione: [!UICONTROL Frequency], [!UICONTROL Incremental Household Reached], [!UICONTROL % Incremental Household Reached], [!UICONTROL Impressions], [!UICONTROL Measurable Impressions] e [!UICONTROL Unique Household Reached]

Le metriche di conversione e gli obiettivi personalizzati non sono supportati.

#### Qual è la differenza tra le metriche di sovrapposizione e non di sovrapposizione?

La figura seguente mostra tre metriche (Famiglia univoca raggiunta, Famiglia incrementale raggiunta e Famiglia incrementale (Sovrapposizione)) per tre campagne (A, B e C).

![Illustrazione delle metriche di sovrapposizione famiglia](/help/dsp/assets/household-overlap-metrics-illustration.png "Illustrazione delle metriche di sovrapposizione famiglia")

* Famiglia univoca raggiunta (totale) fornisce la famiglia univoca raggiunta da ciascuna campagna o l’area totale di ciascun cerchio. Nella figura, Famiglia univoca raggiunta da A = Famiglia incrementale raggiunta da A + (A+B) + (A+C) + (A+B+C)

* La famiglia incrementale raggiunta è la famiglia unica raggiunta solo da una campagna. Nella figura, la famiglia incrementale raggiunta da A, B, C è la famiglia incrementale raggiunta rispettivamente da A, B, C.

* Famiglia incrementale (sovrapposizione) è la famiglia univoca raggiunta dalla campagna o dalla combinazione di campagne. Nella figura, la famiglia incrementale raggiunta da A, C è A+C.

#### Flusso di lavoro

Segui i normali passaggi per [creare un rapporto personalizzato](report-create.md).

Il report [!UICONTROL Household Reach & Frequency] può includere una sola dimensione. Può anche includere a) metriche di sovrapposizione per qualsiasi dimensione ad eccezione di Sito/App o b) metriche non di sovrapposizione, ma non entrambe.

#### Quali sono alcune limitazioni del report [!UICONTROL Household Reach & Frequency]?

Report con intersezioni di output di metriche di sovrapposizione fino a tre valori. Ad esempio, se utilizzi la metrica [!UICONTROL Unique Household (Overlap)] per 10 posizionamenti, puoi vedere le famiglie univoche raggiunte dai posizionamenti individuali, le famiglie comuni raggiunte da una combinazione di due posizionamenti qualsiasi e le famiglie comuni raggiunte da combinazioni di tre posizionamenti qualsiasi. Non si possono vedere famiglie comuni raggiunte da quattro o più posizionamenti.

Per dimensioni diverse da campagna, pacchetto o posizionamento, il rapporto supporta fino a 10 valori in ogni dimensione. Ad esempio, per generare un report [!UICONTROL Unique Household Reached] per la dimensione [!UICONTROL Audience], il numero di tipi di pubblico univoci deve essere minore o uguale a 10. Se includi più di 10 tipi di pubblico univoci, viene generato un rapporto vuoto.

#### Perché la frequenza e i valori univoci di portata sono diversi tra i miei rapporti [!UICONTROL Custom] e il rapporto [!UICONTROL Household Reach & Frequency]?

Queste metriche nei report [!UICONTROL Household] vengono calcolate utilizzando il conteggio effettivo degli indirizzi IP, mentre le metriche nel report [!UICONTROL Custom] utilizzano i numeri stimati calcolati utilizzando i modelli. Tuttavia, la discrepanza dovrebbe essere inferiore al 10%.

#### Come si configura il report per la dimensione [!UICONTROL Placement Tags]?

Per creare i tag per il posizionamento, [aprire le impostazioni di posizionamento](/help/dsp/campaign-management/placements/placement-edit.md) e immettere i valori nel campo [[!UICONTROL Placement Tags]](/help/dsp/campaign-management/placements/placement-settings.md).

Quando un posizionamento include più tag, il rapporto considera l’intera stringa come un unico tag. Il rapporto include una riga per ogni stringa univoca.

### Il report [!UICONTROL Household Conversions]

#### Quali metodi di attribuzione sono supportati nel report [!UICONTROL Household Conversions]?

Sono supportati due tipi di metodi di attribuzione:

* [!UICONTROL Unique]: conta il numero di volte in cui un valore di dimensione (ad esempio un dispositivo o un posizionamento) si trovava nel percorso di conversione.

* [!UICONTROL Multi-Touch Attribution (MTA)]: distribuisce il credito di ogni conversione in base alla frequenza di occorrenza del valore di dimensione (ad esempio un dispositivo o un posizionamento) nel percorso di conversione. Ad esempio, se il totale delle impression prima della conversione era 10, con 8 su CTV e 2 su Mobile, l&#39;80% del credito (0,8) viene assegnato agli schermi CTV e 0,2 a Mobile.

#### In che modo i rapporti sulle conversioni domestiche differiscono dai rapporti view-through CTV in Adobe Analytics?

* In [!DNL Analytics], il report [!DNL CTV View-Through Conversion] mostra il numero di conversioni per le quali un&#39;impression CTV è stato l&#39;ultimo punto di contatto prima della conversione. Al contrario, il report DSP [!UICONTROL Household Conversions] mostra il numero di famiglie univoche che sono state esposte a un&#39;impression CTV in qualsiasi punto all&#39;interno dell&#39;intervallo di lookback definito prima della conversione.

* In [!DNL Analytics], la logica di attribuzione assegna le conversioni esclusivamente all&#39;ultimo punto di contatto da Adobe Advertising. Il report DSP [!UICONTROL Household Conversions] supporta invece altri modelli di attribuzione, *[!UICONTROL Unique]* e *[!UICONTROL Multi-Touch Attribution (MTA)]*.

* I dati del report [!DNL Analytics] sono particolarmente utili da analizzare in base ai canali di marketing, alle metriche di coinvolgimento del sito e così via. Il report DSP [!UICONTROL Household Conversions] offre informazioni più granulari consentendo la suddivisione dei dati di conversione in base a varie dimensioni, ad esempio tipo di supporto e autore.

### [!UICONTROL Household Reach & Frequency] e [!UICONTROL Household Conversions] report rispetto ai dati di [!DNL Advanced Measurement Services]

Per rapporti avanzati su portata e frequenza o conversioni basate su famiglia, il [[!DNL Strategic Advertising Consulting] team](/help/dsp/introduction/advanced-measurement-services.md) può fornire rapporti altamente personalizzabili insieme a consigli strategici olistici. Per ulteriori informazioni su [!DNL Advanced Measurement Services], contatta il team del tuo account Adobe.

#### Se utilizzo già [!DNL Advanced Measurement Services], perché dovrei usare i report [!UICONTROL Household Reach & Frequency] e [!UICONTROL Household Conversions]?

I report [!UICONTROL Household Reach & Frequency] e [!UICONTROL Household Conversions] consentono ai client di richiamare autonomamente in tempo reale le metriche relative alla portata, alla frequenza e alla conversione a livello di famiglia.

#### Posso utilizzare sia i report [!UICONTROL Household Reach & Frequency] che [!UICONTROL Household Conversions] e [!DNL Advanced Measurement Services]?

Il caso d&#39;uso ideale consiste nell&#39;utilizzare insieme il report [!UICONTROL Household] e i servizi di reporting e consulenza [!DNL Advanced Measurement Services]. Considera il rapporto [!UICONTROL Household] come transazionale, concepito per informare le ottimizzazioni quotidiane, e [!DNL Advanced Measurement Services] come più strategico, concepito per informare gli apprendimenti olistici e i tentativi legati agli obiettivi di business generali.

## Rapporti di analisi del percorso di conversione

### Come si confronta il report [!UICONTROL Path to Conversion] con i report creati da [!DNL Advanced Measurement Services] e Adobe Analytics Analysis Workspace?

| | Report [!UICONTROL Path to Conversion] | Effetto alone servizi di misurazione avanzati sui report di ricerca | Rapporti in Analysis Workspace |
| --- | --- | --- |---|
| Valore per il cliente | Genera un rapporto personalizzato self-service per capire quali percorsi del percorso di annunci hanno portato a più conversioni per aumentare l’ottimizzazione | Comprendere l&#39;influenza delle tattiche di TV collegata (CTV) sui clic di ricerca | Comprendi l’influenza del tuo investimento olistico in Adobe Advertising, insieme ad altri canali di marketing, sui clic di ricerca |
| Livello familiare | Sì | Sì | No |
| CTV è supportato? | Sì | Sì | Sì |
| Metodologia di attribuzione | L’ultimo evento di contatto (impression o clic) deve trovarsi nella finestra del lookbook. | Univoci | Ultimo contatto |
| | Per il percorso di conversione vengono considerati i punti di interazione che precedono di oltre 30 giorni l’evento di ultimo contatto. | (Il CTV riceve credito, indipendentemente da dove si verifica l&#39;esposizione al CTV nel percorso del clic dell&#39;utente) | (CTV ottiene credito se l&#39;impression è l&#39;ultimo evento nell&#39;intervallo di lookback E non c&#39;è alcun click a pagamento da altri formati prima o dopo l&#39;esposizione CTV) |
| Livello di reporting | Granulare | Granulare | Ampia |
| | (Tipo di canale, Creative/Ad, Parola chiave, Percorsi, Lunghezza, Tempo di conversione) | (CTV Tactic, app CTV/editore) | (Adobe Advertising e altri canali di marketing) |
| Canali di marketing | DSP + Cerca (da Ricerca, Social e Commerce) | DSP + Cerca (da Ricerca, Social e Commerce) | Canali di marketing non tracciati dall’ID EF di click-through di Adobe Advertising (ad esempio, Ricerca organica, Social organico, E-mail e Affiliate) |
| Metriche di conversione supportate | Metriche tracciate utilizzando il pixel dell’evento di Adobe Advertising (AMO ID) e il tracciamento di Adobe Analytics | Clic (nessuna conversione) | Metriche tracciate con il tracciamento di Adobe Analytics |

Per ulteriori informazioni sull&#39;effetto Halo di Advanced Measurement Services sui report di ricerca, vedere &quot;[Soluzioni di misurazione avanzate](/help/dsp/introduction/advanced-measurement-services.md).&quot;

>[!MORELIKETHIS]
>
>* [Informazioni sui report personalizzati](/help/dsp/reports/report-about.md)
>* [Crea un report personalizzato](/help/dsp/reports/report-create.md)
>* [Modifica un report personalizzato](/help/dsp/reports/report-edit.md)
>* [Impostazioni report personalizzati](/help/dsp/reports/report-settings.md)
>* [Colonne report disponibili](/help/dsp/reports/report-columns.md)
