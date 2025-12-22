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

#### Paper Size and Margin, Landscape, PDF Font Size

Determines the page format, orientation, and text size of the generated PDF.

#### Include Graph Channels in PDF

Here you can check or uncheck individual channels, to control which will graphs be
included in the PDF.

#### Text Rendering

If set to `ASCII`, the text that appears in the PDF will be restricted to the ASCII
character set. This may allow external programs to automatically process the summary
information in the report. If set to `Vector`, the text will be rendered as vector shapes,
allowing for a full range of Unicode characters and fonts, but not recognizable as text by
most PDF processing software.

#### Save Text Summary Along with PDF

If checked, when a PDF report is automatically generated, a text version of the summary
will be saved alongside the PDF. This text version makes processing of the report easier
with certain EMR software.

#### Save Treatment Report PDF after collection

If checked, a PDF report will be generated and saved automatically after a treatment is
collected in the Monitoring screen. Use the `Choose Dir` button to select the directory
where these PDF files will be saved. 

#### Export Filename Template

Use the `Filename` button to set the filename template that will be used to name
auto-saved reports. The filename template can refer to any fields of the treatment or
patient using standard [variable syntax], along with a few additional variables:
  
`TIMESTAMP` — the date and time of the treatment in `yyyyMMddHHmmss` format
  
`DATESTAMP` — the date of the treatment in `yyyyMMdd` format
  
The default filename template is `${PATIENT ID}-${TIMESTAMP}` which would, for example,
generate a report filename like `5927482-20201015172311.pdf`.

---

##### Customizing EDF Export Filename

<details>

<summary>Click to Expand</summary>

<br>

Note that this filename template is also by default used when exporting EDF files from
multiple treatments; however, you can customize the EDF filename template if you wish
by defining an [extra configuration](Preferences#extra-configuration) property:

```ini
# If set and not empty, this will be used as a filename template when exporting EDF files,
# rather than the default value of auto_export_filename property.
edf-export-filename = ${PATIENT ID}-${TIMESTAMP}
```

And if you need even *more* customization of the filename template, you can set up a
[button in the GUI](Configuration-and-Deployment#customizing-the-ui) that will specify
which filename template will be used. For instance, let us say that in your extra
configuration you have

```ini
edf-export-filename           = ${PATIENT ID}-${TIMESTAMP}
edf-export-filename-alternate = ${PATIENT COUNTER}-${TIMESTAMP}
```

Then, in your `gui-config.xml`, you can add a new button that sets the
`EDF-EXPORT-PROPERTY` variable:

```xml
  <button text="Export All EDF (alt)" action="Export All Treatment Graphs to EDF">
    <config>
      <templateVars>
        <var name="EDF-EXPORT-PROPERTY" value="edf-export-filename-alternate" />
      </templateVars>
    </config>
  </button>
```

In this case, the value of the `edf-export-filename-alternate` property will be used
for determining the filename, rather than `edf-export-filename` or `auto_export_filename`.

</details>

---

#### Attach graph data files to PDF

(*Note that this option will only be available if your installation of GPD includes its
PDF manipulation library*)
  
If checked, whenever GPD generates a PDF treatment report, it will include the raw data
used to draw the graphs in the report. In this way, simply by transmitting the PDF
report, one also has access to the raw data for further numerical analysis.
  
The `Format` combo box allows you to choose between `CSV` and `EDF` for the raw data.
  
If `Include monitoring data` is checked, the PDF will have attachments for both the
`DAT` transmitted by the Thymatron and any `GPDT` monitoring files collected by GPD.
If unchecked, only the graph data for the `DAT` will be attached.

#### Attach CSV treatment summary to PDF

By setting this [extra configuration](Preferences#extra-configuration) property

```ini
# If set to true, a CSV version of the treatment summary will be attached to generated PDFs
pdf-attach-csv-summary = true
```

you can have a CSV version of the treatment summary attached to your PDF files as well.

#### Print chart/report after collection

If checked, after each treatment collection, the treatment chart and/or report will be
printed, respectively.

#### Use Custom Print Command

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

#### Edit PDF Header Text

By default at the top of generated PDFs is a simple summary line containing the patient's
name. You can add a custom header that has access to the fields of the treatment, using
the same [`${VARIABLE}` syntax](Patient-and-Treatment-Templates#variable-syntax) as
patient and treatment templates. For example,
  
    Report for ${PATIENT NAME}, ID: ${PATIENT ID}
    Treatment collection date: ${TREATMENT DATE}
    
If you do not set a custom PDF header, GPD will use the value of the *Treatment Window
Title* preference. 

#### Custom PDF Treatment Summary / Edit Summary Template

Instead of the treatment summary as sent by the Thymatron, generated PDFs may have a
custom summary. The summary template has access to the field values of the treatment info.
An example:

    Thymatron System IV S/N: ${Thymatron System IV S/N}
    Treatment Date: ${TREATMENT DATE}
    Program Selected: ${Program Selected}
    % Energy Set:                        ${% Energy Set}
    Charge Delivered:                    ${Charge Delivered}
    Current:                             ${Current}
    Stimulus Duration:                   ${Stimulus Duration}
    Frequency:                           ${Frequency}
    Pulse Width:                         ${Pulse Width}
    Static Impedance:                    ${Static Impedance}
    Dynamic Impedance:                   ${Dynamic Impedance}
    EEG Endpoint:                        ${EEG Endpoint}
    EMG Endpoint:                        ${EMG Endpoint}
    Base Heart Rate:                     ${Base Heart Rate}
    Peak Heart Rate:                     ${Peak Heart Rate}
    Average Seizure Energy Index:        ${Average Seizure Energy Index}
    Postictal Suppression Index:         ${Postictal Suppression Index}
    Maximum Sustained Power:             ${Maximum Sustained Power}
    Maximum Sustained Coherence:         ${Maximum Sustained Coherence}
    Early Ictal Amplitude:               ${Early Ictal Amplitude}
    Midictal Amplitude:                  ${Midictal Amplitude}
    Post-Ictal Amplitude:                ${Post-Ictal Amplitude}

#### Align summary fields to units

If a custom summary is used as above, then for values that have units, for instance a
`${Peak Heart Rate}` of `111 b/m` or `${Charge Delivered}` of `358.9 mC`, the values will
be aligned so that the units line up. In this case, these two lines would appear as so:
  
    Charge Delivered:                  358.9 mC
    Peak Heart Rate:                     111 b/m

#### PDF Graph Scale (%) / Page break before PDF graph

You can set the size of the graphs in the PDF, as well as add a page break between the
summary and graphs.

For more complete customization of graph dimensions in PDF exports, use these
[extra configuration](Preferences#extra-configuration) properties:

```ini
# If set to an integer value, in PDF graphs each channel will be of this height, in points.
# (Recall 1 point = 1/72" = 0.35mm)
pdf-graph-channel-height = 68

# If set to an integer value, in PDF graphs each row will display this number of seconds.
pdf-graph-seconds-per-row = 9

# If set to an integer value, provides the scale of EEG channels in PDF graphs, in μV/div.
# The default is 200.
pdf-graph-eeg-scale = 200

# If set to an integer value, provides the scale of EMG/ECG channels in PDF graphs, in uV/div.
# The default is 800.
pdf-graph-emg-ecg-scale = 800
```

#### Include monitoring data in PDF export

If on the `Monitoring/Collection` screen you save the monitoring data (either manually
using the menu item `Collection→Save Monitoring Data Now` or automatically if `Autosave
Monitoring Data` is checked), then along with the `DAT` file sent by the Thymatron, the
treatment will have a` GPDT`-format monitoring data file associated with it. The `GPDT`
file contains all data since collection was started, rather than just post-treatment as
with the `DAT`.
  
When exporting to PDF, you can use either both the `DAT` and the `GPDT` files to generate
graphs, or only the `DAT` file. Check this option to add a graph for each `GPDT` file.

##### Limiting the Exported Pre-Treatment Monitoring Data

In GPD version 5.5.48 and higher, there is an [extra
configuration](Preferences#extra-configuration) property, `pdf-baseline-export`,
that you can use to limit the amount of pre-treatment graph data that will be
exported.

```ini
# If set to a non-zero value 'n', and a treatment has a GPDT monitoring file
# associated with it, and that GPDT file has a marker whose label is equal to
# the value of post-treatment-marker-label (or the short label "TREAT" or the
# default marker preset "Treatment Administered"), then when a PDF is exported,
# we export only n seconds of monitoring data prior to the position of the
# label.
#
# The intent of this setting is to limit the export of long periods of baseline
# monitoring.

# This means we will export only 5 seconds of monitoring data pre-treatment:
pdf-baseline-export-limit = 5
```

For this to work, you should insert a [Marker](Markers) at the point in the GPDT
monitoring file where treatment was administered. The marker should be labeled
one of `Post-Treatment Start`, `Treatment Administered`, or `Treat` (note that
when using a Thymatron with software version 5.80 or higher, a `Post-Treatment
Start` marker is inserted automatically, and so activating this setting does not
entail extra effort per treatment).

#### Show grid in trace graph

If checked, a dot-and-line grid will be shown beneath the graph traces in exported PDF
treatment reports, mimicking the appearance of the thermal paper used in Thymatron
devices. Note, however, that checking this option will increase the size of an exported
file by approximately 2x, because each grid marker must be represented in the resulting
PDF.

#### Export CSV files using UTF-8 encoding

When exporting CSV files you can use the platform-native encoding (usually `windows-1252`
in Western countries, `Windows-31J` in Japan, and `Windows-936` in China), or the `UTF-8`
Unicode encoding. Check this box to use `UTF-8` instead of the default encoding.

<!-- References -->

[variable syntax]: Patient-and-Treatment-Templates#variable-syntax
[Foxit Reader]: https://www.foxitsoftware.com/pdf-reader/
