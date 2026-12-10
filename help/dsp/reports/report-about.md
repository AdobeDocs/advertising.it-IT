---
title: Informazioni sui rapporti personalizzati
description: Scopri le opzioni per la creazione manuale di rapporti personalizzati o l’utilizzo di modelli di rapporto preconfigurati.
feature: DSP Custom Reports
exl-id: 321062f3-754b-4379-9587-003862c4221b
TQID: 'https://experienceleague.adobe.com/s4EiBrtWrkDbweibjuPa7KAv4s8pMtbLYEG-CEeXBdY'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
  - id: a8f4be51-fec2-5e52-b41e-a611c28e444c
    internal-label: DSP Custom Reports
subfeature_v2:
  - id: cc3b7f3c-58f0-4ba4-b808-391002930fd4
    internal-label: Custom reports
  - id: d9510790-d834-436d-8423-8d69cd50464a
    internal-label: Ads
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 8731ed75ef127c285618a232d247df931d0b7bcf
workflow-type: tm+mt
source-wordcount: '1760'
ht-degree: 0%
---
# Informazioni sui rapporti personalizzati

I rapporti personalizzati ti consentono di personalizzare i dati dei rapporti utilizzando le dimensioni della campagna (ad esempio inserzionista, posizionamento, siti o geos) e le metriche che ti interessano di più. Puoi effettuare le seguenti operazioni:

* Configurare i rapporti sulle prestazioni delle campagne a livello granulare.

* Scegli uno dei modelli di rapporto preconfigurati e, facoltativamente, personalizzali ulteriormente.

Puoi generare i rapporti una volta o pianificarli su base giornaliera, settimanale o mensile alle 03:00 nel fuso orario specificato in base a criteri specifici, ad esempio ogni 15 giorni o il 1° di ogni mese. Una volta generato un report, puoi scaricarlo da [!UICONTROL Reports] > [!UICONTROL Custom Reports] o da [destinazioni report](/help/dsp/reports/report-destinations/report-destination-about.md) collegate dei seguenti tipi:

* [!DNL Amazon Simple Storage Service] ([!DNL S3])
* FTP
* SSL FTP <!-- (in beta) -->
* [!DNL Google Sheets]
* SFTP

>[!NOTE]
>
>È inoltre possibile visualizzare i dati on-demand a tutti i livelli di una campagna (campagna, pacchetto, posizionamento o annuncio) [nella visualizzazione gestione campagne pertinente](/help/dsp/campaign-management/reports/campaign-reports-about.md).

## Tipi di rapporti disponibili

* **[!UICONTROL Custom]:** Questo report è un modello vuoto che è possibile utilizzare per creare un report personalizzato utilizzando la maggior parte delle dimensioni e delle metriche. I report [!UICONTROL Conversion], [!UICONTROL Device], [!UICONTROL Geo] e [!UICONTROL Site] sono varianti di questo modello con colonne e dimensioni preselezionate per i rispettivi casi d&#39;uso.

* Modelli di rapporto preconfigurati

  * **[!UICONTROL All-in Cost]**: (solo per gli inserzionisti con Advertising Creative e Advertising DSP) usa questo rapporto per vedere quanto spesa Advertising DSP è stata attribuita al servizio di annunci per Adobe Creative. Puoi visualizzare dati creativi, di attributo, di destinazione e di altro tipo a livello di campagna, pacchetto, posizionamento e annuncio.

  * **[!UICONTROL Billing]:** Utilizzare questo report per comprendere le metriche di fatturazione chiave, ad esempio le metriche di spesa per la fatturazione dei contenuti multimediali, per campagna. Puoi visualizzare i dettagli per data e in base agli attributi di ciascun pacchetto, volo del pacchetto, posizionamento, segmento, feed o dispositivo incluso. I dati non sono disponibili per i posizionamenti mirati agli ID universali.

    >[!NOTE]
    >
    >Questo rapporto si basa sui segmenti a cui sono attribuite le impression. Quando a un utente o a un dispositivo viene trasmessa un’impression che appartiene a più segmenti, a un solo segmento viene attribuita l’impression e la spesa si somma al totale effettivo (fatturato).

  * **[!UICONTROL Content]:** Utilizza questo report per comprendere la distribuzione delle impression e altre metriche in base a dimensioni di contenuto specificate (come genere, qualità della produzione e valutazione dei contenuti) in modo da ottimizzare il targeting e garantire la sicurezza del brand. Oltre alle dimensioni di contenuto, il rapporto include la maggior parte delle dimensioni, delle metriche e dei filtri standard. I dati per dimensione contenuto sono disponibili per [!DNL FreeWheel], [!DNL Index], [!DNL Magnite], [!DNL Microsoft], [!DNL Nexxen], [!DNL Pubmatic], [!DNL Sharethrough] e [!DNL Triplelift]. Gli editori trasmettono i segnali di contenuto durante il flusso di lavoro, in base alla disponibilità.

  * **[!UICONTROL Conversion]:** Utilizza questo rapporto per comprendere le prestazioni delle campagne in base alle metriche di conversione acquisite tramite il tracciamento delle conversioni di Adobe Advertising. Questo rapporto include l’attribuzione multi-touch.

  * **[!UICONTROL Custom Creative]:** (solo per gli inserzionisti con Advertising Creative) utilizza questo rapporto per monitorare le prestazioni nelle esperienze pubblicitarie Advertising Creative.

  * **[!UICONTROL Device]:** Utilizzare questo modello precompilato per visualizzare le metriche chiave per le dimensioni relative al dispositivo.

  * **[!UICONTROL DSP Self-Attributed Conversions]:** Utilizzare questo report per visualizzare il contributo di Advertising DSP alle conversioni, inclusi i percorsi di clienti in cui DSP ha svolto un ruolo ma un contatto successivo (ad esempio un clic di ricerca di Adobe Advertising) ha ricevuto il credito dell&#39;ultimo clic in altri report. Per ulteriori informazioni, consulta &quot;[Domande frequenti sui report personalizzati](/help/dsp/reports/faq-reports.md)&quot;.

    **Importante:** questo report non modifica la metodologia di attribuzione o l&#39;attribuzione esistente nei report di Adobe Analytics. Fornisce una visualizzazione complementare specifica di DSP del contributo di conversione.

  * **[!UICONTROL Frequency (by Impression)]:** Utilizzare questo report per comprendere la distribuzione delle impression mostrate a visualizzatori univoci (ad esempio, quanti visualizzatori univoci hanno visto una impression, due impression, tre impression e così via). I dati sono disponibili per posizionamento o campagna.

    >[!NOTE]
    >
    >* I dati sono disponibili dopo il 1° marzo 2019.
    >* La frequenza è stimata sulla base di un campionamento di dati.
    >* Per alcuni inventari, gli editori non trasmettono un identificatore di dispositivo, impedendo così il tracciamento della frequenza. Questo rapporto include solo le impression per le quali era disponibile un identificatore di dispositivo.

  * **[!UICONTROL Frequency (by App/Site)]:** Utilizza questo report per comprendere la portata degli annunci per app o sito. Puoi anche vedere quanti utenti univoci gli annunci hanno raggiunto solo tramite un’app o un sito particolare (&quot;utenti univoci distinti&quot;).

    >[!NOTE]
    >
    >* I dati sono disponibili dopo il 15 novembre 2018.
    >* Per alcuni inventari privati, gli editori non trasmettono un identificatore di dispositivo, impedendo così il tracciamento della frequenza.

  * **[!UICONTROL Geo]**: utilizzare questo modello precompilato per visualizzare le metriche chiave per dimensioni geografiche.

  * **[!UICONTROL Household Conversions]:** Utilizzare questo report per visualizzare le conversioni view-through a livello di famiglia in base all&#39;indirizzo IP anziché a livello di dispositivo/cookie. Utilizza le informazioni per misurare e ottimizzare le prestazioni della campagna. Per ulteriori informazioni, consulta &quot;[Domande frequenti sui report personalizzati](/help/dsp/reports/faq-reports.md)&quot;. I dati non sono disponibili per i posizionamenti mirati agli ID universali. [!DNL Google Sheets] destinazioni non sono supportate per questo tipo di report.

  * **[!UICONTROL Household Reach & Frequency]:** Utilizzare questo report per visualizzare impression, portata e frequenza per una singola dimensione in più formati di annunci a livello di famiglia in base all&#39;indirizzo IP, anziché a livello di dispositivo/cookie. Utilizza le informazioni per ottimizzare il mix di contenuti multimediali, migliorare le prestazioni e identificare opportunità di portata incrementale. Per ulteriori informazioni, consulta &quot;[Domande frequenti sui report personalizzati](/help/dsp/reports/faq-reports.md)&quot;. I dati non sono disponibili per i posizionamenti mirati agli ID universali.

  * **[!UICONTROL Margin]:** Utilizzare questo report per visualizzare le metriche di margine, profitto e altre metriche di spesa chiave per campagna o posizionamento. I dati non sono disponibili per i posizionamenti mirati agli ID universali.

  * **[!UICONTROL Path to Conversion]:** Utilizza questo rapporto per identificare come ottimizzare i budget e personalizzare gli annunci in base alle sequenze di interazione degli annunci con prestazioni migliori. Il rapporto mostra la sequenza di punti di interazione nella stessa famiglia che conducono a ciascuna delle metriche di conversione selezionate nell’intervallo di dati specificato. Il rapporto utilizza un periodo di lookback specificato tra la prima interazione e una conversione e può includere una dimensione:

    * [!UICONTROL Channel Assist Type]: mostra come i seguenti canali di marketing hanno assistito il processo di conversione: [!UICONTROL Audio Impression], [!UICONTROL CTV Impression], [!UICONTROL Display Click], [!UICONTROL Display Impression], [!UICONTROL Native Click], [!UICONTROL Native Impression], [!UICONTROL Search Click], [!UICONTROL Video Click] o [!UICONTROL Video Impression].

    * [!UICONTROL Campaign ID] o [!UICONTROL Campaign Name]: mostra quali campagne hanno supportato il processo di conversione.

    * [!UICONTROL Ad ID] o [!UICONTROL Ad Name] mostra quali annunci DSP hanno generato conversioni.

    * [!UICONTROL Ad ID & Paid Keyword (SSC)] o [!UICONTROL Ad Name & Paid Keyword (SSC)] mostra quali parole chiave Search, Social e Commerce hanno dato luogo a conversioni.

    Le colonne del report includono &quot;[!UICONTROL Event #1]&quot; fino a &quot;[!UICONTROL Event #10],&quot;[!UICONTROL Path Length],&quot; &quot;% \&lt;Nome metrica di conversione 1\>,&quot; &quot;% \&lt;Nome metrica di conversione 2\>&quot; e così via.

    Sono inclusi fino ai 10 punti di interazione più recenti. Le righe del percorso sono ordinate in base al numero di conversioni.

    Per un confronto tra questo report e i report creati da [!DNL Advanced Measurement Services] e Adobe Analytics, vedi &quot;[Domande frequenti sui report personalizzati](/help/dsp/reports/faq-reports.md).&quot;

  * **[!UICONTROL Path Length]:** Utilizzare questo report per tenere traccia del numero di punti di interazione utente necessari per le conversioni nel tempo in modo da poter scegliere la frequenza ottimale dell&#39;annuncio. Il rapporto mostra il numero di conversioni per lunghezza del percorso (punti di interazione), ad esempio quante conversioni si sono verificate dopo che gli utenti avevano avuto una sola interazione con un annuncio, due interazioni con un annuncio e così via. Il rapporto può includere dati per più metriche di conversione e utilizza un periodo di lookback specifico tra la prima interazione e una conversione. Le colonne del report includono &quot;[!UICONTROL Path Length]&quot;, &quot;[!UICONTROL Number of] \&lt;Nome metrica di conversione 1\>,&quot; &quot;% \&lt;Nome metrica di conversione 1\>,&quot; \&lt;Nome metrica di conversione 2\>,&quot; &quot;% \&lt;Nome metrica di conversione 2\>&quot; e così via.

    I dati vengono visualizzati per ogni lunghezza di percorso fino a 10; i dati per lunghezze di percorso superiori a 10 vengono raggruppati.

  * **[!UICONTROL Segment]:** Utilizza questo modello precompilato per valutare le prestazioni per segmento di pubblico di destinazione. Il rapporto include il nome, la descrizione e la chiave del segmento, nonché il nome del provider del segmento. Puoi includere le metriche di conversione e i dati di obiettivo personalizzati, ma non la frequenza o altre metriche a livello domestico.

    >[!NOTE]
    >* Se un’impression corrisponde a più segmenti, l’impression e tutte le relative metriche standard, di spesa e di prestazioni vengono attribuite a ciascun segmento corrispondente. Le metriche per le righe del segmento combinato potrebbero essere superiori ai totali della campagna.
    >* Le metriche di conversione e i dati di obiettivo personalizzati per i segmenti sono disponibili dopo il 2 agosto 2019. Tutti gli altri dati per i segmenti sono disponibili a partire dal 1° giugno 2018.

  * **[!UICONTROL Site]:** Per impostazione predefinita, include le metriche standard, la spesa netta totale dei supporti e la spesa netta totale fatturabile per sito.

  * **[!UICONTROL Time to Conversion]:** Utilizza questo report per determinare l&#39;intervallo di lookback di attribuzione ottimale e per identificare le campagne con tempi di conversione più lunghi, che potrebbero trarre vantaggio dal retargeting. Il rapporto mostra il numero di conversioni per il periodo di tempo in giorni dall’ultima interazione (esposizione dell’annuncio o clic) alla conversione. Il rapporto può includere dati per più metriche di conversione e utilizza un periodo di lookback specifico tra la prima interazione e una conversione. Le colonne del report includono &quot;[!UICONTROL Time Taken (in days)]&quot;, &quot;[!UICONTROL Number of] \&lt;Nome metrica di conversione 1\>,&quot; &quot;% \&lt;Nome metrica di conversione 1\>,&quot; \&lt;Nome metrica di conversione 2\>,&quot; &quot;% \&lt;Nome metrica di conversione 2\>&quot; e così via. Le conversioni che richiedono più tempo del periodo di lookback sono raggruppate insieme in una riga (ad esempio, se il report utilizza un periodo di lookback di 30 giorni, tutte le conversioni che richiedono più di 30 giorni per essere eseguite vengono raggruppate insieme in una riga con un valore &quot;[!UICONTROL Time Taken (in days)]&quot; di &quot;30+&quot;).

## Reporting tra account {#cross-account-reporting}

Qualsiasi organizzazione con più account DSP può facoltativamente abilitare i dati tra account diversi nei rapporti personalizzati, in base alle esigenze dell’organizzazione. Ad esempio, puoi concedere all’account A l’accesso ai dati dell’account B e all’account B l’accesso ai dati dell’account C (ma non dell’account A). Per abilitare e configurare questa funzione, contatta il team del tuo account Adobe.

Una volta abilitata la funzionalità per la tua organizzazione, puoi [filtrare](report-settings.md) uno qualsiasi dei seguenti tipi di report per account: [!UICONTROL Custom], [!UICONTROL Site], [!UICONTROL Segment], [!UICONTROL Geo], [!UICONTROL Device], [!UICONTROL Frequency (by Impression)] e [!UICONTROL Conversion].

Le impostazioni dell&#39;account in [!UICONTROL Settings] > [!UICONTROL Account] indicano a) gli altri account i cui dati sono disponibili per il tuo account e b) gli altri account che possono accedere ai dati del tuo account.

## Visualizzazione [!UICONTROL Custom Reports]

[!UICONTROL Reports] > [!UICONTROL Custom Reports] elenca i tuoi rapporti esistenti, inclusi quelli generati, quelli pianificati per la generazione futura e quelli non riusciti. La colonna &quot;[!UICONTROL Report Run]&quot; mostra le date di attivazione del report a partire dal 22 agosto 2024. Per impostazione predefinita, sono elencati tutti i rapporti non archiviati creati dall’utente, con il più recente in cima. Puoi filtrare ulteriormente l’elenco in base allo stato, sia che il rapporto sia ricorrente o occasionale, al tipo di rapporto, al tipo di destinazione e al creatore del rapporto.

Puoi creare nuovi rapporti personalizzati, modificare quelli esistenti o duplicarli per creare nuovi rapporti, eseguire immediatamente i rapporti, scaricare qualsiasi istanza di rapporto degli ultimi quattro mesi ed eliminare i rapporti.

## Stati dei rapporti {#custom-report-status}

* **[!UICONTROL Yet to start]:** Il report non è mai stato eseguito.

* **[!UICONTROL Report generating]:** Il report è in fase di creazione.

* **[!UICONTROL Ready to download]:** (solo report ricorrenti) Una o più istanze del report sono disponibili per il download e sono pianificate più istanze del report.

* **[!UICONTROL Failed]:** Il processo di report non è riuscito. Per vedere il motivo per cui singole istanze di report non sono riuscite per una riga di report, fare clic su ![freccia GIÙ](/help/dsp/assets/chevron-down.png "freccia GIÙ") accanto a [!UICONTROL Download]. I processi di report non riusciti sono indicati da un&#39;icona di errore (![indicatore di errore](/help/dsp/assets/indicator-critical.png "indicatore di errore")). Per una descrizione dell’errore, posiziona il cursore sull’icona.

* **[!UICONTROL Completed]:** Per i report non ricorrenti, il report è completato. Per i rapporti ricorrenti, tutte le istanze di rapporto sono completate. Puoi scaricare tutti i rapporti completati negli ultimi quattro mesi.

* **[!UICONTROL Archived]:** Il report è archiviato e non può essere eseguito. Questo stato viene impostato quando la generazione del rapporto non riesce più volte per un rapporto. Al momento non è possibile impostare questo stato dall’interfaccia utente.

>[!MORELIKETHIS]
>
>* [Crea un report personalizzato](/help/dsp/reports/report-create.md)
>* [Scarica un report personalizzato](/help/dsp/reports/report-download.md)
>* [Impostazioni report personalizzati](/help/dsp/reports/report-settings.md)
>* [Domande frequenti sui report personalizzati](/help/dsp/reports/faq-reports.md)
>* [Tipi di report sulle prestazioni nelle visualizzazioni di gestione delle campagne](/help/dsp/campaign-management/reports/campaign-reports-about.md)
>* [Colonne report disponibili](/help/dsp/reports/report-columns.md)
>* [Informazioni sulle destinazioni dei report](/help/dsp/reports/report-destinations/report-destination-about.md)
>* [Utilizzare dati report personalizzati in Google Data Studio](/help/dsp/reports/report-google-data-studio.md)
