---
title: Usa dati report personalizzati in [!DNL Google Data Studio]
description: Scopri come distribuire i dati del rapporto personalizzato di DSP a [!DNL Google Sheets] per l'utilizzo in [!DNL Google Data Studio].
feature: DSP Custom Reports
source-git-commit: 1a2f941788dd063406ba3e8d02a995be21b319b4
workflow-type: tm+mt
source-wordcount: '491'
ht-degree: 0%
---
# Usa dati report personalizzati in [!DNL Google Data Studio]

È possibile inviare i dati del report personalizzato di DSP a [!DNL Google Sheets] e utilizzare il connettore nativo [!DNL Google Sheets] in [!DNL Google Data Studio] per creare dashboard. DSP consegna i dati del report a un foglio di calcolo; [!DNL Google Data Studio] legge il foglio di calcolo anziché connettersi direttamente a DSP.

<!-- Author review before publication: Confirm release availability and end-to-end delivery. The supplied workflow specifies replacement rather than appending; the delivery implementation wasn't found for independent verification. Verify empty results, formats, metadata/header removal, numeric/date handling, size limits, and delivery-error notifications. Verify report editing and copying: the inspected UI loads existing subscriptions without restoring the spreadsheet and worksheet metadata used to save Google Sheets targets. -->

[!DNL Google Sheets] destinazioni non sono supportate per [!UICONTROL Household Conversions] report.

## Prerequisiti

* Un account del servizio [!DNL Google Cloud] con una chiave JSON valida e l&#39;autorizzazione per modificare il foglio di calcolo di destinazione. Vedere le &quot;[!UICONTROL Google Sheets] impostazioni di destinazione&quot; in &quot;[Impostazioni di destinazione report](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets).&quot;
* Foglio di calcolo e foglio di lavoro [!DNL Google Sheets] esistente per i dati del rapporto.
* Accedere a [!DNL Google Data Studio] utilizzando un account [!DNL Google] in grado di leggere il foglio di calcolo.

Utilizza un foglio di lavoro dedicato per la consegna DSP. Mantenere i dati e le formule di arricchimento in fogli di lavoro separati e non configurare rapporti diversi per la scrittura nello stesso foglio di lavoro.

## Configurare la consegna dei rapporti

1. Segui la procedura in &quot;[Crea una destinazione report](/help/dsp/reports/report-destinations/report-destination-create.md)&quot; per creare una destinazione [!DNL Google Sheets] utilizzando **[!UICONTROL GCP Key (JSON content)]** per l&#39;account del servizio. Consulta i [requisiti delle credenziali](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets).

1. Segui la procedura in &quot;[Crea un report personalizzato](report-create.md)&quot; per configurare i dati del report e pianificare la consegna. Select **[!UICONTROL Google Sheets]** come **[!UICONTROL Destination Type]**, scegliere la destinazione salvata da **[!UICONTROL GCP Key]** e immettere **[!UICONTROL Spreadsheet ID]** e **[!UICONTROL Sheet Name]**. Consulta le [impostazioni di consegna](report-settings.md) per i requisiti del campo.

1. Dopo l’esecuzione del rapporto, verifica che i dati previsti siano disponibili nel foglio di calcolo.

Ogni consegna sostituisce i dati del rapporto esistenti nel foglio di lavoro di destinazione anziché aggiungere nuove righe.

## Connetti il foglio di calcolo a [!DNL Google Data Studio]

Per creare dashboard e visualizzazioni in [!DNL Google Data Studio], seguire le istruzioni di [!DNL Google] in &quot;[Connetti a fogli di Google](https://docs.cloud.google.com/data-studio/connect-to-google-sheets)&quot; per connettere [!DNL Google Data Studio] al foglio di lavoro configurato nelle impostazioni di consegna del report DSP.

Prima di creare il dashboard, controlla l’output DSP consegnato. Se sopra le intestazioni di colonna vengono visualizzate le righe di descrizione del report (ad esempio il nome di un report o la marca temporale di generazione), lasciale al di fuori dell’intervallo di dati del connettore. Conferma che le date e le metriche di DSP siano interpretate correttamente nell’origine dati.

La generazione di rapporti DSP e l&#39;aggiornamento dei dati [!DNL Google Data Studio] sono separati. Una pianificazione di report di DSP controlla quando i nuovi dati vengono consegnati al foglio di calcolo; non garantisce che un dashboard aperto visualizzi immediatamente i nuovi dati.

## Risoluzione dei problemi

* **Impossibile salvare la destinazione:** Verificare i [requisiti chiave servizio-account](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets).
* **La destinazione salvata non è elencata:** Controllare le impostazioni [[!UICONTROL GCP Key]](report-settings.md#google-sheets-delivery) per verificare i requisiti dell&#39;account e le istruzioni per aggiornare l&#39;elenco.
* **Il foglio di calcolo non è stato aggiornato:** Controllare lo stato del report, l&#39;ID del foglio di calcolo e il nome esatto del foglio di lavoro. Verificare che il foglio di lavoro esista ancora e che l&#39;account del servizio disponga dell&#39;autorizzazione per modificare il foglio di calcolo. Se ancora non ricevi i dati previsti, contatta il team del tuo account Adobe.
* **Nel dashboard vengono visualizzati dati meno recenti:** Controllare i dati più recenti nel foglio di calcolo prima di analizzare le impostazioni di aggiornamento dell&#39;origine dati in [!DNL Google Data Studio].
* **Le date o le metriche hanno tipi di campo non corretti:** Controllare i valori di origine e i tipi di campo in [!DNL Google Data Studio]. Mantenere i nomi delle colonne del report e l&#39;ordine coerente con l&#39;origine dati del dashboard.
* **Modifiche alla chiave dell&#39;account del servizio:** Segui la procedura in &quot;[Modifica una destinazione di report](/help/dsp/reports/report-destinations/report-destination-edit.md)&quot; utilizzando le [credenziali aggiornate](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets).

>[!MORELIKETHIS]
>
>* &quot;[Informazioni sui report personalizzati](report-about.md)&quot;
>* &quot;[Impostazioni report personalizzate](report-settings.md)&quot;
>* &quot;[Informazioni sulle destinazioni dei report](/help/dsp/reports/report-destinations/report-destination-about.md)&quot;
>* &quot;[Impostazioni destinazione report](/help/dsp/reports/report-destinations/report-destination-settings.md)&quot;
