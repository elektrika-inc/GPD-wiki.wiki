<!-- Patient Summary Reports -->

### On this Page

* [Overview](#overview)
* [Running Templates](#running-templates)
  * [For a Subset of Patients](#running-templates-for-only-a-subset-of-patients)
* [Data Model](#data-model)
  * [`utils` object](#utils-object)
  * [Template Directives](#template-directives)
* [Report Template](#report-template)
  * [`@outputTo` Example](#outputto-example)
  * [Convert to CSV Example](#convert-to-csv-example)
* [Treatment Summary Reports](#treatment-summary-reports)
  * [Generating Reports after Collection](#automatically-generating-treatment-summary-reports-after-collection)

## Overview

This is a somewhat advanced feature that allows a user to generate a report that contains
data from all the user's patient and treatment information. The basic idea is that GPD
builds up a hierarchical data model that contains a sequence of all the user's patients,
and for each patient, a sequence of that patient's treatments. This model is fed to a
template that can output a report in any textual format (principally plain-text, XML, or
HTML).

## Running Templates

When you invoke the command to generate a patient summary report (in the Patient List,
`File `menu→`Generate Patient Summary Report…`), the Patient Summary Templates dialog
will be shown, where you manage and select the templates to run over your data.

&nbsp;&nbsp;&nbsp;&nbsp;
![Patient Summary Templates dialog](images/patient-summary-template-list.png)

Here you can create `New` templates, `Edit` existing ones, and `Delete` ones you no
longer need. You can also enter the file extension that will be used for generated
output.

Select the template(s) you want to run (note that you can hold down `Ctrl` and click on
multiple templates, to run them all at the same time), and click the `Run Selected
Template(s)` button. At that point, you will be presented with a dialog to
choose the date range for the report:

&nbsp;&nbsp;&nbsp;&nbsp;
![Select Date Range Dialog](images/select-date-range.png)

> Note that "All Time" means starting from 1900/01/01 and extending to the current
> day, on the assumption that no treatments were performed before the year 1900...

Choose the desired range, click `OK`, and a file chooser dialog will appear where you
select the folder for the results of the template(s).

### Running Templates for only a Subset of Patients

To have GPD show a patient selection dialog after you select the template(s) to run, edit
the [extra configuration](Preferences#extra-configuration) file in the Preferences dialog,
and set the following property:

```ini
# If set to true, a dialog will be shown when running patient summary reports, allowing
# you to choose only a subset of patients to process.
choose-patients-for-summary-reports = true
``` 

## Data Model

The model is based on *hashes*, that map a key to a value. The hierarchy of hashes is
presented in this diagram:

&nbsp;&nbsp; ![Patient Report Data Model](images/patient-report-data-model.png)

Only those treatments that occurred within the chosen date range will be considered when
building the data model, and it is the start date and end date entered here that appear in
the `startDate` and `endDate` keys of the root hash. The `totalTreatments` key contains
the total number of treatments for all patients in the date range, and in the `patients`
key is a sequence of patient hashes. The `patientFieldNames` and `treatmentFieldNames`
contain sequences of all the field names found in patients and treatments, respectively.

Each of the patient hashes has all of the fields found in the patient info, for instance
`PATIENT ID`, `DOB`, `REFERRING PHYSICIAN`, etc., as well as two other special keys:
`numTreatments`, which contains the number of treatments for that patient in the chosen
date range; and `treatments`, which is a sequence of treatment hashes.

Each treatment hash has all of the fields found in the treatment info – `% ENERGY SET`,
`EEG ENDPOINT`, etc. – as well as `TREATMENT DATE`.

Finally, <a name="currentPatient">the `currentPatient`</a> key *may or may not* be in the
root hash, depending on whether a patient was selected in the Patient List when the report
was run. If it is present, it has the same fields and `treatments` sequence as each
patient in the `patients` sequence. You can test for the presence of `currentPatient`
using the FreeMarker [missing value test operator][FM-mvto], i.e. `<#if currentPatient??>
... </#if>`.

### `utils` object

The `utils` object provides convenience methods for formatting values in your template.
Its methods, and examples of their usage, are given below.

#### `stripUnit(val)`

Strips off the unit from a value that includes a numerical part and a unit (i.e. most
of the fields returned by the Thymatron).

Example (assuming `treatment["CHARGE DELIVERED"]` has the value `309.7 mC`):

```ftl
Charge Delivered: ${utils.stripUnit(treatment["CHARGE DELIVERED"])}
``` 

yields

```
Charge Delivered: 309.7
``` 

#### `escapeCsv(val)`

Transforms a value for inclusion CSV column, enclosing it in double quotes, if required.
If the value contains a comma, newline or double quote, then the value is returned
enclosed in double quotes. Any double quote characters in the value are escaped with
another double quote. If the value does not contain a comma, newline or double quote, then
the value is returned unchanged.

Example (assume `name` has the value `Smith, John`):

`Name: ${utils.escapeCsv(name)}` yields `Name: "Smith, John"`.

#### `timestamp()`

Return a timestamp of the form `yyyyMMddHHmmss` (that is, year-month-day-hour-minute-second)
representing the time that the report was run.

Example:

`Report run on ${utils.timestamp()}` yields `Report run on 20210327154511`.

#### `newMap()`

Returns a new, empty, mutable `java.util.Map` (for advanced template usage).

#### `newList()`

Returns a new, empty, mutable `java.util.List` (for advanced template usage).

#### `randInt(int min, int max)`

Returns a random int between `min` and `max`, inclusive.

#### `intHash(String s)`

Return an integer hash code of a string.

#### `sha1Hash(String s)`

Return a hex-encoded representation of the SHA-1 hash of a given string. A SHA-1 hash is
160-bits (aka 20 bytes, aka 40 hex characters), so if you want only a subset of the full
hash, you can "slice" the result; for instance,

    <#assign sha1 = utils.sha1Hash(patientId)>
    ${sha1[32..]}

would result in the final 8 characters of the hash.


### Template Directives

GPD makes certain "directives" available to provide advanced functionality in templates.

#### `@outputTo`

<!--    <@outputTo file="filename"> contents </@outputTo>     -->
Syntax: <code>&lt;@outputTo file=&quot;<em>filename</em>&quot;&gt; <em>contents</em> &lt;/@outputTo&gt;</code>

This directive writes the output of the *contents* within its tag to the file (relative
to the chosen output folder) specified by *filename*. You can use `@outputTo` to have
one template generate multiple output files, for instance one for each patient. See
the [`@outputTo` template](#outputto-example) later in this document for an example.

## Report Template

Templates are written in the [FreeMarker](https://freemarker.apache.org/docs/index.html)
FTL format – FreeMarker is a powerful but complex templating engine that can be massaged
into doing almost anything you need, but explaining its usage is far outside the scope of
this manual. I'll give a relatively straightforward example below, and for any particular
reporting needs you may have, please contact us at GPD@elektrika-inc.com.

In reading the below template, note that variables are referenced using the same
`${VARIABLE}` syntax as in GPD patient and treatment templates, and that keys of the
patient and treatment hashes are referenced as `${patient["FIELD"]}` and
`${treatment["FIELD"]}` respectively. Alternatively, if the `FIELD `name doesn't contain
any spaces or punctuation, you can reference it as `${patient.FIELD}` and
`${treatment.FIELD}` (as is done in the example below with `${patient.numTreatments}`).

The template itself:

```ftl
<#ftl output_format="plainText">

== Patient Treatment Summary (${startDate} to ${endDate}) ==

${totalTreatments} treatments were performed.

<#list patients as patient>
Patient ID: ${patient["PATIENT ID"]!"(no ID)"} [${patient.numTreatments} treatments]
  Dates/Times:
    <#list patient.treatments as treatment>
    ${treatment["TREATMENT DATE"]}
    </#list>
<#sep>

</#sep>
</#list>
```

The output of this template when run against patient data might be

```
== Patient Treatment Summary (2020-05-25 to 2020-06-30) ==

7 treatments were performed.

Patient ID: CARM31F
[4 treatments]
  Dates/Times:
    2020-06-01 11:15
    2020-06-03 14:23
    2020-06-05 09:32
    2020-06-06 10:24

Patient ID: MILJ55M
[3 treatments]
  Dates/Times:
    2020-05-29 14:49
    2020-05-30 13:11
    2020-06-02 10:54
```

### `@outputTo` Example

This is a modification of the above template that, instead of writing each patient's
treatment date/times to one file, creates a separate file for each patient, of the
form <code>report-<em>patient_id</em>-<em>patient_counter</em>.txt</code>.

```ftl
<#ftl output_format="plainText">

== Patient Treatment Summary (${startDate} to ${endDate}) ==

${totalTreatments} treatments were performed.

<#list patients as patient>
  <#assign patient_id = patient["PATIENT ID"]!"none">
  <#assign patient_cntr = patient["PATIENT COUNTER"]>
  <@outputTo file="report-${patient_id}-${patient_cntr}.txt">
Patient ID: ${patient_id} [${patient.numTreatments} treatments]
  Dates/Times:
    <#list patient.treatments as treatment>
    ${treatment["TREATMENT DATE"]}
    </#list>
  </@outputTo>
</#list>
```

### Convert to CSV Example

This is a rather extended example showing how templates can be used to output multiple CSV
files in one run, with optional filtering of fields (as below, one `patient-filtered`
report is saved without the `PATIENT ID` field).

```ftl
<#ftl output_format="plainText">

<#-- 
  Output macro
  Parameters
    fields - sequence of field names to consider for output
    items - the actual data items (patient or treatment) with values keyed by fields
    parent_item - if the item we're examining does not contain a particular field,
                  we'll attempt to find it in this hash.
    output_header - true to output a CSV header row
    output_items - true to output the values in 'items'
    strip_units - true to remove units from item values (using utils.stripUnits)
    filterfields - a sequence of field names to exclude from output
-->
<#macro output_csv_info fields items parent_item={} 
                        output_header=true output_items=true strip_units=true
                        filterfields=[]>
<#if output_header>
  <#list fields as field>
    <#if !filterfields?seq_contains(field)>
      ${utils.escapeCsv(field)}<#sep>,</#sep><#t>
    </#if>
  </#list>

</#if>
<#if output_items>
  <#list items as item>
    <#list fields as field>
      <#if !filterfields?seq_contains(field)>
        <#local val = item[field]!parent_item[field]!"">
        <#if val?length != 0>
          <#if strip_units><#local val = utils.stripUnit(val)></#if>
          <#local val = utils.escapeCsv(val)>
        </#if>
        ${val}<#sep>,</#sep><#t>
      </#if>
    </#list>
  
  </#list>
</#if>
</#macro>
<#-- End output macro -->

<#assign patient_field_names = patientFieldNames?sequence?sort>
<#assign treatment_field_names = treatmentFieldNames?sequence?sort>

<#assign timestamp = utils.timestamp()>

<#-- Write all patient info -->
<#assign filename="report-patients-${timestamp}.csv">
<@outputTo file="${filename}">
<@output_csv_info fields=patient_field_names items=patients/>
</@outputTo>
Wrote all patient info to ${filename}

<#-- Write patient info excluding the "PATIENT ID" field -->
<#assign filename="report-patients-filtered-${timestamp}.csv">
<@outputTo file="${filename}">
<@output_csv_info fields=patient_field_names items=patients filterfields=["PATIENT ID"]/>
</@outputTo>
Wrote filtered patient info to ${filename}

<#-- Write info for all treatments in all patients -->
<#assign filename="report-treatments-${timestamp}.csv">
<@outputTo file="${filename}">
<#-- First we write the header row -->
<@output_csv_info fields=treatment_field_names items=[] output_items=false/>
<#-- and then go through all the patients' treatments writing the data columns. Note
     that if a value for a data column (i.e. a field) is not found in the treatment,
     we search the patient's fields. -->
<#list patients as patient>
  <@output_csv_info fields=treatment_field_names items=patient.treatments
                    parent_item=patient
                    output_header=false strip_units=true/>
</#list>
</@outputTo>
Wrote treatment info to ${filename}
```

## Treatment Summary Reports

These type of report templates can also be run from the Treatment List via the *File →
Generate Summary Reports...* menu item. In this case the data model is somewhat different:

&nbsp;&nbsp; ![Treatment Report Data Model](images/treatment-report-data-model.png)

Rather than a `patients` sequence, we have a single `patient` hash – and this `patient`
does not have a `treatments` sub-sequence; rather, the treatments are listed directly in
the root hash via the `treatments` key.

`currentTreatment`, as with [`currentPatient`](#currentPatient) described above, may or
may not be present, and its use should be guarded by a missing value test
(`<#if currentTreatment??> ... </#if>`).

Finally, when generating reports from the Treatment List, you will not be prompted for a
date range – all of the current patient's treatments (i.e. those in your Treatment List)
will be included regardless of treatment date.

### Automatically Generating Treatment Summary Reports After Collection

You can have GPD automatically run one or more treatment summary reports after treatment
data is collected from the Thymatron. This can be used to fill out required forms, generate
updated CSV files for the current patient, etc.

To enable this feature, edit the [extra configuration](Preferences#extra-configuration)
file in the Preferences dialog, and set the following properties:

```ini
# The folder in which to save the output of the reports. Note that because of the
# syntax requirements of this type of property file
#   1) All backslashes in the path are escaped with a second backslash
#   2) The colon after the drive letter is escaped with a backslash  
#
# Additionally, if this property is set, the user will no longer be prompted for a folder
# when generating summary reports from the Patient or Treatment List -- all
# summary reports will be saved here automatically.
summary-reports-save-folder = C\:\\Path\\To\\Reports\\Folder

# A comma- and/or space-separated list of summary reports to generate when
# treatment data is collected. These report names can be found in the Summary
# Reports dialog accessible from the File->Generate Summary Report menu item
# in the Patient or Treatment List.
treatment-collected-generate-reports = report-name-1.ftl, report-name-2.ftl

# The file extension (without the '.') that will be used when auto-generating summary
# reports when a treatment is collected.
treatment-collected-reports-extension = txt
```

To disable one of the above properties, leave the line to the right of the equal sign blank,
for instance:

```ini
summary-reports-save-folder = 
```

<!-- References -->

[FM-mvto]: https://freemarker.apache.org/docs/dgui_template_exp.html#dgui_template_exp_missing_test
