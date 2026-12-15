---
title: Stabilire una linea di base per le prestazioni del portfolio
description: Scopri come valutare i dati storici, la copertura dei modelli e le simulazioni prima di lanciare un portfolio.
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
source-wordcount: '656'
ht-degree: 0%
---
# Stabilire una linea di base per le prestazioni del portfolio

Prima di avviare un portfolio, l’utente o il team dell’account Adobe deve stabilire una linea di base delle prestazioni. Search, Social e Commerce utilizzano i dati storici sui costi e sulla conversione per prevedere le prestazioni, quindi necessita di dati sufficientemente affidabili per creare modelli e valutare il potenziale del portfolio in base al budget corrente o al target di prestazioni.

1. Raccogliere dati e iniziare la modellazione:

   * Conferma che il tracciamento dei clic e delle conversioni sia implementato e che le metriche nell’obiettivo siano disponibili. Consulta &quot;[Informazioni sul tracciamento per Ricerca, Social e Commerce](/help/search-social-commerce/tracking/tracking-about.md).&quot;

   * Imposta il portfolio su **[!UICONTROL Active]** per modellare i dati senza ottimizzazione. Vedere &quot;[Modificare lo stato di un portfolio](portfolio-change-status.md).&quot;

   * Nelle impostazioni del portfolio, utilizza [!UICONTROL Start Modeling From] per selezionare la prima data con dati completi o lasciala vuota per iniziare la modellazione quando il portfolio diventa attivo. Escludi le date con dati inesatti o incompleti come necessario.

   * Concedi tempo sufficiente per raccogliere dati rappresentativi. Per gli inserzionisti che utilizzano il tracciamento delle conversioni basato su pixel di Adobe Advertising, raccogli i dati per almeno 14 giorni. Utilizza almeno due settimane di dati per valutare le simulazioni prima del lancio.

   Se fornisci dati storici del feed di ricavi per account di rete di annunci esistenti, Search, Social e Commerce recupera i dati storici del clic quando si sincronizza con tali account.

1. (Unità di offerta CPC e eCPC) Valuta se un numero sufficiente di unità di offerta dispone di modelli di costi e ricavi:

   * [La copertura del modello di costo](/help/search-social-commerce/glossary.md#c-d) indica le unità di offerta con esposizione sufficiente per la creazione dei modelli di costo.

   * [La copertura del modello di ricavi](/help/search-social-commerce/glossary.md#q-r) indica le unità dell&#39;offerta con i modelli di ricavi.

   La copertura appropriata dipende dal budget, dalle dimensioni e dal mix di campagne del portfolio; non esiste una percentuale minima per ogni portfolio. Ad esempio, un portfolio con un budget giornaliero di 10.000 USD e solo 10 unità di offerta modellate può essere considerato un candidato per un lancio non valido, a meno che non contenga solo termini di marchio. Anche un portafoglio con milioni di unità di offerta ma solo l&#39;1% di copertura del modello di costo e lo 0,05% di copertura del modello di ricavo potrebbe aver bisogno di una maggiore esposizione prima del lancio.

   Rivedi le previsioni delle singole unità di offerta e le prestazioni cronologiche utilizzando &quot;[Visualizza dettagli prestazioni portfolio](portfolio-details.md)&quot;.

1. (CPC e unità di offerta eCPC) Esaminare l&#39;inadeguata copertura del modello:

   * *Esposizione bassa:* assegna alle parole chiave pertinenti un numero sufficiente di impression e clic a livelli di offerta rappresentativi senza superare ripetutamente i limiti di budget della campagna. Aumenta gradualmente le offerte e monitora i risultati.

   * *Copertura dei modelli a basso costo:* verifica se offerte basse o volumi di mercato limitati impediscono l&#39;esposizione. Controlla le impostazioni di apprendimento del portfolio e di esposizione zero impression. I controlli correnti sono [!UICONTROL Set Learning Budget] e [!UICONTROL Manually manage zero impression bid units]; la loro applicabilità è diversa. Consulta &quot;[Informazioni sui portfolio](portfolio-about.md#learning-and-exposure).&quot;

   * *Copertura del modello a basso ricavo:* Se il portfolio ha migliaia di unità di offerta ancora in fase di valutazione, attendi almeno un&#39;altra settimana prima di ricontrollare la copertura. Se i budget delle campagne limitano il traffico, esaminare [!UICONTROL Automatically adjust campaign budget limits]. Se le offerte sono troppo basse, rivedi le impostazioni di apprendimento e esposizione.

   * *Potenziale di ricavi basso:* prova a rimuovere le unità di offerta inefficaci, ad aggiungere quelle pertinenti o ad aggiungere parole chiave negative. Consulta &quot;[Monitoraggio e gestione delle prestazioni del portfolio](portfolio-monitor-manage-performance.md#bid-unit-set).&quot;

   L’apprendimento e le regolazioni automatiche del budget hanno effetto durante l’ottimizzazione. Un portfolio attivo continua a modellare i dati senza ottimizzare offerte o budget.

1. Monitora le prestazioni effettive utilizzando &quot;[[!UICONTROL Portfolio Report]](/help/search-social-commerce/reports/management/basic-advanced/portfolio-report.md)&quot;. Includi tutte le metriche di conversione nell’obiettivo del portfolio.

1. Esegui una simulazione personalizzata utilizzando le impostazioni correnti del portfolio per stimare le prestazioni previste al budget o al target corrente.

   L&#39;esecuzione di una simulazione personalizzata richiede l&#39;autorizzazione [!UICONTROL Create Simulation]. Consulta &quot;[Eseguire e scaricare simulazioni dalla visualizzazione [!UICONTROL Portfolios]](portfolio-create-simulation.md#run-simulation).&quot;

   Confrontare le proiezioni con i risultati storici e le aspettative dell&#39;inserzionista. Se le prestazioni previste sono inferiori al previsto, esamina e risolvi il problema prima del lancio. Potrebbe essere necessario testare parametri diversi in un’altra simulazione e quindi regolare le impostazioni del portfolio.

1. (Più portfolio attivi o ottimizzati con lo stesso obiettivo e la stessa valuta) Utilizzare [!UICONTROL Spend Planner] per valutare la distribuzione del budget nel set di portfolio. Vedere &quot;[Utilizzo di [!UICONTROL Spend Planner]](/help/search-social-commerce/plan/spend-planner.md).&quot;

Quando la linea di base supporta la strategia pianificata e il portfolio soddisfa i requisiti di avvio, modificare lo stato in **[!UICONTROL Optimized]**. Consulta &quot;[Panoramica sull&#39;avvio e la gestione dei portfolio](portfolio-launch-manage.md#initial-setup).&quot;

>[!MORELIKETHIS]
>
>* [Informazioni sui portfolio](portfolio-about.md)
>* [Panoramica dell&#39;avvio e della gestione dei portfolio](portfolio-launch-manage.md)
>* [Impostazioni Portfolio](portfolio-settings.md)
>* [Visualizza dettagli prestazioni portfolio](portfolio-details.md)
>* [Esegui e scarica simulazioni dalla visualizzazione [!UICONTROL Portfolios]](portfolio-create-simulation.md)
>* [Monitoraggio e gestione delle prestazioni del portfolio](portfolio-monitor-manage-performance.md)
