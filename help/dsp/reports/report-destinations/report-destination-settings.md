---
title: Impostazioni di destinazione del rapporto
description: Vedi i dettagli richiesti per le destinazioni dei rapporti, per tipo di destinazione.
feature: DSP Custom Reports
exl-id: 1437ceea-111a-4c2e-a439-037b3a35865c
TQID: 'https://experienceleague.adobe.com/VB5UY9vm147LQJMKKyGOlhZdNcq6mVDYTT0Ef4RcwVs'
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
  - id: e8b92199-d82f-4b20-9fc3-ffe694f93ce5
    internal-label: Planner
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: d5a6146a6904947286f570f9acf0566b21d5b909
workflow-type: tm+mt
source-wordcount: '486'
ht-degree: 0%
---
# Impostazioni di destinazione del rapporto

I dettagli richiesti per le destinazioni dei rapporti non e-mail variano a seconda del tipo di destinazione.

>[!NOTE]
>
> Puoi anche inviare i rapporti personalizzati ai destinatari e-mail, che non richiedono una destinazione di rapporto salvata. Nelle impostazioni del rapporto puoi specificare i destinatari e-mail anziché le destinazioni salvate.

## [!UICONTROL FTP]

**[!UICONTROL Name]:** Nome per identificare la destinazione.

**[!UICONTROL Server]:** Il nome host per il server.

**[!UICONTROL Port]:** Numero di porta da utilizzare nel server. Il valore predefinito è *[!UICONTROL 21]*.

**[!UICONTROL Username]:** Nome utente per accedere al server.

**[!UICONTROL Password]:** La password per accedere al server.

**[!UICONTROL Path (Optional)]:** Il percorso del server in cui vengono caricati i file.

## [!UICONTROL FTP SSL]

**[!UICONTROL Name]:** Nome per identificare la destinazione.

**[!UICONTROL Server]:** Il nome host per il server.

**[!UICONTROL Port]:** Numero di porta da utilizzare nel server. Il valore predefinito è *[!UICONTROL 21]*.

**[!UICONTROL Username]:** Nome utente per accedere al server.

**[!UICONTROL Password]:** La password per accedere al server.

**[!UICONTROL Path (Optional)]:** Il percorso del server in cui vengono caricati i file.

## [!UICONTROL Google Sheets] {#google-sheets}

**[!UICONTROL Name]:** Nome per identificare la destinazione.

**[!UICONTROL GCP Key (JSON content)]:** Il contenuto completo della chiave JSON per l&#39;account del servizio [!DNL Google Cloud] utilizzato per la consegna del report, non un nome file o un percorso. La chiave deve essere una chiave di account di servizio valida che [!DNL Google] accetta. Quando si salva la destinazione, DSP convalida la chiave con [!DNL Google] ma non controlla l&#39;accesso al foglio di calcolo o al foglio di lavoro di destinazione del report.

Espandere **[!UICONTROL How to create a GCP key]** per istruzioni su come abilitare [!DNL Google Sheets API], creare un account di servizio, scaricare la relativa chiave JSON e condividere il foglio di calcolo con l&#39;account di servizio come *[!UICONTROL Editor]*.

Condividi ogni foglio di calcolo di destinazione con l’indirizzo e-mail dell’account di servizio, che è il valore `client_email` nella chiave JSON, e concedi l’autorizzazione per modificarlo. Se si sostituisce la chiave con le credenziali di un account di servizio diverso, concedere al nuovo account di servizio l&#39;accesso a tutti i fogli di calcolo utilizzati dai report collegati.

Se la chiave viene rifiutata, verificare che il contenuto JSON sia completo e chiedere all&#39;amministratore [!DNL Google Cloud] se la chiave è stata disabilitata, eliminata o revocata. Se la verifica di [!DNL Google] è scaduta o non è disponibile, provare a salvare di nuovo.

>[!IMPORTANT]
>
>La chiave JSON contiene credenziali private. Non includerlo in rapporti, fogli di calcolo o schermate.

La destinazione memorizza solo le credenziali. Specificare il foglio di calcolo e il foglio di lavoro di destinazione nelle [impostazioni report](/help/dsp/reports/report-settings.md#google-sheets-delivery). Per il flusso di lavoro completo per l&#39;utilizzo dei dati consegnati nei dashboard [!DNL Google Data Studio], vedere &quot;[Utilizzare i dati del report personalizzati in Google Data Studio](/help/dsp/reports/report-google-data-studio.md)&quot;.

## [!UICONTROL S3]

**[!UICONTROL Name]:** Nome per identificare la destinazione.

**[!UICONTROL S3 Bucket URL]:** Percorso completo della cartella nel bucket [!DNL Amazon Simple Storage Service] (S3) in cui viene caricato il report. Esempio: `s3://dsp_account/reports`

**[!UICONTROL Access Key ID]:** ID della chiave di accesso al bucket ([!DNL Amazon S3]) (fornito da [!DNL Amazon]).

**[!UICONTROL Secret Access Key]:** Chiave di accesso segreta al bucket ([!DNL Amazon S3]) (fornita da [!DNL Amazon]).

## [!UICONTROL SFTP]

**[!UICONTROL Name]:** Nome per identificare la destinazione.

**[!UICONTROL Server]:** Il nome host per il server.

**[!UICONTROL Port]:** Numero di porta da utilizzare nel server. Il valore predefinito è *[!UICONTROL 21]*.

**[!UICONTROL Username]:** Nome utente per accedere al server.

**[!UICONTROL Password]:** La password per accedere al server.

**[!UICONTROL Path (Optional)]:** Il percorso del server in cui vengono caricati i file.

>[!MORELIKETHIS]
>
>* [Informazioni sulle destinazioni dei report](/help/dsp/reports/report-destinations/report-destination-about.md)
>* [Creare una destinazione di report](/help/dsp/reports/report-destinations/report-destination-create.md)
>* [Modifica un [!UICONTROL Report Destination]](/help/dsp/reports/report-destinations/report-destination-edit.md)
>* [Eliminare una destinazione di report](/help/dsp/reports/report-destinations/report-destination-delete.md)
