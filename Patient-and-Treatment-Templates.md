<!-- Patient and Treatment Templates -->

### On this Page

* [Templates](#templates)
* [Template File Format](#template-file-format)
  * [Variable-Syntax](#variable-syntax)
  * [Selectively Inserting Fields: @IF, @UNLESS, and @EVAL](#selectively-inserting-fields-if-unless-and-eval)
    * [`@IF` and `@UNLESS`](#if-and-unless)
    * [`@EVAL`](#eval)
* [Additional Variables](#additional-variables)
* [Inserting Template Fields](#inserting-template-fields)
* [Template Settings](#template-settings)
  * [Advanced Settings](#advanced-settings)
* [Controlling Templates via GUI Buttons](#controlling-templates-via-gui-buttons)

## Templates

There are certain fields that you may need to insert into the info areas for multiple
patients or treatments, such as `Patient ID`, `Sex`, treatment `Anesthesia`, etc. Rather
than enter the information manually each time, you can use GPD's flexible _template_
mechanism to define a common set of fields that can be inserted efficiently when you're
editing patient or treatment info.

## Template File Format

Patients and Treatments each has its own template file. These can be viewed or edited on
the `Templates` tab of the Preferences screen (see [Template Settings](#template-settings) below).

The template files are formatted in the [standard field syntax](Database-Fields#field-parsing), with a
few additional properties. We'll start with an example patient template, and then explain
each property.


```
Patient ID:
Age:
Sex: M|F|O|Unspecified
Footer: Proprietary Information of Healthy Medical Center
        Do not distribute without consent.
```


in this patient template, there are two bits of special functionality. In the value for
the `Sex` field, there are multiple choices separated by a vertical bar `|`. When you
insert this field (as will be explained below), you'll be prompted to select one of the
choices. The `Footer` field is handled specially: if it is inserted, the value of the
field – here two lines of text (note that any lines after the first have to be indented) –
will be placed at the bottom of the info area, after any information already in it.

Here is an example treatment template:

```
Electrode Placement: Bifrontal|Unilateral (R)|Unilateral (L)
Patient: ${PATIENT ID:}
Anesthesia: ${PREVIOUS.ANESTHESIA:(none)}
Comments: @MULTILINE@
```

### Variable-Syntax

There are a few additional points to note here. First, you see *variable* syntax: the name
of a different field enclosed in `${ }` with a default value given after the colon, i.e.
`${VARIABLE:<default value>}`. When you insert a template field, that variable will be
replaced by the value of the referenced field, or the default value if the field doesn't
exist. In this case, if you insert the Patient field into a treatment text area,
`${PATIENT ID:}` will be replaced by the Patient ID of the Patient that the treatment
belongs to (in Treatment templates, you can refer to fields of the owning Patient), or
else a blank. If the name of a variable begins with `PREVIOUS.` (note the period), then
the value will be taken from the previous treatment or patient. In this case,
`${PREVIOUS.ANESTHESIA:(none)}` will be replaced by the Anesthesia value from the last
treatment, or `(none)` if no previous anesthesia is available. If you reference a
`${VARIABLE}` and don't provide a default, then if that variable isn't found a blank will
be used as the default.

Note also the special `@MULTILINE@` value given to the `Comments` field. This will cause a
text box dialog to pop up, so the user can enter a large amount of text that will be saved
as the field value. There is another special value, `@PROMPT@`, that will cause the user
to be prompted for a field value even if the [Prompt for value when inserting blank
template fields](#prompt-for-value-when-inserting-blank-template-fields) is unchecked.


It is generally a good idea to keep the field names in the Patient and Treatment templates
distinct from each other, so that there's no confusion about the source of a field's
value.

### Selectively Inserting Fields: @IF, @UNLESS, and @EVAL

There are times that you want to insert a field only if another field is present or not
present or has a specific value (particularly when missing fields are being inserted
automatically via the [*Insert Missing Template Fields in new Treatments and
Patients*](#insert-missing-template-fields-in-new-treatments-and-patients) option).

For this we have the `@IF()@`, `@UNLESS()@`, and `@EVAL{}` constructs.

#### `@IF` and `@UNLESS`

If you prefix a field name in your template with `@IF(<other field name>)@`, the field
will be inserted only if `<other field name>` is already in your patient/treatment info.
Likewise, `@UNLESS(<other field name>)@` will cause a field to be considered only if
`<other field name>` is *not* already in your patient/treatment info.

These constructs also support testing for values:  `@IF(<other field name> = <value>)@`.
In this case, `<other field name>` has to be present *and* have the value specified by
`<value>` for the annotated field to be considered. 

An example will clarify their usage:

```
@UNLESS(% Energy Set)@ Pre-treatment Auth Code:

@IF(% Energy Set)@ Seizure Quality: Good|Bad
@IF(% Energy Set)@ Evaluation: @MULTILINE@

@IF(Seizure Quality = Good)@ Post-Treatment Validated: True
```

Here we see that the `% Energy Set` field is being used as a test to see if treatment data
has already been collected – whenever the machine uploads a treatment report, the `%
Energy Set` field is guaranteed to be present.

So, given the above template, if you create a new empty treatment (`Treatment`→`New Empty
Treatment`), the info area will not contain `% Energy Set` so GPD will prompt you for the
`Pre-treatment Auth Code`. Then, collect treatment data (`Treatment`→`Collect into Current
Treatment`) and once the report has been uploaded, GPD will see that `% Energy Set` is now
in the treatment info, and prompt you for the `Seizure Quality` and `Evaluation` field
values.

If the user selects `Good` as the value for `Seizure Quality`, then `Post-Treatment
Validated: True` will be inserted into the treatment information; if the user selects
`Bad`, no value will be inserted.

#### `@EVAL`

For cases where `@IF` and `@UNLESS` do not suffice (such as if you need to check the
values of two or more other fields, or need to search the value of a field), you can
use the `@EVAL` construct:

```
@EVAL{<expression>}@
```

&emsp; **Note the use of curly braces `{ }` rather than parentheses to delimit `<expression>`!**

`<expression>` in turn is built up of one or more tests separated by the logical operators
`&&` (and), `||` (or), prefixed by `!` (not), and optionally grouped by parentheses.

* `<expr1> && <expr2>` evaluates to `true` if both `<expr1>` and `<expr2>` are `true`.

* `<expr1> || <expr2>` evaluates to `true` if either `<expr1>` or `<expr2>` is `true`.

* `!<expr>` evaluates to `true` if `<expr>` is `false`.

* `(<expr>)` is used to group expressions for the purpose of applying logical operators
  to the group as a whole, for instance in `!(<expr1> && <expr2>)`.

The available tests are listed below. In all of these tests, the values of `<field>`,
`<value>`, and `<text>` must be enclosed in double quotation marks.

* `HAS(<field>)` – evaluates to `true` if `<field>` is present. 
  
  &emsp; Example: `HAS("% Energy Set")`
  
* `EQUALS(<field>, <value>)` – `true` if `<field>` is present and has the value `<value>`.
  
  &emsp; Example: `EQUALS("Frequency", "50 Hz")`
  
* `STARTSWITH(<field>, <text>)` – `true` if `<field>` is present and starts with `<text>`.
  
  &emsp; Example: `STARTSWITH("ELECTRODE PLACEMENT", "Unilateral")`
  
* `ENDSWITH(<field>, <text>)` – `true` if `<field>` is present and ends with `<text>`.
  
  &emsp; Example: `ENDSWITH("EVALUATION", "Effective")`
  
* `CONTAINS(<field>, <text>)` – `true` if `<field>` is present and contains `<text>`.
  
  &emsp; Example: `CONTAINS("RECOMMENDATION", "ADDITIONAL")`

Also, there is a function that can be used in conjunction with the numeric comparison
operators `<`, `>`, `<=`, `>=`.

* `NUMVAL(<field>)` – returns the numeric value of the field, or `-1000000` (negative one
  million) if the field is not numeric.
  
  &emsp; Example: `NUMVAL("% ENERGY SET") >= 60`

And now an example of a complex expression using operators and parentheses (I present the
example split over two lines, but in your actual template it must be all on one line):

```
@EVAL{HAS("FINAL TREATMENT") && !(CONTAINS("EVALUATION", "trouble") ||
            STARTSWITH("Maximum Sustained Power", "N/A"))}@ Course Finished: Yes
```

**Debugging `@EVAL` expressions**

If there is an error in your expression, it will simply evaluate to false and the prefixed
field will not be inserted. To see if an error was raised, look at your most recent log

> *Help → Open Logs Folder* menu item

and check for error message prefixed by `TemplateHelper#evalFieldExpr:`.

**Warning About Spaces**

After the second `@` of an `@IF`, `@UNLESS`, or `@EVAL`, you can either use no space, or
one space, but not two or more:

&nbsp;&nbsp;&nbsp; ![If-Unless Spacing Diagram](images/if-unless-spacing.png)

Likewise, in the expression body of these constructs you cannot use two spaces in a row.

&nbsp;&nbsp;&nbsp; ![Eval Spacing Diagram](images/eval-spacing.png)


## Additional Variables

**`PATIENT USERNAME`**

In both Patient and Treatment templates, set to the username of the user who created the
patient.

---------

**`PATIENT COUNTER`**

A number that is unique to every patient in the database, and can be accessed in Patient
templates. For instance,

`Unique Patient ID: Patient_${PATIENT COUNTER}`

will expand to `Patient_4`, `Patient_22`, etc.

---------

**`PATIENT NAME`**

In both Patient and Treatment templates, this is set to the patient's name. 

---------

**`TREATMENT COUNTER`**

A number that is unique to every treatment in the database, and can be accessed in
Treatment templates. Its usage is parallel to `PATIENT COUNTER` above.

---------

**`TREATMENT DATE`**

In Treatment templates, set  to the treatment's date/time.

---------

**`PATIENT TREATMENT NO`**

In Treatment templates, this indicates the position of the current treatment among the
patient's treatment list. That is, the oldest treatment has a `PATIENT TREATMENT NO` of 1,
the second-oldest treatment is 2, etc.

---------

**`TIMESTAMP`, `YEAR`, `MONTH`, `DAY`, `TIME`**

In both Patient and Treatment templates, these expand to the current timestamp
(ex. "`20210624114522`"), year ("`2021`"), month ("`06`"), day ("`24`"), and time ("`114522`"),
respectively.

---------

## Inserting Template Fields

There are three commands for using template fields while editing patient or treatment info
that can be accessed from the `Template` menu, or with keyboard shortcuts.

![Field Choices](images/field-choices.png)


**Insert Template Field** (`Ctrl+T`)\
A dialog of all the fields not in the current info area will appear. Select a field and
hit enter or click the Insert button, and you'll be prompted for a value if necessary.
Note that even for multiple-choice values, you can type a value not in the list, to insert
it.

**Complete Current Field** (`Ctrl+L`)\
If your cursor is on a line that has a field name but no value, then the value will be
inserted from the template, prompting you if necessary.

**Insert Missing Fields** (`Ctrl+M`)\
Any template fields not in the current info area will be appended, prompting you for
values if necessary. This is a good command to set up a new patient or treatment with all
your required fields.


## Template Settings

The settings for patient and treatment templates are found in the `Templates` tab of the
program [Preferences](Preferences) screen.

![Template Preferences](images/template-prefs.png)

Here you can edit the templates for patients, treatments, and [patient/treatment summary
reports](Patient-and-Treatment-Summary-Reports), as well as set the following options:

#### Insert Missing Template Fields in new Treatments and Patients

When you create a new patient or collect a new treatment, the program will automatically
insert any missing fields from the respective template.

#### Prompt for value when inserting blank template fields

If your template contains a line that is a blank field name, for example

`Patient ID:`

then GPD will pop up a dialog prompting you to enter a value for that field.

----

By selecting the above two options, you can automatically populate a new patient or
treatment with a standard set of data.


### Advanced Settings

Certain settings are available only through the [extra configuration](Preferences#extra-configuration)
file in the Preferences dialog:

```ini
# If set to true, when the user is inserting patient/treatment template fields and
# the final value is blank (i.e. all whitespace), and the field already exists in the
# document, do not insert anything new. This can prevent previously defined field values
# from being overwritten by blank new values.
skip-blank-value-fields = false

# If set to true, when the user invokes "Insert Missing Template Fields", GPD will
# re-insert all template fields, regardless of whether they already exist in the
# info area. After field insertion is complete, the document will have duplicate field
# definitions removed (the most recent definition will be copied to the location where any
# previous definition was found).
insert-all-template-fields = false
```

By setting both of these to `true`, you can set up a workflow where certain fields are
defined before treatment is administered (via `Treatment`→`New Empty Treatment`), while
still allowing for the previous values to be modified after collection is complete. The
criteria for selecting which fields are considered for modification can be made quite
complex using the `@IF`, `@UNLESS`, and `@EVAL` constructs in your template. 


## Controlling Templates via GUI Buttons

This feature allows you to create a new button in the Patient or Treatment List that
affects template processing.

Let us say that you want to add a new button to the Treatment List named *New Empty
(Alternate)* that will have different template values than the standard *New Empty
Treatment* menu command. In the documentation on [Customizing the UI][customize-ui] you
see how to add a new button and tie it to an action, in this case "New Empty Treatment".
However, there is an additional `config` child element you can add to a `<button>` element
to control template processing:

```xml
<button text="New Empty (Alternate)" action="New Empty Treatment">
  <config>
    <templateVars>
      <var name="VARIABLE1" value="alpha"/>
      <var name="VARIABLE2" value="beta"/>
    </templateVars>
  </config>
</button>
```

> Note that now the `<button>` element isn't self closing (i.e. it doesn't end with `/>`).

When the user presses this *New Empty (Alternate)* button, two additional variables will
be made available during the next – and only the next – invocation of a template command
(such as *Insert Missing Fields*). If the [*Insert Missing Template Fields in new
Treatments and Patients*][insert-missing-pref] preference is checked, the template command
will be invoked immediately upon creating the empty treatment, so the template will have
access to those variables.

In your treatment template, you can check for any of these variables to control what
fields are inserted; for instance:

```
@IF(VARIABLE1 = alpha)@ TREATMENT TYPE: Alternate
@UNLESS(VARIABLE2 = beta)@ TREATMENT TYPE: Standard
```

So if the standard *New Empty Treatment* command is used, the template will expand to

```
TREATMENT TYPE: Standard
```

while if the *New Empty (Alternate)* button is pressed, it will expand to

```
TREATMENT TYPE: Alternate
```


<!-- References -->

[customize-ui]: Configuration-and-Deployment#customizing-the-ui
[insert-missing-pref]: #insert-missing-template-fields-in-new-treatments-and-patients