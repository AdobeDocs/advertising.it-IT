---
title: Informazioni sulle esperienze in Advertising Creative
description: Scopri come configurare esperienze pubblicitarie personalizzate e ottimizzare gli elementi pubblicitari in base alle prestazioni.
feature: Creative Experiences
exl-id: 91d4b4e5-c646-4485-8149-89f41dc9c3e6
TQID: 'https://experienceleague.adobe.com/eX9wJedhnS994mEpRna6vL2En7vVXEYWp1xs-hz6iBo'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
  - id: d0d9f2ed-c163-44e1-97a1-4ace121416b8
    internal-label: Creative
subfeature_v2:
  - id: fef5c122-6482-4d17-a8ce-4e70b906f1f4
    internal-label: Audiences
  - id: f1a0ef49-c5d6-4fdf-b0dc-ae6685afe30b
    internal-label: Creative experiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: b9ba09022f2808d5e88bc5f0c62978866c48b7c0
workflow-type: tm+mt
source-wordcount: '1313'
ht-degree: 0%
---
# Informazioni sulle esperienze in Advertising Creative 2.0

Ogni esperienza pubblicitaria può includere un tipo di annuncio (visualizzazione standard, video standard, visualizzazione dinamica o video dinamico). [!DNL Advertising Creative 2.0] fornisce due diverse strutture di esperienza per gli annunci in un&#39;unica libreria creativa.

* **Esperienze con targeting di struttura decisionale:** [!DNL Creative] ti consente di configurare esperienze pubblicitarie personalizzate in tutto il percorso di clienti utilizzando un modello di struttura decisionale. Puoi personalizzare tutti gli elementi dell’annuncio (immagini, titoli, offerte e pagine di destinazione) in base al pubblico di destinazione.

  Ad esempio, puoi specificare lo stesso pacchetto creativo per le persone di Chicago e New York che si trovano in un segmento di pubblico specifico di Adobe Analytics ma inviano le persone di Chicago a pagine di destinazione diverse rispetto ai newyorkesi. Puoi anche specificare un bundle diverso per le persone del segmento che vivono in un luogo qualsiasi eccetto Chicago e New York City, e un terzo bundle per altre persone che non fanno parte del segmento.

  Le opzioni di targeting includono:

  * I segmenti di pubblico da Adobe Audience Manager, Adobe Analytics e Advertising DSP; qualsiasi altro segmento di prime parti importato per l’account; i segmenti personalizzati da Advertising DSP; i segmenti di terze parti forniti da Advertising DSP; e qualsiasi pubblico Advertising DSP esistente integrato nella Libreria tipi di pubblico

  * Posizioni geografiche specifiche, tra cui paesi, stati, DMA negli Stati Uniti, città e codici postali

  * Visualizzatori per i quali specifiche coppie chiave-valore (destinazioni del passaggio dati) vengono passate da DSP, publisher o partner (ad esempio SKU=01234567890123 o Cart=empty)

  * [!DNL Creative] pixel di retargeting e valori di attributo specificati

  * Tipi di dispositivi, sistemi operativi e browser specifici

  Dopo aver creato un ramo di pubblico target nella struttura decisionale, puoi associare il pubblico target con potenziali creativi assegnando al ramo dei bundle creativi. Per ogni esperienza, puoi personalizzare l&#39;ottimizzazione e la pianificazione per i bundle creativi e modificare le pagine di destinazione e gli URL di tracciamento predefiniti<!-- later: and any flexible attributes --> per i singoli creativi in ogni bundle.

  L’editor predefinito della struttura decisionale basato sull’intelligenza artificiale (Beta) consente di descrivere la struttura o le modifiche che desideri apportare all’agente di intelligenza artificiale, rivedere il risultato e modificare direttamente l’area di lavoro interattiva. È inoltre possibile utilizzare l&#39;editor manuale esistente. Entrambi gli editor configurano lo stesso tipo di esperienza con targeting. Consulta [Il layout dell&#39;albero delle decisioni](experience-decision-tree.md) e [Modifica un&#39;esperienza con il targeting dell&#39;albero delle decisioni](experience-edit-targeting.md).

* **Esperienze senza targeting della struttura decisionale:** [!DNL Creative] ottimizza gli elementi dell&#39;annuncio per l&#39;esperienza dell&#39;annuncio senza restringere il pubblico. Per ogni esperienza, puoi specificare le date di inizio e di fine e alcune impostazioni predefinite, ma gran parte del flusso di lavoro non si trova direttamente all’interno dell’esperienza. Invece di aggiungere creativi direttamente all&#39;esperienza, utilizza [!UICONTROL Tag Manager] per creare un tag annuncio per ogni dimensione dell&#39;esperienza e quindi aggiungervi creativi, configurare l&#39;ottimizzazione e la pianificazione creativa e personalizzare le pagine di destinazione e gli URL di tracciamento<!-- later: and any flexible attributes -->.

>[!NOTE]
>
> Poiché i due tipi di esperienze hanno flussi di lavoro diversi, non puoi trasformare un’esperienza non di destinazione in un’esperienza di destinazione né viceversa.

## Ad serving e ottimizzazione degli annunci

<!-- MORE -->
<!-- When multiple ad variants qualify for an impression -->

[!DNL Creative] fornisce annunci di prime parti e attiva annunci di terze parti per l&#39;esperienza in base al targeting specificato (se applicabile), alla pianificazione, alla rotazione degli annunci e alle opzioni degli obiettivi di ottimizzazione, nonché all&#39;inventario degli annunci disponibili.

* **Pianificazione:** (facoltativo) pianifica l&#39;esecuzione di creative specifiche durante periodi di tempo sequenziali specificati.

* **Rotazione annuncio:** Ruota le creatività in modo algoritmico in base all&#39;obiettivo di ottimizzazione specificato, a una sequenza di bundle specificata o a pesi relativi.

* **Obiettivo di ottimizzazione:** Ottimizzare gli elementi dell&#39;annuncio per il miglior tasso di click-through o per un [obiettivo personalizzato Advertising DSP](/help/dsp/optimization/custom-goal.md) esistente

  [!DNL Creative] ottimizza le esperienze pubblicitarie fornendo una condivisione delle impression alle risorse con le migliori prestazioni nell&#39;esperienza. Per le esperienze mirate a tipi di pubblico specifici, gli annunci possono essere ottimizzati in base alle prestazioni dei singoli elementi annuncio per i set di pubblico target. Per le esperienze senza target di pubblico specifici, gli elementi annuncio vengono ottimizzati in base esclusivamente alle prestazioni dei singoli elementi annuncio.

Ad esempio, puoi pianificare l’esecuzione di Creative 1 nelle prime due settimane per ottimizzare il tasso di click-through e di Creative 2 nelle due settimane successive per ottimizzare un obiettivo personalizzato specifico.

## Implementazione e gestione delle esperienze

Dopo aver creato un&#39;esperienza live (con tutti gli elementi annuncio richiesti), puoi [generare un tag JavaScript o iframe per l&#39;intera esperienza](experience-tag-export.md). Puoi caricare il tag esperienza come annuncio in una campagna in Adobe Advertising DSP o implementarlo come annuncio in un DSP di terze parti.

>[!NOTE]
>
>Il comportamento di targeting gerarchico può variare a seconda di DSP. Advertising DSP applica il targeting a livello di annuncio oltre al targeting a livello di posizionamento.

## Dati sulle prestazioni per le esperienze

Sono disponibili i seguenti dati sulle prestazioni:

* Quando abiliti l&#39;opzione [!UICONTROL Metrics] nella visualizzazione [!UICONTROL Creative] > [!UICONTROL Experiences], ogni scheda o riga di esperienza indica il numero di impression e clic ricevuti dall&#39;esperienza.

  ![Opzione metriche](/help/creative/assets/metrics-option.png "Opzione metriche")

* Puoi [visualizzare dati dettagliati sulle prestazioni per qualsiasi esperienza](experience-performance-details.md) dalla vista [!UICONTROL Experiences].

* Per monitorare le prestazioni nelle esperienze, crea un [report creativo personalizzato](/help/creative/reports/report-manage.md).

## Consigli basati sulle prestazioni {#recommendations}

<!-- May need to add:  When the feature is enabled for your account, t -->

La colonna **[!UICONTROL Recommendations]** nella visualizzazione **[!UICONTROL Experiences]** apre suggerimenti per la modifica di singoli elementi negli annunci standard. Rivedi le modifiche suggerite e il loro impatto previsto sugli indicatori delle prestazioni chiave, scarica consigli o genera varianti di creativi di display HTML5 flessibili idonei.

I consigli non modificano automaticamente le impostazioni di rotazione degli annunci o dei contenuti creativi. Dopo aver salvato gli annunci generati, assegna le nuove creatività o i bundle all’esperienza. Consulta [Consigli basati sulle prestazioni per annunci standard](experience-performance-based-recommendations.md).

## Indicatori di avviso

Una colonna [!UICONTROL Alerts] indica quando un&#39;esperienza, o qualsiasi creatività secondaria al suo interno, presenta un problema. Un&#39;icona [!UICONTROL Pulse Panel] a destra della barra degli strumenti indica se sono disponibili avvisi per l&#39;esperienza, compresi eventuali creativi figlio. Per ulteriori informazioni, vedere &quot;[Visualizza avvisi](/help/creative/reports/alerts-view.md)&quot;.

## Stati dell’esperienza {#experience-statuses}

Lo stato di un&#39;esperienza viene impostato automaticamente, tranne *Eliminato,* che viene impostato manualmente.

| Stato | Descrizione |
| ------ | ----------- |
| [!UICONTROL Live] | L’esperienza include tutti gli elementi necessari per generare un tag di esperienza da implementare come annuncio in un DSP. L’inizio di un’esperienza live potrebbe essere programmato per il futuro. |
| [!UICONTROL Draft] | A tutti i rami dell’esperienza non vengono assegnati dei creativi, pertanto l’esperienza è incompleta e non puoi generare un tag esperienza. |
| [!UICONTROL Processing] | Un&#39;esperienza live precedente è stata modificata ma è ora incompleta. Non puoi generare un tag esperienza per esso. **Nota:** se hai già implementato un tag di esperienza per l&#39;esperienza, è comunque possibile distribuire la versione live precedente. Se successivamente completi l’esperienza e la attivi di nuovo, la nuova versione può essere distribuita utilizzando l’implementazione di tag esistente. |
| [!UICONTROL Deleted] | L&#39;esperienza è stata eliminata da [!DNL Creative] e non è più visibile nelle visualizzazioni di [!UICONTROL Experiences]. |

>[!NOTE]
>
>È possibile modificare lo stato di un annuncio in un DSP senza influire sullo stato dell&#39;esperienza in [!DNL Creative].

## Visualizzazione [!UICONTROL Experiences]

La visualizzazione [!UICONTROL Experiences] mostra tutte le esperienze con e senza targeting. Puoi visualizzare i nomi delle esperienze, lo stato, le date di inizio e fine, il numero e le dimensioni dei creativi o dei bundle creativi assegnati e se l’esperienza include annunci dinamici. Quando abiliti l&#39;opzione [!UICONTROL Metrics] nella visualizzazione [!UICONTROL Experiences], ogni scheda o riga di esperienza indica il numero di impression e clic ricevuti dall&#39;esperienza. Quando sei in modalità scheda, puoi scorrere tra i creativi in un’esperienza con più creativi utilizzando i pulsanti &lt; e >.

Puoi creare e gestire le esperienze, nonché creare e rinominare i tag di esperienza e esportare i tag nei formati JavaScript e iframe per l’implementazione sulle DSP. Gli inserzionisti con Advertising DSP possono facoltativamente caricare tag direttamente in una campagna Advertising DSP.

### Azioni disponibili

Di seguito sono riportate le azioni chiave disponibili. Per un elenco completo, consulta il sommario del capitolo Creatività > Esperienze.

* [Scaricare i dati all’interno della visualizzazione](experience-download-view.md)

* [Crea](/help/creative/experiences/experience-create-targeting.md) e [modifica](/help/creative/experiences/experience-edit-targeting.md) un&#39;esperienza con il targeting

* [Crea](/help/creative/experiences/experience-create-no-targeting.md), [modifica](/help/creative/experiences/experience-edit-no-targeting.md) e [crea manualmente un tag annuncio](/help/creative/experiences/experience-tag-create-manually.md) per un&#39;esperienza senza targeting

* [Clona](experience-clone.md) un&#39;esperienza

* [Anteprima](experience-preview.md) di un&#39;esperienza

* [Condividi un URL demo](experience-share-demo-url.md) per un&#39;esperienza

* [Esporta tag annuncio per un&#39;esperienza](experience-tag-export.md), incluso il caricamento facoltativo di tag annuncio direttamente in una campagna Advertising DSP

* [Elimina](experience-delete.md) un&#39;esperienza

>[!MORELIKETHIS]
>
>* [Crea un&#39;esperienza con il targeting dell&#39;albero delle decisioni](experience-create-targeting.md)
>* [Crea un&#39;esperienza senza targeting](experience-create-no-targeting.md)
