<!-- Preferences -->

The Preferences screen is found in the `File` menu of the Login, Patients, and Treatments
windows. The various options are grouped into categories, each in a separate tab:

![Preferences Dialog](images/general-prefs.png)

## Tabs

<dl>
<dt>General</dt>
<dd>Options that affect the overall behavior of the program, including the font used for the
    Patient and Treatment information text areas.</dd>

<dt>Patient Info</dt>
<dd>Options relating to patient fields (notably, what field represents the Patient ID), and
	the display of the Patient List.</dd>

<dt>Treatment List / Chart</dt>
<dd>To configure the appearance and behavior of the Treatments List window and Chart. </dd>

<dt>Monitoring/Review</dt>
<dd>Allows you to set the minimum and maximum values for the horizontal scale of the
	Monitoring/Collection and Graph Review screens. </dd>

<dt>Export / Printing</dt>
<dd>These options allow you to customize the appearance and content of PDF reports.</dd>

<dt>HL7</dt>
<dd>Network and template options that control how GPD generates and processes HL7
	messages.</dd>

<dt>Templates</dt>
<dd>Edit the Patient, Treatment, and Patient Summary templates, and configure the behavior
	of automatic template field insertion.</dd>

<dt>Summaries</dt>
<dd>Options to modify the treatment summary sent by the Thymatron before it's stored in
	GPD.</dd>

<dt>Troubleshooting</dt>
<dd>Here you can enable additional logging to aid in debugging program bugs, and open the
	folder where GPD log files are kept.</dd>

<dt>Finalization</dt>
<dd>Options related to the finalization of treatments and patients</dd>
</dl>

## Extra Configuration

There are certain configuration properties that do not have corresponding controls in
the Preferences dialog, but which can be set manually using a properties file accessed
via the *File → Edit extra configuration...* menu item. The names and
values of these properties are documented elsewhere, in whichever guide describes their
corresponding functionality (for instance, the extra properties that control automatic
generation of summary reports are described in the relevant section of the [Patient
and Treatment Summary Reports][auto-gen-reports] page).

[auto-gen-reports]: Patient-and-Treatment-Summary-Reports#automatically-generating-treatment-summary-reports-after-collection

