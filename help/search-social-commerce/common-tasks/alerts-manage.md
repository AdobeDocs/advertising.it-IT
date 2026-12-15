---
title: (Nuova interfaccia) Gestire gli avvisi personalizzati
description: Scopri come creare, configurare, mettere in pausa, attivare, eliminare, visualizzare ed esportare avvisi personalizzati e modelli di avvisi.
feature: Search Alerts
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: d26a7c77-52b3-5c68-80ee-315aaaaee689
    internal-label: Search Alerts
source-git-commit: 6254e9c53aecc39b28ce288927d3647655f84f1a
workflow-type: tm+mt
source-wordcount: '1867'
ht-degree: 0%
---
# (Nuova interfaccia) Gestire gli avvisi personalizzati

Creare modelli di avviso per identificare quando un portfolio, un account, una campagna, un gruppo di annunci, un annuncio, una parola chiave o un gruppo di prodotti soddisfa condizioni specifiche, ad esempio una metrica delle prestazioni, durante un periodo specificato, quindi generare un avviso. Gli avvisi sono disponibili per un singolo inserzionista. Gli avvisi includono tutte le colonne nella vista predefinita pertinente. Ad esempio, gli avvisi a livello di campagna includono tutte le colonne nella visualizzazione predefinita [!UICONTROL Campaigns].

È possibile creare modelli di avviso dalla scheda [!UICONTROL Alert Templates] nel pannello [!UICONTROL Custom Alerts] o dalla parte superiore di qualsiasi pagina.

Quando viene attivata un&#39;istanza di avviso per un modello di avviso:

* I destinatari specificati ricevono una notifica e-mail. Quando l&#39;avviso contiene fino a 1000 record, l&#39;avviso e-mail include un file [CSV](/help/search-social-commerce/glossary.md#c-d) con i dati dell&#39;avviso, inclusi i dati per tutte le entità che hanno attivato l&#39;avviso.

* L&#39;avviso è elencato nella scheda [!UICONTROL Triggered Alerts] nel pannello [!UICONTROL Custom Alert Templates].<!-- Not available as of 5/22 for alerts triggered the day before:  A downloadable report is available for ten days after the alert is triggered. -->

<!-- This doesn't seem to be true as of 5/22 -- check on this behavior:    * The alert is listed in the [!UICONTROL Notifications] center in the applicable entity view, which is available from the right toolbar. Notifications remain in the [!UICONTROL Notifications] center unless you delete them or mark them as read. -->

## Casi d’uso di esempio

Utilizzare gli esempi seguenti per identificare i problemi relativi alle prestazioni e le lacune nella configurazione dell&#39;account. Sostituisci le soglie di esempio con i valori appropriati per la tua azienda e seleziona la metrica di conversione che rappresenta l’obiettivo.

Le colonne disponibili in [!UICONTROL Alert me when] dipendono dall&#39;inserzionista e dall&#39;entità selezionata in [!UICONTROL What entity to monitor?]. Utilizza solo le colonne e gli operatori disponibili per tale entità. Per le misure calcolate come CPA, ROI o un rapporto di tracciamento, selezionare una metrica esistente o creare prima [una metrica personalizzata](/help/search-social-commerce/common-tasks/custom-metrics/custom-metric-create.md) e confermare che sia presente nell&#39;elenco delle condizioni. Non è possibile immettere una formula direttamente in una condizione di avviso.

Tutte le condizioni in un avviso vengono unite utilizzando AND. Per attivare un avviso quando viene soddisfatta una qualsiasi delle condizioni, creare un modello di avviso separato per ogni condizione.

Nelle espressioni seguenti, *X* rappresenta la soglia e *Conversioni* rappresenta la metrica di conversione selezionata. Le espressioni riepilogano le condizioni da selezionare nell’interfaccia utente; non sono formule da immettere.

| Caso d’uso | Entità da monitorare | Condizioni di esempio e finestra dati | Finalità |
|---|---|---|---|
| CPA alta o ROI bassa | [!UICONTROL Campaign] o [!UICONTROL Ad Group] | CPA `>` *X*<br> Avviso separato: ROI `<` *X*<br> Finestra: [!UICONTROL Last 7 Days] o altro intervallo con conversioni sufficienti. Fai corrispondere ogni soglia alla definizione e alle unità della metrica selezionata. | Identifica campagne o gruppi di annunci che non soddisfano gli obiettivi di efficienza. Per la spesa senza conversioni, utilizzare l&#39;esempio &quot;Costo elevato senza conversioni&quot; anziché un rapporto CPA con denominatore zero. |
| Costi elevati senza conversioni | [!UICONTROL Campaign] o [!UICONTROL Ad Group] | [!UICONTROL Cost] `>` *X* E *Conversioni* `= 0`<br>Finestra: [!UICONTROL Last 7 Days]. | Identifica le spese che non producono le conversioni desiderate. |
| CPC elevato per il traffico del brand | [!UICONTROL Campaign], [!UICONTROL Ad Group] o [!UICONTROL Keyword] | [!UICONTROL CPC] `>` *X* E nome `contains "brand"`<br>Finestra: [!UICONTROL Last 7 Days]. Sostituisci la condizione del nome con la convenzione di denominazione del brand o con una condizione di classificazione dell’etichetta disponibile. | Identifica l’aumento dei costi di clic per il traffico del tuo marchio. Utilizza una convenzione o un’etichetta di denominazione che distingua in modo affidabile il traffico del brand. |
| Clic con parole chiave senza conversioni | [!UICONTROL Keyword] | [!UICONTROL Clicks] `>` *X* E *Conversioni* `= 0`<br>Finestra: [!UICONTROL Last 7 Days]. | Identifica le parole chiave che attraggono i clic senza produrre le conversioni desiderate. |
| Impression delle parole chiave senza clic | [!UICONTROL Keyword] | [!UICONTROL Impressions] `>` *X* E [!UICONTROL Clicks] `= 0`<br>Finestra: [!UICONTROL Last 7 Days]. | Identifica le parole chiave con esposizione ma senza attività di click-through. |
| Impression degli annunci senza costi | [!UICONTROL Ad] | [!UICONTROL Impressions] `>` *X* E [!UICONTROL Cost] `= 0`<br>Finestra: [!UICONTROL Last 7 Days]. | Identifica gli annunci con impression ma senza costi registrati. Rivedi i clic e il tasso di click-through per valutare il coinvolgimento. |
| Campagne attive senza spesa | [!UICONTROL Campaign] | [!UICONTROL Status] `= active` E [!UICONTROL Cost] `= 0`<br>Finestra: [!UICONTROL Yesterday]. | Identifica l’inattività imprevista. Esamina la consegna, le approvazioni, i budget, la fatturazione e la sincronizzazione dei dati come appropriato. |
| Campagne attive senza conversioni | [!UICONTROL Campaign] | [!UICONTROL Status] `= active` E *Conversioni* `= 0`<br>Finestra: [!UICONTROL Yesterday] o [!UICONTROL Last 7 Days] per campagne con volume di conversione inferiore. | Identifica possibili problemi di consegna, sito o tracciamento. Rivedi il traffico e il volume di conversione normale prima di trarre conclusioni. |
| Basso rapporto istanze-clic di Adobe Analytics | [!UICONTROL Campaign] | Rapporto istanze-clic `< 0.5` E [!UICONTROL Clicks] `> 0`<br>Finestra: [!UICONTROL Yesterday]. Creare innanzitutto una metrica numerica personalizzata per `instances / clicks` utilizzando la metrica di [!DNL Analytics] istanze disponibile. | Segnala un rapporto inferiore al 50% per l’indagine. Utilizza il nome effettivo della metrica importata e verifica che la metrica personalizzata sia disponibile come condizione di avviso. |
| Nessuna visualizzazione di pagina Adobe Analytics | [!UICONTROL Campaign] | Visualizzazioni pagina `= 0`<br>Finestra: [!UICONTROL Yesterday]. Richiede una metrica di visualizzazione pagina [!DNL Analytics] importata disponibile come condizione di avviso. | Identifica le campagne senza visualizzazioni di pagina registrate. Esamina il traffico e la disponibilità dei dati per distinguere l’inattività da un possibile sito o problema di tracciamento. |
| Campagne attive senza un portfolio | [!UICONTROL Campaign] | [!UICONTROL Status] `= active` E [!UICONTROL Portfolio] `=` [!UICONTROL unassigned]. | Identifica le campagne che potrebbero dover essere assegnate a un portfolio. Verificare se l&#39;assenza di un&#39;assegnazione è intenzionale. |
| Campagne attive senza etichetta | [!UICONTROL Campaign] | [!UICONTROL Status] `= active` E classificazione etichetta `=` [!UICONTROL unassigned]. Richiede che la colonna di classificazione e l’operatore siano disponibili. | Identifica le etichette mancanti che possono causare segmentazione incompleta nei rapporti. Crea un modello separato per ogni classificazione da controllare in modo indipendente. |

Per gli esempi che utilizzano conversioni o metriche [!DNL Analytics], tenere conto dei normali ritardi di reporting e attribuzione durante la scelta della finestra dati e del tempo di notifica. Un avviso identifica le condizioni corrispondenti; non stabilisce la causa di un problema.

## Visualizzazione [!UICONTROL Custom Alerts]

Per aprire il pannello [!UICONTROL Custom Alerts], fai clic su ![Avviso personalizzato](/help/search-social-commerce/assets/custom-alert.png "Avviso personalizzato") in alto a destra.

Il pannello [!UICONTROL Custom Alerts] include la visualizzazione [!UICONTROL Alert Templates], che elenca tutti i modelli di avviso creati per l&#39;account e da cui è possibile creare, modificare, mettere in pausa, riattivare ed eliminare i modelli di avviso. Nella visualizzazione [!UICONTROL Triggered Alerts] sono elencate le istanze di avviso generate.

## Azioni disponibili

* [Visualizza avvisi attivati](#alert-view)

* [Visualizzare modelli di avvisi personalizzati](#alert-template-view)

* [Creare un modello di avviso personalizzato](#alert-template-create)

* [Modificare un modello di avviso personalizzato](#alert-template-edit)

* [Mettere in pausa un modello di avviso personalizzato](#alert-template-pause)

* [Attivare un modello di avviso personalizzato](#alert-template-activate)

* [Eliminare un modello di avviso personalizzato](#alert-template-delete)

<!-- Not available as of 5/22:  * [Export data for triggered alerts](#alert-export-data) -->

## Visualizza avvisi attivati {#alert-view}

1. In alto a destra, fare clic su ![Avviso personalizzato](/help/search-social-commerce/assets/custom-alert.png "Avviso personalizzato").

1. Fare clic sulla scheda **[!UICONTROL Triggered Alerts]**.

1. (Facoltativo) Filtra l’elenco per includere avvisi per un tipo di entità specifico o cerca una stringa di testo all’interno del nome del modello. Nelle query di ricerca non viene fatta distinzione tra maiuscole e minuscole.

## Visualizzare modelli di avvisi personalizzati {#alert-template-view}

1. Nell&#39;angolo superiore destro di qualsiasi pagina, fare clic su ![Avviso personalizzato](/help/search-social-commerce/assets/custom-alert.png "Avviso personalizzato"), che si apre nella scheda [!UICONTROL Alert Templates].

1. (Facoltativo) Filtra l’elenco per includere avvisi per un tipo di entità specifico o cerca una stringa di testo all’interno del nome del modello. Nelle query di ricerca non viene fatta distinzione tra maiuscole e minuscole.

1. (Facoltativo) Per visualizzare tutti i criteri per un modello di avviso, fare clic sul numero di criteri (ad esempio ![Pulsante Criteri di avviso personalizzati di esempio](/help/search-social-commerce/assets/custom-alert-criteria.png "Pulsante Criteri di avviso personalizzati di esempio").

## Creare un modello di avviso personalizzato {#alert-template-create}

I nuovi modelli di avviso hanno lo stato &quot;[!UICONTROL Active]&quot;.

1. Effettuare una delle seguenti operazioni:

   * In alto a destra, fare clic su ![Avviso personalizzato](/help/search-social-commerce/assets/custom-alert.png "Avviso personalizzato") > **[!UICONTROL Create Custom Alert]**.

   * In alto a destra, fare clic su ![Avviso personalizzato](/help/search-social-commerce/assets/custom-alert.png "Avviso personalizzato") > **[!UICONTROL View Custom Alerts]**, che consente di aprire la scheda [!UICONTROL Alert Templates]. Fare clic su **[!UICONTROL Create Alert]**.

1. Nel modulo [!UICONTROL Create Custom Alert], specificare le [impostazioni di avviso](#alert-template-settings): **[!UICONTROL Alert name]**, **[!UICONTROL What entity to monitor?]**, **[!UICONTROL Alert me when]**, **[!UICONTROL Data Window]** e **[!UICONTROL Notify me]**.

1. Fare clic su **[!UICONTROL Create Alert]**.

## Modificare un modello di avviso personalizzato {#alert-template-edit}

1. In alto a destra, fai clic su ![Avviso personalizzato](/help/search-social-commerce/assets/custom-alert.png "Avviso personalizzato") > **[!UICONTROL View Custom Alerts]**, che si apre sulla scheda [!UICONTROL Alert Templates].

1. (Facoltativo) Filtra l’elenco per includere avvisi per un tipo di entità specifico o cerca una stringa di testo all’interno del nome del modello. Nelle query di ricerca non viene fatta distinzione tra maiuscole e minuscole.

1. Accanto al nome del modello, fare clic su ![Modifica](/help/search-social-commerce/assets/edit-new.png "Modifica").

1. Nel modulo [!UICONTROL Edit Custom Alert], modificare le [impostazioni degli avvisi](#alert-template-settings), inclusi **[!UICONTROL Alert name]** e le impostazioni in **[!UICONTROL Alert me when]**, **[!UICONTROL Data Window]** e **[!UICONTROL Notify me]**.

   Non è possibile modificare il tipo di entità monitorata durante la modifica di un modello di avviso.

1. Fare clic su **[!UICONTROL Update Alert]**.

## Mettere in pausa un modello di avviso personalizzato {#alert-template-pause}

1. In alto a destra, fai clic su ![Avviso personalizzato](/help/search-social-commerce/assets/custom-alert.png "Avviso personalizzato") > **[!UICONTROL View Custom Alerts]**, che si apre sulla scheda [!UICONTROL Alert Templates].

1. (Facoltativo) Filtra l’elenco per includere avvisi per un tipo di entità specifico o cerca una stringa di testo all’interno del nome del modello. Nelle query di ricerca non viene fatta distinzione tra maiuscole e minuscole.

1. Nella riga del modello, selezionare *[!UICONTROL Paused]*.

## Attivare un modello di avviso personalizzato {#alert-template-activate}

1. In alto a destra, fai clic su ![Avviso personalizzato](/help/search-social-commerce/assets/custom-alert.png "Avviso personalizzato") > **[!UICONTROL View Custom Alerts]**, che si apre sulla scheda [!UICONTROL Alert Templates].

1. (Facoltativo) Filtra l’elenco per includere avvisi per un tipo di entità specifico o cerca una stringa di testo all’interno del nome del modello. Nelle query di ricerca non viene fatta distinzione tra maiuscole e minuscole.

1. Nella riga del modello, selezionare *[!UICONTROL Active]*.

## Eliminare un modello di avviso personalizzato {#alert-template-delete}

È possibile eliminare solo i modelli di avviso creati.

1. In alto a destra, fai clic su ![Avviso personalizzato](/help/search-social-commerce/assets/custom-alert.png "Avviso personalizzato") > **[!UICONTROL View Custom Alerts]**, che si apre sulla scheda [!UICONTROL Alert Templates].

1. (Facoltativo) Filtra l’elenco per includere avvisi per un tipo di entità specifico o cerca una stringa di testo all’interno del nome del modello. Nelle query di ricerca non viene fatta distinzione tra maiuscole e minuscole.

1. Nella riga del modello, fai clic su ![Elimina](/help/search-social-commerce/assets/delete-new.png "Elimina").

1. Nella finestra del messaggio di conferma, fare clic su **[!UICONTROL Delete]**.

## Impostazioni del modello di avviso personalizzato {#alert-template-settings}

| Sezione | Parametro | Descrizione |
|--- |--- |--- |
| | [!UICONTROL Alert name] | Nome univoco per l’avviso. Deve contenere almeno cinque caratteri. |
| | [!UICONTROL What entity to monitor?] | (Solo nuovi modelli di avviso) Tipo di entità da valutare: <i>[!UICONTROL Portfolio]</i>, <i>[!UICONTROL Campaign]</i>, <i>[!UICONTROL Ad Group]</i>, <i>[!UICONTROL Keyword]</i>, <i>[!UICONTROL Ad]</i>, <i>[!UICONTROL Account]</i> o <i>[!UICONTROL Product Group]</i>. |
| [!UICONTROL Alert me when] | \[Condizioni definite\] | Condizioni per l&#39;attivazione dell&#39;avviso all&#39;ora specificata in [!UICONTROL Notify me]. Le colonne disponibili variano in base al tipo di entità. Tutte le condizioni vengono unite utilizzando la funzione booleana AND, il che significa che tutte le condizioni specificate devono essere soddisfatte.<ul><li><p>Per definire una condizione, effettuare le seguenti operazioni:</p><ol><li><p>Nel menu [!UICONTROL Select Condition], selezionare un nome di colonna. Facoltativamente, digita una stringa di testo per filtrare i nomi delle colonne.</p></li><li><p>Definisci la condizione nella colonna:</p><ul><li><p>(Condizioni senza campi di input) Fare clic su ![Freccia giù](/help/search-social-commerce/assets/arrow-down-expand.png "Freccia giù") accanto al secondo menu, quindi selezionare le caselle di controllo accanto a ogni valore da includere.</p></li><li><p>(Tutte le altre condizioni con campi di input) Select un operatore dal secondo menu, quindi inserisci il valore applicabile.</p><p>Ad esempio, se hai selezionato la colonna [!UICONTROL Clicks] e desideri restituire solo le righe con più di 100 clic, seleziona [!UICONTROL greater than] e immetti 100 nel campo di input.</p><p>A seconda del tipo di dati, gli operatori disponibili possono includere <i>[!UICONTROL greater than]</i>, <i>[!UICONTROL less than]</i>, <i>[!UICONTROL equals]</i>, <i>[!UICONTROL contains]</i>, <i>[!UICONTROL doesn't contain]</i>, <i>[!UICONTROL starts with]</i>, <i>[!UICONTROL ends with]</i>, <i>[!UICONTROL no value]</i>, <i>[!UICONTROL has value]</i>, <i>[!UICONTROL before]</i>, <i>[!UICONTROL after]</i> o <i>[!UICONTROL no date]</i>.</p><p>Per le metriche numeriche supportate, è inoltre possibile selezionare [!UICONTROL increases by] o [!UICONTROL decreases by] per confrontare le prestazioni tra intervalli di date. Questi operatori non sono disponibili per proprietà quali [!UICONTROL Budget]. Immettere un importo positivo per identificare un aumento o una diminuzione di almeno tale importo e selezionare il [!UICONTROL Date comparison format] descritto di seguito.</p><p>**Nota:** i valori di testo non fanno distinzione tra maiuscole e minuscole. Ad esempio, se si filtra per campagne con &quot;prestito&quot; nel nome, i risultati potrebbero includere &quot;Prestiti al consumo&quot; e &quot;Applicazioni prestito&quot;.</p></li></ul></li></ol></li><li><p>Per aggiungere un&#39;altra condizione, fare clic su [!UICONTROL Add Condition] e definire la condizione nella nuova riga.</p></li><li><p>Per rimuovere una condizione, fare clic su ![Elimina](/help/search-social-commerce/assets/delete.png "Elimina") accanto alla condizione.</p></li></ul> |
| [!UICONTROL Alert me when] | [!UICONTROL Date comparison format] | (Se almeno una condizione utilizza [!UICONTROL increases by] o [!UICONTROL decreases by]) Come esprimere la modifica tra il periodo selezionato e il periodo di confronto:<ul><li><i>[!UICONTROL Variance(#)]</i> (impostazione predefinita): esprime la modifica come valore numerico. I valori della condizione di confronto mostrano un suffisso #.</li><li><i>[!UICONTROL Percentage(%)]</i>: Esprimere la modifica come percentuale. I valori della condizione di confronto mostrano un suffisso %.</li></ul>Il formato selezionato si applica a tutte le metriche che utilizzano il confronto delle date nell’avviso. Non influisce su altre condizioni. La modifica del formato non comporta la conversione dei valori immessi. Rivedere e regolare i valori delle condizioni di confronto in base alle esigenze. |
| [!UICONTROL Data Window] | [!UICONTROL Select date range] | L’intervallo di date continuo per il quale valutare le condizioni per l’avviso. Le metriche vengono valutate in forma aggregata nell’intervallo di date. Select un predefinito, da *[!UICONTROL Yesterday]* a *[!UICONTROL Last 180 Days]*, oppure selezionare *[!UICONTROL Custom]* per specificare un offset [!UICONTROL Window length] e [!UICONTROL Starting from]. Le finestre personalizzate sono intervalli relativi, non date di calendario fisse e vengono spostate in avanti durante l&#39;esecuzione dell&#39;avviso.<br><br>Per le condizioni che utilizzano [!UICONTROL increases by] o [!UICONTROL decreases by], Cerca, Social e Commerce seleziona automaticamente il periodo di confronto immediatamente precedente della stessa lunghezza. Ad esempio, confronta [!UICONTROL Last 7 Days] con [!UICONTROL Previous 7 Days]. Una finestra personalizzata di sette giorni viene confrontata con i sette giorni immediatamente precedenti quella finestra. |
| [!UICONTROL Data Window] | [!UICONTROL Window length] | (Quando è selezionato [!UICONTROL Custom]) Il numero di giorni nell&#39;intervallo continuo. Immettere un numero intero di almeno 1. Il valore iniziale è di 7 giorni. |
| [!UICONTROL Data Window] | [!UICONTROL Starting from] | (Quando è selezionato [!UICONTROL Custom]) Offset, espresso in giorni, utilizzato per posizionare l&#39;intervallo continuo. Immettere un numero intero di almeno 1. Il valore iniziale è 1 giorno. Esamina l’intervallo calcolato mostrato sotto i campi della finestra personalizzata. I valori salvati vengono ripristinati quando si modifica il modello di avviso. |
| [!UICONTROL Notify me] | [!UICONTROL Trigger frequency] | La frequenza con cui l’avviso controlla le condizioni specificate e, quando tutte le condizioni sono soddisfatte, invia notifiche e-mail. Select [!UICONTROL Daily], [!UICONTROL Weekly] o [!UICONTROL Every month], quindi selezionare il giorno e l&#39;ora applicabili. **Nota:** questo valore non influisce sul periodo di valutazione. |
| [!UICONTROL Notify me] | [!UICONTROL Email Recipients] | (Modificabile solo dal creatore del modello di avviso; sola lettura per tutti gli altri utenti) Utenti di ricerca, social network e Commerce registrati a cui inviare notifiche quando viene attivato un avviso. Per impostazione predefinita, viene selezionato il nome dell’account utente. Facoltativamente, aggiungi o rimuovi utenti con accesso ai dati dell’inserzionista.<br><br>Se l&#39;avviso include fino a 1000 record, al messaggio di posta elettronica viene allegata una versione CSV dell&#39;avviso. |

<!-- Confirm the intended Starting from offset before adding a dated example. The current UI derives the window start by adding Window length and Starting from, rather than treating Starting from as the window's ending date. -->

<!--

Not available as of 5/22:

## Export data for triggered alerts {#alert-export-data}

You can export data for a triggered alert or data for the most recently triggered alert for an alert template as a [!DNL Microsoft Excel] workbook ([XLS](/help/search-social-commerce/glossary.md#w-x) file), a tab-separated values ([TSV](/help/search-social-commerce/glossary.md#s-t)) file, or a comma-separated values ([CSV](/help/search-social-commerce/glossary.md#c-d)) file. Downloadable reports are available for ten days after the alert is triggered and are then automatically deleted.

1. Do either of the following:

   * (To export data for the most recently triggered alert for an alert template) In the upper right, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert") > **[!UICONTROL View Custom Alerts]**, which opens to the [!UICONTROL Alert Templates] tab.

   * (To export data for a specific triggered alert) In the upper right, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert"). Click **[!UICONTROL Triggered Alerts]**.

1. In the [!UICONTROL Export] column next to the template or report name, click the name of a format, and then open or save the file according to your browser's normal procedure:

   * **[!UICONTROL XLS]:** For an [!DNL Excel] workbook with a single worksheet (XLS). The report includes one worksheet, labeled at the top with the parameters, with one row for each included component when data for the component is available. Rows with no data are omitted. Basic reports include a total for each numeric column.

   * **[!UICONTROL TSV]:** For a TSV file. The report includes the parameters and one row for each included component.

   * **[!UICONTROL CSV]:** For a CSV file. The report includes the parameters and one row for each included component.

-->
