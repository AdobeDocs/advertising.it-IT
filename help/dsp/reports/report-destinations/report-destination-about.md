---
title: Informazioni sulle destinazioni dei rapporti
description: Scopri come gestire le posizioni di consegna per i rapporti personalizzati.
feature: DSP Custom Reports
exl-id: f1cc7a0d-13cb-4a27-816b-897f373984a6
TQID: 'https://experienceleague.adobe.com/l9Fbughu2gYhR6rZujlWI0NNXtvMXtk3flVcmYZTceQ'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 8731ed75ef127c285618a232d247df931d0b7bcf
workflow-type: tm+mt
source-wordcount: '223'
ht-degree: 3%
---
# Informazioni sulle destinazioni dei rapporti

È possibile creare e gestire i percorsi di consegna, denominati *[!DNL report destinations]*, per i report personalizzati. Dopo aver configurato le destinazioni dei rapporti, puoi impostare ciascuno dei rapporti personalizzati da consegnare a una o più posizioni di un singolo tipo di destinazione. Dopo aver salvato un rapporto, non puoi modificare il tipo di destinazione.

## Disponibile [!UICONTROL Destination Types]

* [!DNL Amazon Simple Storage Service] ([!DNL S3])
* FTP
* FTP SSL (in versione beta)
* [!DNL Google Sheets]: la destinazione salvata contiene le credenziali dell&#39;account del servizio. Ogni report specifica separatamente il foglio di calcolo e il foglio di lavoro di destinazione e la maschera del report accetta un target attivo. Per utilizzare i dati consegnati nei dashboard di [!DNL Google Data Studio], vedere &quot;[Utilizzare dati report personalizzati in Google Data Studio](/help/dsp/reports/report-google-data-studio.md).&quot;
* SFTP

>[!NOTE]
>
> Puoi anche inviare i rapporti personalizzati ai destinatari e-mail, che non richiedono una destinazione di rapporto salvata. Nelle impostazioni del rapporto puoi specificare i destinatari e-mail anziché le destinazioni salvate.

## Visualizzazione [!UICONTROL Report Destinations]

La visualizzazione [!UICONTROL Report Destinations] mostra tutte le destinazioni esistenti e il numero di rapporti collegati a ciascuna. Puoi filtrare l’elenco per tipo di destinazione.

Da questa vista puoi creare nuove destinazioni e modificare ed eliminare quelle esistenti.

>[!NOTE]
>
>L’aggiornamento delle credenziali per le destinazioni dei rapporti esistenti non interrompe la consegna dei rapporti se le credenziali sono valide.

![Destinazioni report](/help/dsp/assets/report-destinations.png)

>[!MORELIKETHIS]
>
>* [Creare una destinazione di report](/help/dsp/reports/report-destinations/report-destination-create.md)
>* [Impostazioni destinazione report](/help/dsp/reports/report-destinations/report-destination-settings.md)
>* [Modifica un [!UICONTROL Report Destination]](/help/dsp/reports/report-destinations/report-destination-edit.md)
>* [Eliminare una destinazione di report](/help/dsp/reports/report-destinations/report-destination-delete.md)
