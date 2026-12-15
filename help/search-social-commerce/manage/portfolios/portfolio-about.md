---
title: (Nuova interfaccia) Informazioni sui portfolio
description: Scopri in che modo i portfolio utilizzano gli obiettivi, i modelli di previsione e la gestione della spesa per ottimizzare le prestazioni delle campagne.
feature: Search Portfolios, Search Optimization
exl-id: 8d023c22-a1dd-4608-8c72-0a61f055e7e5
TQID: 'https://experienceleague.adobe.com/w-NpuD1q3atytkO8AL-ekUWzwhX3NHH-byW9ZIY7WdU'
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
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: ebef6e6f-6552-40b6-b842-0c5256698a4e
    internal-label: Predictive modeling
source-git-commit: 18a22fe3c29c3c318a18956dab68dd26514cf0e8
workflow-type: tm+mt
source-wordcount: '2873'
ht-degree: 0%
---
# (Nuova interfaccia) Informazioni sui portfolio

*funzionalità Beta*

Un portfolio è un insieme di campagne pubblicitarie o set di annunci, comprese le parole chiave e gli annunci associati, che Search, Social e Commerce gestiscono collettivamente per raggiungere un singolo obiettivo di business. Tutte le campagne in un portfolio utilizzano la stessa valuta.

Alcuni ruoli utente possono creare e configurare i portfolio. A seconda del tipo di portfolio, le impostazioni del portfolio possono includere l’obiettivo del portfolio, le campagne assegnate, la strategia di spesa, eventuali vincoli di offerta a livello di portfolio e i parametri di modellazione e ottimizzazione. Quando sei pronto a Search, Social e Commerce per iniziare l’ottimizzazione di un portfolio, modifica lo stato su &quot;ottimizzato&quot;.

Facoltativamente, puoi raggruppare i portfolio in [gruppi di portfolio](portfolio-group-manage.md) per visualizzare dati compositi per l&#39;intero gruppo.

Per una panoramica della configurazione e della gestione continua, vedere &quot;[Panoramica sull&#39;avvio e la gestione dei portfolio](portfolio-launch-manage.md)&quot;. Per informazioni sulla valutazione dei risultati e sull&#39;adeguamento delle strategie, vedere &quot;[Monitoraggio e gestione delle prestazioni del portfolio](portfolio-monitor-manage-performance.md)&quot;.

## Funzionamento dei portfolio {#how-portfolios-work}

### L&#39;approccio della teoria del portafoglio {#portfolio-theory}

Analogamente a un portafoglio di investimenti, un portafoglio pubblicitario combina attività con caratteristiche di prestazione diverse. La teoria di Portfolio utilizza modelli matematici per massimizzare il rendimento complessivo ponderando il rischio e il rendimento di ogni risorsa. Search, Social e Commerce applicano questo approccio utilizzando modelli basati sull’intelligenza artificiale per valutare la combinazione di offerte, budget e obiettivi di strategia di offerta tra le campagne e le relative unità di offerta.

A differenza degli approcci basati su regole che valutano le singole [unità di offerta](/help/search-social-commerce/glossary.md#a-b) in modo indipendente, un approccio di portfolio considera in che modo ogni unità di offerta influisce sulle prestazioni dell&#39;intero portfolio.

Poiché le campagne e le unità di offerta possono spendere importi diversi o ottenere rendimenti diversi, una singola unità di offerta non deve soddisfare da sola l’obiettivo del portfolio. Ad esempio, una parola chiave può avere un costo per transazione più elevato dell’obiettivo di portafoglio se il suo contributo, insieme alle altre unità di offerta, aiuta il portafoglio a ottenere un rendimento complessivo più elevato, raggiungendo nel contempo l’obiettivo a livello di portafoglio.

### Obiettivi Portfolio {#portfolio-objectives}

L’obiettivo specifica le metriche di conversione da tracciare e ottimizzare e i relativi pesi. Search, Social e Commerce utilizzano queste metriche per generare modelli di clic e di ricavo e per valutare le prestazioni utilizzando le conversioni ponderate totali, denominate *valore obiettivo* del portfolio.

Ad esempio, una rivista online potrebbe valutare gli abbonamenti online di base a 20 USD, gli abbonamenti online premium a 40 USD e gli abbonamenti per la stampa a 30 USD. I pesi rispettivamente di 1, 2 e 1,5 rappresentano tali valori relativi.

L’obiettivo e la strategia di spesa funzionano insieme: l’obiettivo definisce cosa massimizzare e la strategia di spesa definisce il budget o l’obiettivo di prestazione, ad esempio un budget mensile o un obiettivo di ROI. La strategia di offerta della campagna determina i tipi di obiettivi e i pesi supportati. È possibile utilizzare lo stesso obiettivo per più portafogli, ciascuno con la propria strategia di spesa.

Per ulteriori informazioni, vedere &quot;[Informazioni sugli obiettivi](/help/search-social-commerce/goals/objectives/objective-about.md).&quot;

### Associazione dei clic alle conversioni {#clicks-to-conversions}

Search, Social e Commerce utilizzano i dati di clic e conversione per modellare le prestazioni e ottimizzare le offerte del portfolio, il budget delle campagne e i target delle strategie di offerta, in base al tipo di portfolio e alle strategie di offerta delle campagne. Un tracciamento accurato e dati di conversione completi sono essenziali per questi modelli.

Per le opzioni di tracciamento, consulta &quot;[Informazioni sul tracciamento per Search, Social e Commerce](/help/search-social-commerce/tracking/tracking-about.md).&quot; Per i dati di conversione e attribuzione forniti tramite integrazioni, vedere &quot;[Panoramica di [!DNL Analytics for Advertising]](/help/integrations/analytics/overview.md)&quot; e &quot;[Panoramica dell&#39;integrazione tra Adobe Advertising e [!DNL Adobe Customer Journey Analytics]](/help/integrations/customer-journey-analytics/overview.md).&quot;

## Livelli di ottimizzazione e supporto per le strategie di offerta {#optimization-by-bid-strategy}

Il livello di ottimizzazione determina il modo in cui Search, Social e Commerce gestiscono il portfolio. La strategia di offerta della campagna o del gruppo di annunci determina le azioni eseguite da Ricerca, Social e Commerce e dal network di annunci.

### Livelli di ottimizzazione {#portfolio-types}

* *Ottimizzazione a livello di campagna:* Search, Social e Commerce ottimizzano i budget delle campagne e i target CPA (Cost per Acquisition) o ROAS (Return on ad spend) supportati a livello di campagna, nonché le offerte per le campagne CPC.

* *Ottimizzazione a livello di gruppo di annunci:* Search, Social e Commerce ottimizzano le destinazioni CPA o ROAS supportate a livello di gruppo di annunci. I budget delle campagne sono ancora gestiti a livello di campagna e le offerte possono essere ottimizzate per le campagne CPC.

* *Ottimizzazione a livello di parola chiave:* Ricerca, Social e Commerce ottimizza le offerte e i budget per le campagne a livello di parola chiave. Questo è il livello di ottimizzazione legacy.

L’ottimizzazione a livello di campagna e di gruppo di annunci combina i modelli Search, Social e Commerce con le tecnologie di offerta delle reti di annunci. Per le campagne di offerte intelligenti, la rete di annunci controlla le offerte al momento dell’asta utilizzando segnali come il termine di ricerca, la lingua e il sistema operativo.

L’ottimizzazione a livello di campagna o di gruppo di annunci è consigliata anche quando il portfolio contiene solo campagne CPC. Per informazioni e considerazioni sulla configurazione durante la modifica del livello di ottimizzazione, vedere &quot;[Impostazioni Portfolio](portfolio-settings.md)&quot;.

### Quando considerare l’ottimizzazione a livello di campagna o di gruppo di annunci {#when-to-use}

Considera questi livelli di ottimizzazione quando:

* Le prestazioni di un portfolio si sono plateizzate o sono diminuite.

* Vuoi testare le offerte intelligenti utilizzando i familiari controlli di Ricerca, Social e Commerce.

* Desideri utilizzare le offerte intelligenti con automazione e supervisione di terze parti.

* L’account contiene molte parole chiave di corrispondenza generiche.

### Supporto tramite strategia di offerta {#bid-strategy-support}

Nella tabella seguente sono elencate le azioni supportate per ogni campagna o strategia di offerta per gruppo di annunci. La colonna dell’unità di offerta identifica il livello di ottimizzazione supportato dalla rete di annunci. I portfolio con ottimizzazione a livello di campagna e di gruppo di annunci possono ottimizzare le offerte di parole chiave per le campagne CPC, pertanto il livello di ottimizzazione del portfolio e l’unità di offerta di una singola campagna non sono necessariamente gli stessi.

Per le campagne con offerte CPC manuali, Search, Social e Commerce possono ottimizzare direttamente le offerte. Per le campagne con offerte automatizzate, la rete di annunci controlla le offerte finali, mentre Search, Social e Commerce possono ottimizzare i budget delle campagne supportate e i target delle strategie di offerta.

>[!NOTE]
>
>Le offerte &quot;intelligenti&quot; e &quot;offerte automatizzate&quot; sono spesso utilizzate in modo intercambiabile, ma non sono la stessa cosa. Le offerte intelligenti si riferiscono solo a [!DNL Google Ads] e [!DNL Microsoft Advertising] strategie di offerte automatizzate che utilizzano le offerte al momento dell&#39;asta, il che significa che la rete di annunci ottimizza per le conversioni o i valori di conversione al momento di ogni asta.

<!-- Add "Frequency of Bidding (or other actions, like adjusting campaign budget or bid adjustment values?) -->

| Strategia d&#39;offerta | Offerta intelligente? | Offerta A Livello Di Parola Chiave/Gruppo Di Prodotti? | Livello di supporto | Tipo di obiettivo | Unità di offerta | Cosa imposta Adobe? | Cosa imposta la rete di annunci? |
|---|---|---|---|---|---|---|---|
| CPC manuale (opzione solo [!DNL Google Ads]) | — | Sì | Crea, Modifica, Ottimizza | Obiettivo singolo o multiproprietà con qualsiasi valore di peso | Parola chiave + Tipo di corrispondenza + Campagna | Offerta parola chiave, budget campagna, valori di regolazione offerta | n/d |
| ECPC (Enhanced CPC) | Sì | Sì | Crea, Modifica, Ottimizza | Obiettivo singolo o multiproprietà con qualsiasi valore di peso | Parola chiave + Tipo di corrispondenza + Campagna | Offerta parola chiave, budget campagna | Regola le offerte in tempo reale |
| Ingrandisci clic[^1] | — | — | Crea, Modifica, Ottimizza | Nessuno; ottimizza solo verso i clic | Campagna | Budget della campagna | Regola le offerte in tempo reale per massimizzare i clic nel budget |
| Massimizza conversioni<br>(con o senza TCPA) | Sì | — | Crea, Modifica, Ottimizza | Finalità a proprietà singola con un fattore di ponderazione di 1 | Campagna o gruppo di annunci ([!DNL Google Ads])<br>Solo campagna ([!DNL Microsoft Advertising]) | Budget campagna, CPA destinazione se impostato<br>TCPA può essere una strategia di offerta autonoma in [!DNL Microsoft Advertising]) | Regola le offerte in tempo reale per massimizzare gli ordini e i lead all&#39;interno del budget, raggiungendo un obiettivo CPA quando il target è impostato |
| Massimizza valore conversione<br>(con o senza TROAS) | Sì | — | Crea, Modifica, Ottimizza | Obiettivo multiproprietà con qualsiasi valore di peso o obiettivo a proprietà singola con un valore di peso maggiore di 1 (per rappresentare un valore monetario) | Campagna o gruppo di annunci ([!DNL Google Ads])<br>Solo campagna ([!DNL Microsoft Advertising]) | Budget della campagna, ROAS di destinazione se impostato<br>TROAS può essere una strategia di offerta autonoma in [!DNL Microsoft Advertising]) | Regola le offerte in tempo reale per massimizzare le entrate/i profitti entro il budget, raggiungendo un obiettivo ROAS quando il target è impostato |
| Condivisione impression target | — | — | Crea, Modifica | n/d | n/d | n/d - non può essere assegnato a un portfolio | Regola le offerte in tempo reale per raggiungere un obiettivo di condivisione delle impression |

[^1]: l&#39;impostazione della strategia di offerta [!UICONTROL Maximize Clicks] nella rete di annunci non è uguale all&#39;obiettivo di ricerca, social e Commerce [!UICONTROL Maximize Clicks]. Se la strategia di offerta è [!UICONTROL Maximize Clicks], è necessario assegnarla solo a un portfolio con ottimizzazione a livello di campagna o di gruppo di annunci, non a un portfolio con ottimizzazione a livello di parola chiave.

### Requisiti dei dati di conversione per l’ottimizzazione a livello di campagna e di gruppo di annunci {#conversion-data}

Per i portfolio con ottimizzazione a livello di campagna e di gruppo di annunci, Search, Social e Commerce e la rete di annunci devono essere ottimizzati in base alle stesse metriche di conversione. Le fonti supportate dipendono dalle campagne e dall’obiettivo nel portfolio. Se non sai quale sia la fonte migliore per la tua organizzazione, rivolgiti al team del tuo account di Adobe.

#### [!DNL Google Ads] conversioni tracciate {#google-conversions}

Per i portfolio con ottimizzazione a livello di campagna e gruppo di annunci che contengono solo [!DNL Google Ads] campagne, puoi utilizzare un obiettivo contenente solo [!DNL Google Ads] conversioni tracciate, ciascuna con un peso di 1. Le conversioni selezionate devono corrispondere a quelle per le quali [!DNL Google Ads] ottimizza le campagne nel portfolio.

Per le metriche disponibili e la sincronizzazione dei dati, vedi &quot;[[!DNL Google Ads] dati di conversione](/help/search-social-commerce/tracking/google-conversion-data.md).&quot;

#### [!DNL Microsoft Advertising] conversioni tracciate {#microsoft-conversions}

Per i portfolio con ottimizzazione a livello di campagna e gruppo di annunci che contengono solo [!DNL Microsoft Advertising] campagne, puoi utilizzare un obiettivo contenente solo [!DNL Microsoft Advertising] conversioni tracciate, ciascuna con un peso di 1. Le conversioni selezionate devono corrispondere a quelle per le quali [!DNL Microsoft Advertising] ottimizza le campagne nel portfolio.

Per le metriche disponibili e la sincronizzazione dei dati, vedi &quot;[[!DNL Microsoft Advertising] dati di conversione](/help/search-social-commerce/tracking/microsoft-conversion-data.md).&quot;

#### [!DNL Adobe] e altri dati di conversione di prime parti {#first-party-conversions}

Per utilizzare obiettivi che includono conversioni tracciate da Adobe Advertising, metriche standard e personalizzate tracciate da [!DNL Adobe Analytics] o conversioni da feed aziendali di prime parti per l&#39;ottimizzazione a livello di campagna e di gruppo di annunci, abilita il caricamento obiettivo.

Questi portfolio possono includere campagne [!DNL Google Ads] e [!DNL Microsoft Advertising] con CPC e strategie di offerta automatizzate supportate, nonché campagne CPC da altre reti pubblicitarie.

Per i requisiti di configurazione e conversione degli obiettivi, vedere &quot;[Abilitare il caricamento degli obiettivi nelle reti di annunci](/help/search-social-commerce/goals/objectives/objective-upload-to-networks.md).&quot;

## Previsione e modellazione {#forecasting-models}

Search, Social e Commerce utilizzano modelli di previsione per stimare le prestazioni della campagna a diversi livelli di spesa. La funzionalità di ottimizzazione utilizza queste previsioni per prendere decisioni di allocazione e le simulazioni consentono di valutare le potenziali modifiche prima di applicarle.

Le opzioni di modellazione disponibili dipendono dal tipo di portfolio. Per informazioni dettagliate sulla configurazione, vedere &quot;[Impostazioni Portfolio](portfolio-settings.md)&quot; e la Guida all&#39;ottimizzazione disponibile in Search, Social &amp; Commerce.

### Previsioni unità di offerta {#bid-unit-forecasts}

In base alle prestazioni storiche, la funzionalità di ottimizzazione prevede costi, traffico e ricavi per le unità di offerta a diversi livelli di spesa utilizzando due tipi di modelli:

* *I modelli di costo* prevedono l&#39;offerta necessaria per aggiudicarsi un&#39;asta, il volume di clic o impression e il costo per clic (CPC) o il costo per mille impression (CPM), in base al canale di marketing.

* *I modelli di reddito* prevedono il tasso di conversione e il rendimento previsto, in base ai dati di clic o impression e alle metriche di conversione nell&#39;obiettivo del portfolio.

La qualità delle previsioni dipende dalla disponibilità di dati storici, dalla capacità di modellare unità di offerta a basso volume e dall&#39;adattabilità alle condizioni mutevoli. Le parole chiave di coda spesso ricevono meno di un clic al giorno e hanno pochi dati personali. Search, Social e Commerce utilizzano modelli di combinazione finiti per raggruppare i dati di clic e ricavi da più unità di offerta e creare un modello comune per questi termini di volume ridotto.

I modelli vengono ricostruiti ogni giorno per rispondere ai cambiamenti nella concorrenza, nella stagionalità, nel comportamento degli utenti e negli algoritmi della rete di annunci. Anche il targeting della campagna, i tipi di corrispondenza e le modifiche alla pagina di destinazione possono influire sulle prestazioni. Le emivite del modello controllano il livello di ponderazione dei dati recenti e le esclusioni di date impediscono ai dati atipici di influenzare le previsioni.

È possibile esaminare singole previsioni di parole chiave da &quot;[Visualizza dettagli prestazioni portfolio](portfolio-details.md).&quot;

### Simulazioni Portfolio {#portfolio-simulations}

Le previsioni a livello di Portfolio, denominate *simulazioni*, stimano il compromesso tra la spesa e l&#39;obiettivo aziendale. Mostrano il costo previsto, i clic, il valore obiettivo e le metriche di conversione a più livelli di spesa e i budget o target corrispondenti. Utilizzali per valutare quanto budget può essere necessario per raggiungere un obiettivo di prestazioni e il rendimento che potresti aspettarti da quel budget.

Le simulazioni settimanali utilizzano le impostazioni correnti del portfolio. Simulazioni personalizzate possono valutare diverse strategie di spesa e altre impostazioni senza modificare il portfolio stesso. I risultati della simulazione sono previsioni, non garanzie.

Per informazioni dettagliate e istruzioni, vedere &quot;[Informazioni sulle simulazioni](/help/search-social-commerce/plan/simulations/simulation-about.md)&quot; e &quot;[Eseguire e scaricare simulazioni dalla visualizzazione [!UICONTROL Portfolios]](portfolio-create-simulation.md).&quot;

Per i portfolio ottimizzati e attivi con lo stesso obiettivo e la stessa valuta, [!UICONTROL Spend Planner] utilizza i dati di simulazione settimanali per consigliare la distribuzione ottimale del budget. Vedere &quot;[Utilizzo di [!UICONTROL Spend Planner]](/help/search-social-commerce/plan/spend-planner.md).&quot;

### Apprendimento e esposizione delle parole chiave {#learning-and-exposure}

Le opzioni di apprendimento ed esposizione aiutano a testare unità di offerta nuove o sottocollaudate, invece di allocare l&#39;intero budget a esecutori affermati:

* *L&#39;apprendimento* utilizza [!UICONTROL Set Learning Budget] per allocare una percentuale del target di spesa del portfolio per testare unità di offerta non apprese. Questa opzione si applica all’ottimizzazione a livello di campagna e di parola chiave legacy.

* *Esposizione zero impression* utilizza [!UICONTROL Manually manage zero impression bid units] per aumentare le offerte per le unità di offerta CPC che non dispongono di dati sufficienti per generare modelli di costo, utilizzando incrementi, intervalli e limiti di offerta specificati. La spesa può superare il budget di apprendimento assegnato.

### Ottimizzazione infragiornaliera {#intraday-bidding}

L’ottimizzazione infragiornaliera consente di rispondere ai cambiamenti nel corso del giorno corrente. Le opzioni disponibili dipendono dal tipo di portfolio e dalle strategie di offerta della campagna:

* [!UICONTROL Enable Intraday Pacing] regola i budget delle campagne più volte al giorno senza modificare in modo permanente il target di spesa giornaliero del portfolio. Si applica ai portfolio con ottimizzazione a livello di campagna e di gruppo di annunci che contengono solo [!DNL Google Ads] e [!DNL Microsoft Advertising] campagne di offerte intelligenti.

* [!UICONTROL Enable Intraday Model And Optimize] recupera dati aggiuntivi su clic e costi, aggiorna i modelli e regola le offerte in base alle esigenze durante la giornata. Si applica alle campagne [!DNL Google Ads] e [!DNL Microsoft Advertising] nei portfolio legacy a livello di parola chiave.

Per i tempi di esecuzione, consulta &quot;[Cicli di offerta automatizzati per i portfolio](portfolio-automated-bid-cycles.md).&quot;

### Emivite del modello dei costi e dei ricavi {#model-half-lives}

Le mezza durata del modello controllano la velocità con cui i modelli rispondono alle condizioni di mercato mutevoli, ponderando ogni evento di costo o conversione in base alla sua età. I dati di un’emivita fa ricevono metà del peso dei dati più recenti.

Ad esempio, con un’emivita del modello di ricavo di 30 giorni, il ricavo di 30 giorni fa riceve il 50% del peso del ricavo più recente e il ricavo di 60 giorni fa riceve il 25%. Un’emivita più breve risponde più rapidamente alle modifiche recenti; un’emivita più lunga mantiene una maggiore influenza dai dati più vecchi.

### Esclusione di date dai modelli {#exclude-model-dates}

Utilizza [!UICONTROL Date Exclusions] per escludere dati atipici o mancanti dai modelli di costi o ricavi per il portfolio corrente o per tutti i portfolio nel conto. La rimozione di un’esclusione riprende l’utilizzo di tali dati nei modelli.

Per informazioni sulla regolazione di apprendimento, emivite ed esclusioni, consulta &quot;[Monitoraggio e gestione delle prestazioni del portfolio](portfolio-monitor-manage-performance.md#adjust-modeling)&quot;.

## Gestione della spesa {#spend-management}

Le opzioni di gestione della spesa dipendono dal tipo di portfolio e dalle strategie di offerta della campagna.

### Strategie di spesa {#spending-strategies}

Le strategie di spesa possono ottimizzare il valore obiettivo tentando di spendere una determinata somma ogni giorno, settimana, mese o in base ai budget per i singoli giorni della settimana o del mese. Altre strategie ottimizzano il valore obiettivo nel tentativo di soddisfare un obiettivo di ritorno sull’investimento (ROI), costo per transazione (CPT) o un target CPT marginale. Per le strategie di targeting delle prestazioni, puoi configurare i target di spesa giornalieri minimi e massimi.

### Budget campagne ottimizzati {#campaign-budgets}

Search, Social e Commerce possono regolare automaticamente i limiti di budget delle singole campagne per gestire la spesa all&#39;interno del portfolio. Stima la spesa giornaliera per la campagna in base alle prestazioni storiche e al panorama delle offerte. Puoi specificare un budget minimo per la campagna e un moltiplicatore per la spesa prevista.

Il limite di budget della campagna impostato sulla rete di annunci è il maggiore tra:

* Spesa prevista per la campagna moltiplicata per il moltiplicatore configurato.

* Limite minimo di budget per la campagna.

### Condivisione spese di rete {#network-spend-share}

Per i portfolio con campagne su almeno due reti di annunci supportate, [!UICONTROL Network spend share] imposta le condivisioni di budget minima e massima per rete. Supporta strategie di spesa giornaliere, settimanali, giornaliere, mensili e giornaliere ed è disponibile solo quando [!UICONTROL Manually set campaign budget limits] è disabilitato.

Quando Search, Social e Commerce regolano automaticamente i budget delle campagne, i vincoli di spesa di rete funzionano all&#39;interno del moltiplicatore di budget configurato per la campagna e delle impostazioni di budget minimo per la campagna.

### Adeguamento ottimizzato delle offerte per le campagne CPC {#bid-adjustments}

Per le campagne CPC idonee nei portfolio ottimizzati, Search, Social e Commerce possono regolare automaticamente le offerte per dispositivo, i target di pubblico supportati a livello di campagna o di gruppo di annunci e i target di posizione [!DNL Google Ads] a livello di campagna.

Le esclusioni di pubblico e posizione non sono ottimizzate. Ogni tipo di regolazione viene calcolato separatamente utilizzando i dati sulle prestazioni per la rete pubblicitaria applicabile. Le regolazioni vengono normalmente aggiornate durante [cicli di offerta giornalieri](portfolio-automated-bid-cycles.md) o più frequentemente quando viene applicata l&#39;ottimizzazione infragiornaliera.

### Esposizione del brand {#brand-awareness}

Le parole chiave del brand possono aiutare le conversioni dopo un clic successivo su una parola chiave non del brand, anche senza ricevere credito di conversione diretta. Valutare i percorsi di conversione per identificare i termini che possono richiedere una maggiore esposizione. Per le unità di offerta idonee nei portfolio ottimizzati legacy a livello di parola chiave, i vincoli possono supportare l’esposizione del brand ma sovrascrivere le decisioni di offerta dell’ottimizzatore. Per informazioni sulla valutazione, vedere &quot;[Monitoraggio e gestione delle prestazioni del portfolio](portfolio-monitor-manage-performance.md#brand-strategy).&quot;

## Stati Portfolio {#portfolio-status}

Un portfolio può avere i seguenti stati:

<!-- **Link to include file for "Portfolio status"** -->

{{$include /help/_includes/search-portfolio-status.md}}

## Visualizzazione [!UICONTROL Portfolios]

Nella visualizzazione [!UICONTROL Portfolios] sono elencati tutti i portfolio esistenti nella visualizzazione filtrata, con dati delle prestazioni personalizzabili. Puoi [personalizzare le colonne all&#39;interno della visualizzazione](/help/search-social-commerce/common-tasks/data-views/custom-default-views-manage.md) e filtrare i dati per includere portfolio specifici [dalla barra degli strumenti](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-filter-apply-from-toolbar.md) o dall&#39;[intestazione di colonna](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-filter-apply-from-column-heading.md).

### Azioni disponibili {#available-actions}

* [Creare un portfolio](portfolio-create.md)

* [Duplicare un portfolio](portfolio-duplicate.md)

* Modifica impostazioni:

  * [Rinominare un portfolio](portfolio-rename.md)

  * [Modifica le impostazioni di portfolio complete](portfolio-edit.md)

  * Modifica alcune impostazioni, tra cui lo stato del portfolio, direttamente all’interno della riga portfolio.

  * [Modifica in blocco le impostazioni del portfolio tramite file bulksheet](portfolio-bulksheets.md)

* Approfondisci le reti di annunci, gli account, le campagne, i gruppi di annunci e gli annunci inclusi nel portfolio e, facoltativamente, approfondisci le parole chiave per una campagna inclusa. Per iniziare, fai clic sul nome del portfolio. Le informazioni vengono elencate per prima dalla rete di annunci nella visualizzazione [!UICONTROL Networks] filtrata. Fare clic su una rete di annunci per visualizzare gli account inclusi nella visualizzazione [!UICONTROL Accounts] filtrata, fare clic su un account per visualizzare le campagne nella visualizzazione [!UICONTROL Campaigns] filtrata e così via.

  Per aprire un elenco delle parole chiave nella visualizzazione [!UICONTROL Keywords] dalla visualizzazione [!UICONTROL Campaigns] filtrata, fare clic sul valore nella colonna [!UICONTROL Keywords].

* Aprire un elenco di tutti i vincoli per il portfolio, inclusi il livello e il tipo di vincolo. Per visualizzare l&#39;elenco dei vincoli, fare clic su [!UICONTROL Yes] nella colonna [!UICONTROL Constraints]. Questa opzione è disponibile quando un portfolio o le campagne associate e le entità campagna figlio sono configurate con vincoli che influiscono sulla spesa (inclusi rete, budget campagna, target, limiti CPC o vincoli di unità di offerta).

* [Visualizzare un grafico delle prestazioni per tutti i portfolio](portfolio-view-performance-graph.md)

* [Visualizza dettagli sulle prestazioni del portfolio](portfolio-details.md)

* [Eseguire una simulazione personalizzata o scaricare simulazioni settimanali](portfolio-create-simulation.md)

* [Visualizzare la cronologia delle modifiche di un portfolio](portfolio-view-change-history.md)

* [Scarica dati nella visualizzazione [!UICONTROL Portfolios]](portfolio-view-report.md)

* [Aggiungere un portfolio a un gruppo di portfolio e gestire gruppi di portfolio](portfolio-group-manage.md)

>[!MORELIKETHIS]
>
>* [Panoramica dell&#39;avvio e della gestione dei portfolio](portfolio-launch-manage.md)
>* [Monitoraggio e gestione delle prestazioni del portfolio](portfolio-monitor-manage-performance.md)
>* [Crea un portfolio](portfolio-create.md)
>* [Duplica un portfolio](portfolio-duplicate.md)
>* [Modifica un portfolio](portfolio-edit.md)
>* [Gestisci i report della visualizzazione dati dalla visualizzazione [!UICONTROL Portfolios]](portfolio-view-report.md)
