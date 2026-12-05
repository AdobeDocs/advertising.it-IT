---
title: Consigli basati sulle prestazioni per gli annunci standard
description: Rivedi e scarica i consigli basati sulle prestazioni in Adobe Advertising Creative, genera varianti di annunci HTML5 flessibili e assegna nuovi annunci alle esperienze.
feature: Creative Experiences
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: d0d9f2ed-c163-44e1-97a1-4ace121416b8
    internal-label: Creative
subfeature_v2:
  - id: f1a0ef49-c5d6-4fdf-b0dc-ae6685afe30b
    internal-label: Creative experiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: f89723691b6140a47782006518a8d49f1598ca09
workflow-type: tm+mt
source-wordcount: '1202'
ht-degree: 0%
---
# Consigli basati sulle prestazioni per gli annunci standard

*funzionalità Beta*

La funzionalità **[!UICONTROL Recommendations]** offre suggerimenti per la modifica di singoli elementi dell&#39;annuncio, ad esempio titoli, CTA e immagini di sfondo, negli annunci standard utilizzati nelle esperienze. Rivedi i consigli e il loro impatto previsto sugli indicatori di prestazioni chiave (KPI, Key Performance Indicators), quindi utilizza [!UICONTROL Ad Variations Generator] per creare nuove varianti di creative di display HTML5 flessibili idonee.

I consigli aiutano a decidere quale contenuto pubblicitario modificare. Non modificano automaticamente gli annunci esistenti né sostituiscono le [impostazioni di rotazione e ottimizzazione creative](experience-about.md#ad-serving-and-optimization) che determinano quali annunci vengono distribuiti.

>[!NOTE]
>
>L’impatto previsto è una stima, non una garanzia di migliori prestazioni della campagna.

## Disponibilità {#availability}

La funzionalità **[!UICONTROL Recommendations]** deve essere abilitata per il tuo account. La colonna **[!UICONTROL Recommendations]** è disponibile sia nelle viste a schede che in quelle a tabella di **[!UICONTROL Experiences]** per gli utenti con accesso alla funzione, indipendentemente dal fatto che **[!UICONTROL Metrics]** sia abilitato o meno.

La generazione di annunci basata su consigli è disponibile per le creatività flessibili dei display HTML5. Per un’esperienza con il targeting dell’albero decisionale, il bundle selezionato deve contenere almeno una creatività flessibile. Per un’esperienza senza targeting della struttura decisionale, la creatività selezionata deve essere flessibile.

Puoi rivedere i consigli per altre creatività standard quando sono disponibili, ma non puoi aprire il generatore basato su consigli per una selezione che non contiene creatività flessibili. I consigli per annunci dinamici non sono attualmente supportati.

## Visualizza consigli {#view-recommendations}

1. Nel menu principale, fare clic su **[!UICONTROL Creative]** > **[!UICONTROL Experiences]**.

1. Nella colonna **[!UICONTROL Recommendations]** per l&#39;esperienza, fai clic sull&#39;icona delle informazioni.

   Il riepilogo mostra il numero totale di consigli, i conteggi **[!UICONTROL Addressed]** e **[!UICONTROL Open]** e fino a tre bundle o creatività con i consigli più aperti.

1. Fare clic su **[!UICONTROL View all recommendations]**.

   Viene aperta la visualizzazione Consigli con la scheda **[!UICONTROL Overall]** selezionata. Mostra i conteggi riepilogativi e l’impatto previsto dei KPI, seguiti dai consigli organizzati in base alla struttura dell’esperienza:

   * **Esperienze con targeting nell&#39;albero delle decisioni:** Ogni gruppo **[!UICONTROL Target]** rappresenta un ramo di targeting e contiene righe per i relativi bundle creativi.

   * **Esperienze senza destinazione nell&#39;albero delle decisioni:** Ogni gruppo **[!UICONTROL Tag]** rappresenta un tag annuncio e contiene righe per i relativi creativi.

1. Espandi un bundle o una riga creativa per esaminarne i consigli.

   Ogni riga include il conteggio dei consigli e le metriche delle prestazioni, ad esempio impression, clic, CTR e conversioni click-through e view-through. I consigli includono la modifica suggerita e il previsto incremento, che possono essere visualizzati come una gamma quando i creativi interessati hanno valori di impatto diversi.

1. (Facoltativo) Fai clic su **[!UICONTROL Show more]** accanto a un consiglio troncato per leggere il testo completo. Fare clic su **[!UICONTROL Show less]** per comprimerlo.

>[!NOTE]
>
>Quando un&#39;esperienza non ha consigli aperti, **[!UICONTROL View all recommendations]** è disabilitato. Il riepilogo indica se i consigli non sono ancora disponibili o se sono stati affrontati tutti i consigli.

## Scarica consigli {#download-recommendations}

1. [Aprire la visualizzazione dei consigli](#view-recommendations).

1. Effettuare una delle seguenti operazioni:

   * Per scaricare i consigli nell&#39;esperienza, fai clic su **[!UICONTROL Download]** nell&#39;intestazione.

   * Per scaricare i consigli per un ramo di targeting o un tag annuncio, fai clic sull’icona di download per tale gruppo.

   I consigli vengono scaricati come file CSV.

## Generare varianti di annunci dai consigli {#generate-variations}

### Apri il generatore {#open-generator}

1. [Aprire la visualizzazione dei consigli](#view-recommendations).

1. Accanto al bundle o alla creatività applicabile, fare clic su **[!UICONTROL Apply Recommendations]**.

   [!UICONTROL Ad Variations Generator] si apre con il contesto creativo di origine. Per le esperienze con targeting basato su struttura decisionale, la sessione ha l’ambito del ramo e del bundle di targeting selezionati. Per le esperienze senza targeting con albero decisionale, ha l’ambito del tag annuncio e della creatività selezionati.

   >[!NOTE]
   >
   >Se **[!UICONTROL Apply Recommendations]** è disabilitato, tenere premuto il cursore sul pulsante per visualizzare il motivo. La selezione può non contenere elementi creativi flessibili o i dettagli di targeting necessari per aprire il generatore potrebbero non essere disponibili. Un bundle in pausa da solo non impedisce la generazione di varianti.

### Select e applica consigli {#apply-recommendations}

1. Nel pannello **[!UICONTROL AI Assistant]**, fai clic su **[!UICONTROL Show me all the recommendations]** oppure immetti una richiesta nel campo chat.

   Puoi anche fare clic su **[!UICONTROL Show me recommendations for specific creative]** per avviare una richiesta per un singolo contenuto creativo.

1. Esamina l’elenco di controllo dei consigli. Ogni consiglio mostra l’elemento dell’annuncio, la modifica suggerita, l’impatto dei KPI e le dimensioni interessate. Le varianti non inglesi includono la lingua.

   I consigli con etichetta **[!UICONTROL Out of scope]** sono visibili ma non possono essere selezionati.

1. Controlla le caselle di controllo selezionate e deseleziona i consigli che non desideri applicare. Per impostazione predefinita, i consigli nell’ambito in un nuovo elenco di controllo sono selezionati.

1. Fare clic su **[!UICONTROL Apply selected]**.

   I consigli selezionati vengono inviati all’assistente di IA per generare varianti di annuncio. Esamina i concetti e le varianti risultanti nell’area di lavoro.

1. (Facoltativo) Ottimizza i risultati inviando richieste di follow-up in chat. Per fare riferimento a un concetto o una variante specifica, utilizzare l&#39;azione **[!UICONTROL Add to chat]**.

   Per i controlli di modifica e le aree di lavoro generali, vedere [Gestire gli annunci standard in Creative Studio](/help/creative/creative-studio/creative-studio-manage-standard-ads.md#generate-standard-ads). Nelle sessioni basate su consigli, è possibile eliminare un concetto, ma l&#39;azione **[!UICONTROL Delete]** non è disponibile per le singole varianti. Anche il salvataggio è diverso, come descritto di seguito.

### Fornire suggerimenti per il feedback o il ripristino {#recommendation-feedback}

* Per contrassegnare un consiglio come utile, posiziona il cursore sul consiglio e fai clic sul pulsante con le miniature verso l’alto. Questo registra il feedback, non genera né attiva annunci.

* Per nascondere un consiglio, posiziona il cursore sul consiglio e fai clic sul pulsante con l’icona a discesa. La richiesta viene inviata all’Assistente AI.

* Se in un elenco di controllo vengono visualizzati consigli nascosti con un&#39;azione **[!UICONTROL Restore selected]**, è possibile selezionare i consigli da ripristinare e fare clic su **[!UICONTROL Restore selected]**.

Dopo aver applicato i consigli o inviato un altro messaggio di chat, gli elenchi di controllo precedenti diventano di sola lettura. Utilizza l’elenco di controllo corrente per selezionare i consigli.

## Salvare e assegnare gli annunci generati {#save-and-assign}

>[!IMPORTANT]
>
>Il salvataggio degli annunci generati crea nuovi creativi nella libreria creativa. Non assegna automaticamente i nuovi creativi o bundle all’esperienza. Completa i passaggi di assegnazione e ottimizzazione applicabili di seguito prima di utilizzare i nuovi annunci nell’esperienza.

### Esperienze con il targeting dell’albero decisionale {#save-targeted}

1. Quando si è soddisfatti dei concetti generati, fare clic su **[!UICONTROL Save Standard Ads]** nell&#39;intestazione.

1. Nella finestra di dialogo **[!UICONTROL Save Standard Ads]**:

   * Esaminare **[!UICONTROL Advertiser]** e **[!UICONTROL Creative Library]**. Vengono precompilati dal contesto di origine e non sono modificabili.

   * Select i concetti da salvare e deseleziona quelli che non desideri salvare.

   * Per ogni concetto selezionato, rivedere o modificare **[!UICONTROL Bundle name]** a cui sono allegati i nuovi elementi creativi. I nomi vengono precompilati utilizzando il nome del bundle di origine seguito da `-recommendations-` e da un contatore. Ogni concetto selezionato viene salvato nel relativo bundle denominato.

   * Rivedi o modifica gli URL **[!UICONTROL Name]**, **[!UICONTROL Language]** e click-through di ogni variante.

1. Fare clic su **[!UICONTROL Save Standard Ads]**.

   Le creatività e i bundle vengono salvati nella libreria creativa di origine e si ritorna all&#39;esperienza di origine. Per una struttura decisionale live pubblicata, viene aperta la finestra di dialogo di assegnazione e ottimizzazione del bundle del ramo.

1. Se si apre la finestra di dialogo di assegnazione e ottimizzazione del bundle del ramo:

   1. Nella scheda **[!UICONTROL Assign Bundles]**, seleziona la casella di controllo accanto a ogni nuovo bundle da assegnare.

   1. (Facoltativo) Nella scheda **[!UICONTROL Creative optimisation]**, rivedere o modificare le [impostazioni di rotazione e pianificazione](experience-optimization-scheduling-targeting.md#rotation-settings).

   1. Fare clic su **[!UICONTROL Save]** per salvare le modifiche al ramo.

   Se la finestra di dialogo non si apre, [modifica l&#39;esperienza](experience-edit-targeting.md) in [assegna i bundle](experience-assign-creative-bundles.md) e [configura ottimizzazione e pianificazione](experience-optimization-scheduling-targeting.md). Segui i passaggi di salvataggio e pubblicazione applicabili per l’editor in uso.

### Esperienze senza targeting della struttura decisionale {#save-nontargeted}

1. Quando si è soddisfatti dei concetti generati, fare clic su **[!UICONTROL Save Standard Ads]** nell&#39;intestazione.

1. Nella finestra di dialogo **[!UICONTROL Save Standard Ads]**:

   * Esaminare **[!UICONTROL Advertiser]** e **[!UICONTROL Creative Library]**. Vengono precompilati dal contesto di origine e non sono modificabili.

   * Select i concetti da salvare e deseleziona quelli che non desideri salvare.

   * Rivedi o modifica gli URL **[!UICONTROL Name]**, **[!UICONTROL Language]** e click-through di ogni variante.

1. Fare clic su **[!UICONTROL Save Standard Ads]**.

   Le nuove creatività vengono salvate senza allegare bundle alla libreria creativa di origine e si ritorna al tag annuncio di origine.

1. [Assegna le nuove creatività al tag annuncio](experience-tag-assign-creatives.md), quindi controlla le [impostazioni di pianificazione e ottimizzazione creativa](experience-optimization-scheduling-no-targeting.md).

>[!MORELIKETHIS]
>
>* [Informazioni sulle esperienze in Advertising Creative](experience-about.md)
>* [Gestione di annunci standard in Creative Studio](/help/creative/creative-studio/creative-studio-manage-standard-ads.md)
>* [Generare varianti di creatività flessibile di HTML5](/help/creative/creative-libraries/creative-generate-variations.md)
>* [Assegnazione e annullamento dell&#39;assegnazione di bundle creativi a un nodo finale](experience-assign-creative-bundles.md)
>* [Assegna creatività a un tag annuncio per esperienze senza targeting](experience-tag-assign-creatives.md)
