<!-- Customizing-PDF-Treatment-Reports -->

## Exporting and Printing Treatment Reports

GPD can export – individually, in batch, and automatically – PDF versions of the treatment
printout, including the graph and the summary. It can also export treatment info
(structured by the fields used) as a CSV file that you can import into Excel or other
spreadsheets. Finally, graph traces can be exported in EDF format for further analysis.

The commands for manually exporting one or more treatments are found in the `File→Export`
submenu in the Treatment List window.

The format of exported PDF treatment reports can be customized extensively using the
options found on the `Export/Printing` tab in Preferences.

![Export Preferences](images/export-prefs.png)

- **Paper Size and Margin, PDF Font Size**

  Determines the page format and text size of the generated PDF.

- **Text Rendering**

  If set to `ASCII`, the text that appears in the PDF will be restricted to the ASCII
  character set. This may allow external programs to automatically process the summary
  information in the report. If set to `Vector`, the text will be rendered as vector shapes,
  allowing for a full range of Unicode characters and fonts, but not recognizable as text by
  most PDF processing software.

- **Save Treatment Report PDF after collection**

  If checked, a PDF report will be generated and saved automatically after a treatment is
  collected in the Monitoring screen. Use the `Choose Dir` button to select the directory
  where these PDF files will be saved. Use the `Filename` button to set the filename
  template that will be used to name auto-saved reports. The filename template can refer
  to any fields of the treatment or patient using standard [variable syntax], along with a
  few additional variables:
  
  `TIMESTAMP` — the date and time of the treatment in `yyyyMMddHHmmss` format
  
  `DATESTAMP` — the date of the treatment in `yyyyMMdd` format
  
  The default filename template is `${PATIENT ID}-${TIMESTAMP}` which would, for example,
  generate a report filename like `5927482-20201015172311.pdf`.

- **Save Text Summary Along with PDF**

  If checked, when a PDF report is automatically generated, a text version of the summary
  will be saved alongside the PDF. This text version makes processing of the report easier
  with certain EMR software.

- **Print chart/report after collection**

  If checked, after each treatment collection, the treatment chart and/or report will be
  printed, respectively.

- **Use Custom Print Command**

  Normally GPD will print PDFs using the default system print command. However, you can
  specific a custom print command-line by checking this box and clicking `Edit` to input
  your custom print command. When inputting your command, use `"${PDF}"` to specify where
  the path to the PDF file should appear in the command line.
  
  If you want to print without user interaction to a specific printer, we have had success
  using [Foxit Reader] (which, unlike Adobe Reader DC, has documented command-line support
  for background printing). Once you install Foxit Reader, use this custom print command:
  
      "C:\Program Files (x86)\Foxit Software\Foxit Reader\FoxitReader.exe" /t "${PDF}" "<printer name>"
      
  where `<printer name>` should be replaced with the full name of the chosen printer as it
  appears in Windows Settings/Control Panel.

- **Edit PDF Header Text**

  By default at the top of generated PDFs is a simple summary line containing the patient's
  name. You can add a custom header that has access to the fields of the treatment, using
  the same [`${VARIABLE}` syntax](Patient-and-Treatment-Templates#variable-syntax) as
  patient and treatment templates. For example,
  
      Report for ${PATIENT NAME}, ID: ${PATIENT ID}
      Treatment collection date: ${TREATMENT DATE}
      
  If you do not set a custom PDF header, GPD will use the value of the *Treatment Window
  Title* preference. 

- **Custom PDF Treatment Summary / Edit Summary Template**

  Instead of the treatment summary as sent by the Thymatron, generated PDFs may have a
  custom summary. The summary template has access to the field values of the treatment info.
  An example:

      Thymatron System IV S/N: ${Thymatron System IV S/N}
      Treatment Date: ${TREATMENT DATE}
      Program Selected: ${Program Selected}
      % Energy Set:                              ${% Energy Set}
      Charge Delivered:                          ${Charge Delivered}
      Current:                                   ${Current}
      Stimulus Duration:                         ${Stimulus Duration}
      Frequency:                                 ${Frequency}
      Pulse Width:                               ${Pulse Width}
      Static Impedance:                          ${Static Impedance}
      Dynamic Impedance:                         ${Dynamic Impedance}
      EEG Endpoint:                              ${EEG Endpoint}
      EMG Endpoint:                              ${EMG Endpoint}
      Base Heart Rate:                           ${Base Heart Rate}
      Peak Heart Rate:                           ${Peak Heart Rate}
      Average Seizure Energy Index:              ${Average Seizure Energy Index}
      Postictal Suppression Index:               ${Postictal Suppression Index}
      Maximum Sustained Power:                   ${Maximum Sustained Power}
      Maximum Sustained Coherence:               ${Maximum Sustained Coherence}
      Early Ictal Amplitude:                     ${Early Ictal Amplitude}
      Midictal Amplitude:                        ${Midictal Amplitude}
      Post-Ictal Amplitude:                      ${Post-Ictal Amplitude}

- **Align summary fields to units**

  If a custom summary is used as above, then for values that have units, for instance a
  `${Peak Heart Rate}` of `111 b/m` or `${Charge Delivered}` of `358.9 mC`, the values will
  be aligned so that the units line up. In this case, these two lines would appear as so:
  
      Charge Delivered:                          358.9 mC
      Peak Heart Rate:                             111 b/m

- **PDF Graph Scale (%) / Page break before PDF graph**

  You can set the size of the graphs in the PDF, as well as add a page break between the
  summary and graphs.

- **Prefer GPDT graphs when exporting to PDF**

  If on the `Monitoring/Collection` screen you save the monitoring data (either manually
  using the menu item `Collection→Save Monitoring Data Now` or automatically if `Autosave
  Monitoring Data` is checked), then along with the `DAT` file sent by the Thymatron, the
  treatment will have a` GPDT`-format monitoring data file associated with it. The `GPDT`
  file contains all data since collection was started, rather than just post-treatment as
  with the `DAT`.
  
  When exporting to PDF, you can use either both the `DAT` and the `GPDT` files to generate
  graphs, or only the `GPDT` file. Check this option to use only the `GPDT`.

- **Show grid in trace graph**

  If checked, a dot-and-line grid will be shown beneath the graph traces in exported PDF
  treatment reports, mimicking the appearance of the thermal paper used in Thymatron
  devices. Note, however, that checking this option will increase the size of an exported
  file by approximately 2x, because each grid marker must be represented in the resulting
  PDF.

<!-- References -->

[variable syntax]: Patient-and-Treatment-Templates#variable-syntax
[Foxit Reader]: https://www.foxitsoftware.com/pdf-reader/