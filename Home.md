<!-- Home.md -->

# GPD

**Real-Time Monitoring and Electronic Records System for Thymatron ECT Devices**

### On this Page

* [Introduction](#introduction)
* [Download and Installation](#download-and-installation)
* [Organization of This Wiki](#organization-of-this-wiki)
* [Getting Help](#getting-help)

## Introduction

GPD is a program that works with Thymatron ECT devices to provide users with a modern
workflow, including real-time trace monitoring, a patient database, treatment data storage
and review, clinical EMR interfacing via HL7, analysis of parameters over time, and data
export to common formats.

For a more thorough overview of GPD's features, see the online [Features page].

[Features page]: https://pages.elektrika-inc.com/GPD/features

## Download and Installation

GPD runs on versions of Windows from 7 onwards, including 8, 8.1, 10, and 11, on
any computer with an x64-architecture processor.


### Complete Distribution

The software is distributed as a ZIP file. Simply unpack it wherever you prefer,
and execute the `GPD` shortcut to start the program. GPD is by default configured to
run in portable mode, where all data and preferences are saved in the GPD folder
itself, but if you have more complex deployment requirements, see the
[Configuration and Deployment](Configuration-and-Deployment) wiki page.

Link:  [**Portable ZIP**](https://app.box.com/shared/static/572diqhmdl6d9fivdtstssvjgr15nbxk.zip)

> **Resolving Windows Issues**
>
> The first time you run GPD, you may be presented with a warning dialog saying
> the application is unrecognized. Click the "More info..." link in the dialog
> text, and then select the "Run Anyway" button that appears at the bottom.
>
> If the text of GPD is uncomfortably small, you may be running on a high DPI
> display, and will need to enable display scaling. Navigate to the
> `GPD\jre\bin` folder and right click `java.exe` (or just "java", if Windows is
> not displaying file extensions). Choose `Properties` then the `Compatibility`
> tab, and click the `Change high DPI Settings` button near the bottom of the
> dialog. Select the `Override high DPI Scaling Behavior` checkbox, and select
> "System" or "System Enhanced".

<!--
You'll need to generate license information the first time you run the program. Enter the
name of the user or institution in the `License Name` field, and then click `Generate
Key`. The `License Key` field will be filled in, and then click `Validate License` to
proceed to the Login window.
-->

<!--

### Update

**Note**: Currently, the auto-update facility isn't working – the best way to ensure you're
running the latest version of GPD is to use the download link above.

> If you have already installed the program, you can update it by running the auto-updater.
> To access it,
>
> *Menu*:&emsp;`Help`→`About…`→`Check for Update`
>
>  The auto-update system changed in version 5.4.4, so if you're updating from an
>  earlier version, you'll need to update twice – once to get to 5.4.4, and once to go from
>  there to the latest version.

-->

## Organization of This Wiki

Rather than documenting the program screen-by-screen, this wiki is organized into
[guides](List-of-Guides) by the types of tasks a user might perform.

All users should read the [Getting Started](Getting-Started) section to learn how to
create a new user, add a patient, and collect treatment data. After that, one may skip to
the particular task one wishes to perform.

The documentation for each task also describes the GPD Preferences that affect program
operation in that area.

## Getting Help

If you have a question about GPD or encounter a problem, please write to
info@elektrika-inc.com for assistance.

<!-- 
Google Docs manual: 

https://docs.google.com/document/d/e/2PACX-1vSKTu0ZMskzPfj73Wtw3sb7Hwy16BmdElNjGaheEvjCYBkKkSHr3mwIdE0mOx_pqqrxIgCMp-mmAQ9D/pub

-->
