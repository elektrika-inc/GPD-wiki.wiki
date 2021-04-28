<!-- Patient Management -->

### On this Page

* [Patient Info Preferences](#patient-info-preferences)
  * [Patient ID Field Name](#patient-id-field-name)
  * [Show patient name even if blank](#show-patient-name-even-if-blank)
  * [Prompt for patient name when creating a new patient](#prompt-for-patient-name-when-creating-a-new-patient)
  * [Prompt for patient ID when creating a new patient](#prompt-for-patient-id-when-creating-a-new-patient)
  * [Perform barcode scanner fixups on Patient ID](#perform-barcode-scanner-fixups-on-patient-id)
    * [Replacement Table Format](#replacement-table-format)
* [Advanced Settings](#advanced-settings)
  * [Patient ID Validation Script](#patient-id-validation-script)

## Patient Info Preferences

The *Patient Info* tab of the [Preferences](Preferences) dialog has a number of options
for configuring what information new patients should have, and how patient IDs will be
represented in GPD.

<img src="images/patient-info-prefs.png">

### Patient ID Field Name

The name of the database field used to represent a patient's unique ID can vary from
institution to institution (it could be `PATIENT ID` or `PID`, or perhaps `Patienten ID`
or `患者ID`). This ID field is used in a number of places in GPD — when creating a new
patient, opening a patient's record by ID, and exporting files — and the field name you
enter here will be used in these cases.

### Show patient name even if blank

By default, a patient's name is shown at the top of the Patient Info area in the Patient List,
even if the name is blank. By checking this preference, blank names will not be displayed.
Even You can still manually enter a patient name by typing in 

<code>NAME: <em>&lt;patient name&gt;</em></code> 

at the top of the info area.

### Prompt for patient name when creating a new patient

If checked, when you create a new patient manually (rather than by issuing an HL7 query), you
will be prompted to enter a name.

### Prompt for patient ID when creating a new patient

If checked, when you create a new patient manually (rather than by issuing an HL7 query), you
will be prompted to enter the patient's ID. If the below barcode scanner fixup options are
enabled, then the value typed will be modified to correct artifacts from barcode scanning.

### Perform barcode scanner fixups on Patient ID

In certain situations, patient barcode scanners may input a scanned patient ID in a format
different from how you want the ID to be processed by GPD. By checking this option and
editing the replacement table (see below), you can transform the text entered by the scanner
into a more suitable format.

#### Replacement Table Format

Each line that's not blank and doesn't begin with a `#` will be treated as a regular
expression [Pattern] and replacement string, separated by a ` -> ` (note the spaces around the
arrow!). Each replacement will be performed on entered patient IDs, whether prompted because
of the *Prompt for patient ID when creating a new patient* preference, or because of a
`PROMPT` directive in an HL7 [Query Template](HL7-Functionality#patient-query-template) that
specifies the Patient ID field. Searching is case-sensitive (but can be controlled via Pattern
flags). Spaces are *not* trimmed off of each line, allowing the replacement string to have
trailing spaces so that it can, for instance, match the length of the search pattern. To
delete a certain pattern, just leave the replacement string blank.

Some examples:

* Your barcode scanner inserts an "A" at the start of the patient ID string and you want
  to remove it:
  
  Replacement line (note that there is a space after the arrow `->`): `^A -> `
  
  So a scanned ID `A3490872394` would be transformed to `3490872394`.

* The scanner inserts a string of extraneous `=` and `+` after the patient ID:

  Replacement line: `[=\+]+$ -> `
  
  In this case, `34234324==+===+` would result in `34234324`.

* The scanner surrounds the actual patient ID in vertical bars, for instance `|1X234Y56Z|` and
  you want to keep only the inner text:
  
  Replacement line: `^\|(.+)\|$ -> $1`
  
  Thus, `|1X234Y56Z|` is transformed to `1X234Y56Z`.

[Pattern]: https://docs.oracle.com/javase/7/docs/api/java/util/regex/Pattern.html

## Advanced Settings

Certain settings are available only through the [extra configuration](Preferences#extra-configuration)
file in the Preferences dialog:

### Patient ID Validation Script

```ini
# If non-blank, this BeanShell script will be evaluated to validate the PID entered
# when creating a new patient. It should return either true or false, indicating if
# the PID is valid. The user-entered PID will be injected into the BeanShell global
# namespace as a String named 'pid'. If the script wants to return a custom error
# message, it can set a String named 'errorMsg' in the global scope.
# 
# ** This path is evaluated relative to the user prefs path **

validate-pid-script = validate-pid.bsh
```

Here is a sample validation script (which, in the above configuration, would be saved as
`validate-pid.bsh` in the user preferences folder), that simply checks if the entered Patient
ID is at least five characters long:

```java
return pid.length() >= 5;
```

-----

<details>
<summary>A more involved PID validation script example <em>(click to expand)</em></summary>

```java
import org.apache.commons.lang3.StringUtils;

String errorMsg = null;

if (pid.length() != 10) {
    errorMsg = "The PID must be 10 characters";
    return false;
}
if (!StringUtils.isNumeric(pid)) {
    errorMsg = "The PID must be numeric";
    return false;
}
char digit1 = pid.charAt(0);
char digit3 = pid.charAt(2);

if ("0123".indexOf(digit1) == -1) {
    errorMsg = "The first digit must be 0,1,2, or 3";
    return false;
}
if (digit3 != '0' && digit3 != '1') {
    errorMsg = "The third digit must be 0 or 1";
    return false;
}

return true;
```

</details>

-----

For complex validation requirements, contact [`info@elektrika-inc.com`](mailto:info@elektrika-inc.com)
for assistance.

<!-- :maxLineLen=94: -->