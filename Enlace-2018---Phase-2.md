This is a tracking document for the second phase of work commissioned by Enlace for 2018.  Will be deleted when work is finished.

# Table of Contents

   * [In Staging](#in-staging)
      * [<a href="https://github.com/OpenTechStrategies/lisc-ttm/issues/218">Issue #218 - Hiding past data</a> (Priority Level: 1)](#issue-218---hiding-past-data-priority-level-1)
      * [<a href="https://github.com/OpenTechStrategies/lisc-ttm/issues/219">Issue #219 - Intake association</a> (Priority Level: 1)](#issue-219---intake-association-priority-level-1)
      * [<a href="https://github.com/OpenTechStrategies/lisc-ttm/issues/220">Issue #220 - Identify missing attendance in report</a> (Priority Level: 1)](#issue-220---identify-missing-attendance-in-report-priority-level-1)
      * [<a href="https://github.com/OpenTechStrategies/lisc-ttm/issues/221">Issue #221 - Fourth tier, Data entry point for survey responses</a> (Priority Level: 1)](#issue-221---fourth-tier-data-entry-point-for-survey-responses-priority-level-1)
      * [<a href="https://github.com/OpenTechStrategies/lisc-ttm/issues/222">Issue #222 - Sessions have their own Days of week and Daily Start and End hours</a> (Priority Level: 1)](#issue-222---sessions-have-their-own-days-of-week-and-daily-start-and-end-hours-priority-level-1)
      * [<a href="https://github.com/OpenTechStrategies/lisc-ttm/issues/223">Issue #223 - Fix Adding New Institutions</a> (Priority Level: 1)](#issue-223---fix-adding-new-institutions-priority-level-1)
   * [In Progress](#in-progress)
      * [TTM read and process CSV files of survey data (Priority Level: 1)](#ttm-read-and-process-csv-files-of-survey-data-priority-level-1)
      * [<a href="https://github.com/OpenTechStrategies/lisc-ttm/issues/224">Issue #224 - Change the format of survey forms</a> (Priority Level: 1)](#issue-224---change-the-format-of-survey-forms-priority-level-1)
   * [Not yet started](#not-yet-started)
      * [Force survey administer date to be within a given time window of current date](#force-survey-administer-date-to-be-within-a-given-time-window-of-current-date)
      * [Locking down attendance for the previous month after the 15th of the month has passed](#locking-down-attendance-for-the-previous-month-after-the-15th-of-the-month-has-passed)
      * [Removing the ability to edit completed surveys, and adding new functionality to save surveys as draft](#removing-the-ability-to-edit-completed-surveys-and-adding-new-functionality-to-save-surveys-as-draft)
      * [Giving admins the ability to override all the above](#giving-admins-the-ability-to-override-all-the-above)
      * [Displaying the date a survey was entered into the system](#displaying-the-date-a-survey-was-entered-into-the-system)
      * [Adding a date last modified in the system (and displaying it)](#adding-a-date-last-modified-in-the-system-and-displaying-it)
      * [TTM read and process CSV files of attendance data (Priority Level: 1)](#ttm-read-and-process-csv-files-of-attendance-data-priority-level-1)
      * [Sessions have their own activies](#sessions-have-their-own-activies)
      * [Change names of core words in UI (Priority Level: 2)](#change-names-of-core-words-in-ui-priority-level-2)
      * [Change session name creation dialog (Priority Level: 2)](#change-session-name-creation-dialog-priority-level-2)
      * [Change the format of survey reports (Priority Level: 2)](#change-the-format-of-survey-reports-priority-level-2)
      * [Demographics within the intake export (Priority Level: 2)](#demographics-within-the-intake-export-priority-level-2)
      * [Number of surveys used for assessment report (Priority Level: 2)](#number-of-surveys-used-for-assessment-report-priority-level-2)
      * [Move demograhpics to youth, out of intake survey](#move-demograhpics-to-youth-out-of-intake-survey)
      * [Exports should contain date administered and date logged (Priority Level: 2)](#exports-should-contain-date-administered-and-date-logged-priority-level-2)
      * [Intake and Impact exports with added session and program information  (Priority Level: 2)](#intake-and-impact-exports-with-added-session-and-program-information--priority-level-2)
      * [Dropped students and attendance (Priority Level: 2)](#dropped-students-and-attendance-priority-level-2)
      * [Demographics information shown in profile pages (Priority Level: 2)](#demographics-information-shown-in-profile-pages-priority-level-2)
      * [Age automatically calculated (Priority Level: 3)](#age-automatically-calculated-priority-level-3)
      * [Assessment report dates - figure out where we were and put together a writeup](#assessment-report-dates---figure-out-where-we-were-and-put-together-a-writeup)
   * [Finished](#finished)
   * [Removed from project list](#removed-from-project-list)
      * [Impact survey association (Priority Level: 1)](#impact-survey-association-priority-level-1)
      * [Fourth tier, temporary user accounts (Alternative is below) (Priority Level: 1)](#fourth-tier-temporary-user-accounts-alternative-is-below-priority-level-1)

# In Staging

*******************************************************

## [Issue #218 - Hiding past data](https://github.com/OpenTechStrategies/lisc-ttm/issues/218) (Priority Level: 1)

### Status: In Staging

********************************************************

## [Issue #219 - Intake association](https://github.com/OpenTechStrategies/lisc-ttm/issues/219) (Priority Level: 1)

### Status: In Staging

********************************************************

## [Issue #220 - Identify missing attendance in report](https://github.com/OpenTechStrategies/lisc-ttm/issues/220) (Priority Level: 1)

### Status: In Staging

********************************************************

## [Issue #221 - Fourth tier, Data entry point for survey responses](https://github.com/OpenTechStrategies/lisc-ttm/issues/221) (Priority Level: 1)

### Status: In Staging

********************************************************

## [Issue #222 - Sessions have their own Days of week and Daily Start and End hours](https://github.com/OpenTechStrategies/lisc-ttm/issues/222) (Priority Level: 1)

### Status: In Staging

********************************************************

## [Issue #223 - Fix Adding New Institutions](https://github.com/OpenTechStrategies/lisc-ttm/issues/223) (Priority Level: 1)

### Status: In Staging

# In Progress

********************************************************

## TTM read and process CSV files of survey data (Priority Level: 1)

### Status: Waiting for Enlace reponse

Currently waiting for new csv files.

### Notes:

The TTM Database should successfully read CSV files containing survey data and be able to transfer this data into appropriote places within the TTM database
Technical Notes: Using identifying information like database ID, Session number, Program number and if it is a pre or post survey the database should be able to receive data in CSV format.

Developer Notes:
The bulk of the work will be in ensuring the data integrity is good enough that the database will not get into a bad state, as well as messaging to the user about any failures.  As this will allow a different data entry point, we'll also want to make sure that duplicate data isn't accidentally put in if a spreadsheets gets resubmitted.

Initial question for you is how you want failures to be handled.  Options include: failing the whole process with an error message as to what part of the spreadsheet has issues, or adding what the system can and putting out error messages.  A safer option that will add a few hours to the estimate is for the system to generate a table on a webpage that can then be spot reviewed/updated before being submitted to the system.

Enlace response:

I feel having the whole process fail and give an error message is appropriate. A single person, maybe two, will be in charge of this data migration. As far as ensuring that information is not resubmitted maybe that could be another error message and failure. 

********************************************************

## [Issue #224 - Change the format of survey forms](https://github.com/OpenTechStrategies/lisc-ttm/issues/224) (Priority Level: 1)

### Status: Waiting for Enlace Response

Currently waiting for new PDFs of current questionaires

********************************************************

# Not yet started

## Force survey administer date to be within a given time window of current date

### Status: Not yet started

### Notes:

Currently thinking six weeks.  Produce error if not within time.

********************************************************

## Locking down attendance for the previous month after the 15th of the month has passed

### Status: Not yet started

********************************************************

## Removing the ability to edit completed surveys, and adding new functionality to save surveys as draft

### Status: Not yet started

### Notes:

Could the save draft be a "floating" button that follows user on the right hand side of the screen?  There would be no point in having users scroll to the bottom to save a draft. Leaving the submit survey at the bottom as it is is fine. We would not want data entry users to create and leave multiple surveys as drafts.  Could we highlight drafts as yellow to further coax entry staff to complete it?*

********************************************************

## Giving admins the ability to override all the above

### Status: Not yet started

Notes:

By all of above, we mean:
* Administering date within a window of current date
* Locking down attendance for the previous month after the 15th of the month has passed
* Removing the ability to edit completed surveys, and adding new functionality to save surveys as draft


********************************************************

## Displaying the date a survey was entered into the system

### Status: Not yet started

### Notes:

If this date is displayed we would want to the date administered to be the main focus and have enter date be a subscript type date. I would want to ensure that partner staff would need to see this date. If it is only for data managing purposes we could track and only display to admins or within data exports.

********************************************************

## Adding a date last modified in the system (and displaying it)

### Status: Not yet started

### Notes:

If this date is going to be used to monitor data entry users then there is no point in cluttering what data entry users see. Since date logged within the export is fixed, we can add this date last modified there as well.

********************************************************

## TTM read and process CSV files of attendance data (Priority Level: 1)

### Status: Waiting for "TTM read and process CSV files of survey data (Priority Level: 1)" above

Once the previous CSV is finished, this should fall quickly

### Notes:

The TTM Databbase should successfully read CSV containing attendance data. This information should then be able to be fed to the database with session and program correctly associated
Technical Notes: CSV file will have session number and will autmoatically associate to program (entry point will be in program menu). CSV files will also have date and us database ID to associate youth

Developer Notes:

A lot of the questions will be answered when we do the survey data spreadsheet

********************************************************

## Sessions have their own activies

### Status: Not yet started

### Notes:

Same as [Issue #222](https://github.com/OpenTechStrategies/lisc-ttm/issues/222), but for Activies

********************************************************

## Change names of core words in UI (Priority Level: 2)

### Status: Not yet started

### Notes:

Change Session to Program, Institution to Organization, Program to "Program Site/Org"

Developer Notes: The database is going to be more out of sync, so we should add an issue to track that the DB should get changed at some point as well.

********************************************************

## Change session name creation dialog (Priority Level: 2)

### Status: Not yet started

### Notes:

Have a dropdown of: school year vs summer.  Have a dropdown of: which fiscal year - shortcut for naming.  Then have an input box for free form name.  This should be last year through three years form now.  When submitting, the name should be: FY<YEAR> - <School/Summer> - <Name>

Developer notes: We should also have an option to omit those (at the end, so the default is to use them)

********************************************************

## Change the format of survey reports (Priority Level: 2)

### Status: Waiting for [Issue #224](https://github.com/OpenTechStrategies/lisc-ttm/issues/224) above

### Notes:
Survey reports should match the most up to date survey format
Technical Notes: There is a missing question in the survey assessment reports and new survey structure will be relected here (PDF copies will be provided)

********************************************************

## Demographics within the intake export (Priority Level: 2)

### Status: Not yet started

### Notes:
"Demographics are not reported anywhere but the ""new survey"" export. The full demographics should be shown in the intake export as well"
Technical Notes: Intake export should contain all demographic questions

Developer Notes:
- The report code is a bit cumbersome, so it may take a little time to untangle how exactly to change it

********************************************************

## Number of surveys used for assessment report (Priority Level: 2)
### Notes:

On top of percentages and number counts the assessment report should display the number of both intake and impact surveys being used.
Technical Notes: Assessments report should be able to count and display the number of intake and impact surveys used. This should be displayed at the top of the report with normal black letters.

Developer Notes:
- Should be a matter of identifying the correct places for the surveys in the database

********************************************************

## Move demograhpics to youth, out of intake survey

### Status: Not yet started

### Notes:
- also add the ones from the pdf that's attached
  - from pre survey questions.docx on June 4th, 2018

********************************************************

## Exports should contain date administered and date logged (Priority Level: 2)

### Status: Not yet started

### Notes:

The exports all contain a date logged date. These are useful from a maintanence frame but are less useful when one is trying to run custom reports. Date administered should be a new variable gathered and exported alongisde date logged.
Technical Notes: Exports should gather and report date administered alongside date logged in exported data sets

Developer Notes:
- If I recall correctly, this date is not always easily accessible, and we want to evaluate and change all the exports

********************************************************

## Intake and Impact exports with added session and program information  (Priority Level: 2)

### Status: Not yet started

### Notes:

Intake and Impact exports should contain information on what program and session a specific survey is affiliated with
Technical Notes: Variables such as session name and program name should be included in the intake and impact exports

Developer Notes:
- Should be a simple extra field in the select statement

********************************************************

## Dropped students and attendance (Priority Level: 2)

### Status: Not yet started

### Notes:

Once a student is marked as dropped, this student's attendance should be (x)ed out.
Technical Notes: "Site should use the date dropped to eliminate or cross out attendance dates for this youth. These visibily crossed out dates should not be taken into any calculation. Administrative account should have the ability to change the ""date dropped"" date and doing this should."

Developer Notes:
- When dropping a student, should we delete attendance information, or keep and just ignore?
- Allow re-enroll - admin only

********************************************************

## Demographics information shown in profile pages (Priority Level: 2)

### Status: Not yet started

### Notes:
  
  Demographic information is currently stored in separate locations being youths' profile page or in the new survey export. This demographic information should be shown/stored in the youths' profile page
Technical Notes: New survey export (within database) contains demographic information. This same information should be displayed in a youth's profile page.

Developer Notes:
- Demographics are currently part of the intake surveys!  Not part of the youth profile!  Change?

********************************************************

## Age automatically calculated (Priority Level: 3)

### Status: Not yet started

### Notes:

Using the youth's DOB and a date input we should be able to calculate/update the youths' age.
Technical Notes: Administrative account should have a button where a date (either input or the sites own date) could be used to update age of the youth within the database.

Developer Notes:
- May be easier to just override the age when dob is available?
  - Enlace will come back to this one

*******************************************************

## Assessment report dates - figure out where we were and put together a writeup

# Finished

Empty for now

# Removed from project list

********************************************************

## Impact survey association (Priority Level: 1)

### Status: No longer a project

### Notes:

In a similar fashion we should use the date of administration and start date of session when duplicating survey
Technical Notes: In order to be duplicated, the impact date should fall within 6 months of the session start date.

********************************************************

## Fourth tier, temporary user accounts (Alternative is below) (Priority Level: 1)

### Status: No longer a project

### Notes:
The TTM database should have temporary accounts that can only fill out surveys. Youth and partners will use these accounts to have youth fill out survey questions at a computer.
Technical Notes: Creating user accounts that are temporary with limited access to the database. These accounts could either be removed or have passwords changed