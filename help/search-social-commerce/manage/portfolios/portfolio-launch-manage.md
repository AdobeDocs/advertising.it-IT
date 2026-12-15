---
title: Panoramica dell’avvio e della gestione dei portfolio
description: Scopri la configurazione iniziale e le attività di gestione in corso per l’avvio e l’ottimizzazione dei portfolio.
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
source-git-commit: 18a22fe3c29c3c318a18956dab68dd26514cf0e8
workflow-type: tm+mt
source-wordcount: '786'
ht-degree: 0%
---
# Panoramica dell’avvio e della gestione dei portfolio

Adobe Advertising collabora con ogni inserzionista per impostare i dati necessari per avviare nuovi portfolio. Dopo il lancio, il team dell’account Adobe, il team dell’agenzia o l’inserzionista monitora i portfolio e regola i componenti e le impostazioni in base alle esigenze per soddisfare gli obiettivi dell’inserzionista. La responsabilità di queste attività dipende da service level agreement.

Avviare un portfolio significa cambiarne lo stato in ottimizzato in modo che Search, Social e Commerce inizino a ottimizzarlo. Le azioni eseguite dipendono dal tipo di portfolio e dalle strategie di offerta della campagna. Vedi &quot;[Informazioni sui portfolio](portfolio-about.md#optimization-by-bid-strategy).&quot;

Utilizza il [flusso di lavoro del ciclo di vita del portfolio](#portfolio-workflow) per la configurazione iniziale e la gestione continua. Per informazioni specifiche sui portfolio con ottimizzazione a livello di campagna e di gruppo di annunci, consulta le [considerazioni sull&#39;ottimizzazione](#campaign-ad-group-optimization).

## Flusso di lavoro del ciclo di vita di Portfolio {#portfolio-workflow}

### Configurazione iniziale e avvio {#initial-setup}

Quando i dati della campagna sono disponibili in Adobe Advertising, utilizza il seguente flusso di lavoro. Gli argomenti collegati forniscono istruzioni e requisiti dettagliati.

1. Creare un obiettivo aziendale a meno che non ne venga utilizzato uno esistente. Vedere &quot;[Creare un obiettivo](/help/search-social-commerce/goals/objectives/objective-create.md).&quot;

1. Crea il portfolio, assegna l’obiettivo e le campagne, e configurane le impostazioni. Consulta &quot;[Creare un portfolio](portfolio-create.md)&quot; e &quot;[Impostazioni Portfolio](portfolio-settings.md).&quot;

   Per i portfolio con ottimizzazione a livello di campagna e gruppo di annunci, controlla anche &quot;[Informazioni sui portfolio](portfolio-about.md#conversion-data)&quot; per i requisiti dei dati di conversione e le [considerazioni di avvio](#launch-considerations) di seguito.

1. (Facoltativo; unità di offerta idonee nei portfolio legacy a livello di parola chiave) Imposta i vincoli di offerta. Consulta &quot;[Gestire i vincoli](/help/search-social-commerce/goals/constraints-manage.md).&quot;

1. Raccogli i dati relativi ai clic e ai ricavi e stabilisci una linea di base delle prestazioni prima dell’ottimizzazione. Consulta &quot;[Stabilire una linea di base per le prestazioni del portfolio](portfolio-establish-baseline.md).&quot;

1. Se l&#39;analisi della linea di base indica che sono necessarie modifiche, regolare le impostazioni del portfolio. Consulta &quot;[Modificare un portfolio](portfolio-edit.md).&quot;

1. Rivedi i requisiti di avvio, quindi modifica lo stato del portfolio attivo in **[!UICONTROL Optimized]**. Vedere &quot;[Modificare lo stato di un portfolio](portfolio-change-status.md).&quot;

### Gestione continua {#ongoing-management}

Dopo il lancio, continua a valutare i risultati e regola il portfolio secondo necessità:

* Monitorare quotidianamente i problemi di prestazioni utilizzando avvisi personalizzati. Esamina le prestazioni del portfolio, le entità campagna incluse e i rapporti per valutare le tendenze.

* Rivedi le prestazioni e le simulazioni previste almeno una volta alla settimana e analizza le differenze significative tra le prestazioni effettive e quelle previste.

* Adegua il budget del portfolio, l’obiettivo, i parametri di modellazione e le unità di offerta incluse quando cambiano gli obiettivi aziendali o le condizioni di mercato.

* Per i portfolio legacy idonei a livello di parola chiave, rivedi e regola i vincoli di offerta in base alle esigenze.

* (Facoltativo) Utilizza i gruppi del portfolio per visualizzare i dati combinati sulle prestazioni. I gruppi influiscono solo sul reporting, non sull’ottimizzazione. Consulta &quot;[Gestire i gruppi di portfolio](portfolio-group-manage.md).&quot;

Per informazioni sul monitoraggio della cadenza, sui report e sulle indicazioni per apportare queste modifiche, vedere &quot;[Monitoraggio e gestione delle prestazioni del portfolio](portfolio-monitor-manage-performance.md).&quot;

#### Modifica lo stato del portfolio in base alle esigenze {#manage-status}

Modifica lo stato del portfolio in modo da mettere in pausa o riprendere la modellazione e l’ottimizzazione, oppure elimina un portfolio inattivo quando non è più necessario.

Per istruzioni, vedere &quot;[Modificare lo stato di un portfolio](portfolio-change-status.md).&quot; Per le definizioni di stato complete, vedi &quot;[Informazioni sui portfolio](portfolio-about.md#portfolio-status).&quot;

#### Comprendere quando le modifiche diventano effettive {#execution-timing}

Per i tempi di esecuzione di offerte, regolazioni offerte e budget campagne, consulta &quot;[Cicli di offerta automatizzati per i portfolio](portfolio-automated-bid-cycles.md).&quot;

## Considerazioni per i portfolio con ottimizzazione a livello di campagna e di gruppo di annunci {#campaign-ad-group-optimization}

Le seguenti considerazioni sui test e sui lanci integrano il flusso di lavoro [configurazione iniziale e lancio](#initial-setup) e [gestione continua](#ongoing-management) per i portfolio con ottimizzazione a livello di campagna e di gruppo di annunci. Per istruzioni su quando utilizzare questi livelli di ottimizzazione, consulta &quot;[Informazioni sui portfolio](portfolio-about.md#when-to-use).&quot;

### Considerazioni sul lancio {#launch-considerations}

Inizialmente, utilizza una strategia di spesa giornaliera con un obiettivo di spesa basato sulla spesa effettiva recente e un moltiplicatore di budget della campagna di 1,5-2,0. Un moltiplicatore non è un limite di spesa difficile; utilizza un valore inferiore se il mercato è volatile o il budget non è flessibile. Consulta &quot;[Informazioni sui portfolio](portfolio-about.md#campaign-budgets)&quot; per informazioni sul calcolo dei limiti di budget delle campagne.

All’interno della rete di annunci, disabilita i budget condivisi e le strategie di offerta condivisa per le campagne assegnate al portfolio.

Prima di abilitare l&#39;ottimizzazione, segui &quot;[Stabilire una linea di base per le prestazioni del portfolio](portfolio-establish-baseline.md).&quot;

### Test dell’ottimizzazione {#testing}

Utilizza un confronto tra pre e post test per distinguere l’effetto di una modifica della strategia di offerta dall’effetto dell’ottimizzazione del portafoglio.

#### [!DNL Google Ads] {#testing-google}

1. Prova a cambiare la strategia di offerta della campagna da CPC a offerte intelligenti al di fuori dei portafogli.

1. Confronta le campagne di offerte intelligenti al di fuori dei portfolio con le campagne nei portfolio con ottimizzazione a livello di campagna o di gruppo di annunci.

>[!IMPORTANT]
>
>Non utilizzare una configurazione di test in cui le campagne di controllo e di esperimento condividano un budget o la modifica del budget di una campagna modifichi entrambi i budget. Search, Social e Commerce devono gestire in modo indipendente i budget delle campagne per testare l’ottimizzazione del portfolio.

#### [!DNL Microsoft Advertising] {#testing-microsoft}

Durante il test del caricamento obiettivo, confronta le prestazioni prima e dopo l’ottimizzazione delle campagne con le metriche obiettivo caricate. Misura le modifiche nel ROI e nel tasso di conversione per tali metriche nella rete di annunci.

Evita periodi stagionali, modifiche di budget di grandi dimensioni e modifiche non correlate al test in modo che il confronto isola l’effetto dell’utilizzo delle metriche caricate.

Per la configurazione del caricamento degli obiettivi, vedere &quot;[Abilitare il caricamento degli obiettivi nelle reti di caricamento](/help/search-social-commerce/goals/objectives/objective-upload-to-networks.md).&quot;

>[!MORELIKETHIS]
>
>* [Informazioni sui portfolio](portfolio-about.md)
>* [Crea un portfolio](portfolio-create.md)
>* [Stabilire una previsione per le prestazioni del portfolio](portfolio-establish-baseline.md)
>* [Modifica un portfolio](portfolio-edit.md)
>* [Modifica lo stato di un portfolio](portfolio-change-status.md)
>* [Monitoraggio e gestione delle prestazioni del portfolio](portfolio-monitor-manage-performance.md)
>* [Cicli di offerta automatizzati per i portfolio](portfolio-automated-bid-cycles.md)
