This is a tracking document for the second phase of work commissioned by Enlace for 2018.  Will be deleted when work is finished.

# Table of Contents

   * [In Staging](#in-staging)
      * [Dropped students and attendance (Priority Level: 2)](#dropped-students-and-attendance-priority-level-2)
      * [Assessment report dates](#assessment-report-dates)
      * [Sessions have their own activies](#sessions-have-their-own-activies)
      * [TTM read and process CSV files of attendance data (Priority Level: 1)](#ttm-read-and-process-csv-files-of-attendance-data-priority-level-1)
      * [Change names of core words in UI (Priority Level: 2)](#change-names-of-core-words-in-ui-priority-level-2)
      * [Remove Unused Demographics](#remove-unused-demographics)
   * [Code Complete](#code-complete)
      * [Move demographics to youth, out of intake survey](#move-demographics-to-youth-out-of-intake-survey)
   * [In Progress](#in-progress)
   * [On Hold Waiting For More Information](#on-hold-waiting-for-more-information)
      * [TTM read and process CSV files of survey data (Priority Level: 1)](#ttm-read-and-process-csv-files-of-survey-data-priority-level-1)
      * [Change the format of survey forms (Priority Level: 1)](#change-the-format-of-survey-forms-priority-level-1)
      * [Change the format of survey reports (Priority Level: 2)](#change-the-format-of-survey-reports-priority-level-2)
   * [Not yet started](#not-yet-started)
   * [Passed Enlace Review](#passed-enlace-review)
      * [Change program select in attendance report](#change-program-select-in-attendance-report)
      * [Force survey administer date to be within a given time window of current date](#force-survey-administer-date-to-be-within-a-given-time-window-of-current-date)
      * [Removing the ability to edit completed surveys, and adding new functionality to save surveys as draft](#removing-the-ability-to-edit-completed-surveys-and-adding-new-functionality-to-save-surveys-as-draft)
      * [Locking down attendance for the previous month after the 15th of the month has passed](#locking-down-attendance-for-the-previous-month-after-the-15th-of-the-month-has-passed)
      * [Giving admins the ability to override all the above](#giving-admins-the-ability-to-override-all-the-above)
      * [Remove survey duplication for new enrollees](#remove-survey-duplication-for-new-enrollees)
      * [Program profile page is slow when lots of sessions](#program-profile-page-is-slow-when-lots-of-sessions)
      * [Exports should contain date administered and date logged (Priority Level: 2)](#exports-should-contain-date-administered-and-date-logged-priority-level-2)
      * [Intake and Impact exports with added session and program information  (Priority Level: 2)](#intake-and-impact-exports-with-added-session-and-program-information--priority-level-2)
      * [Add new demographics to participants](#add-new-demographics-to-participants)
      * [Change session name creation dialog (Priority Level: 2)](#change-session-name-creation-dialog-priority-level-2)
      * [Demographics within the intake export (Priority Level: 2)](#demographics-within-the-intake-export-priority-level-2)
      * [Require new session information](#require-new-session-information)
      * [Clean up survey data](#clean-up-survey-data)
      * [Number of surveys used for assessment report (Priority Level: 2)](#number-of-surveys-used-for-assessment-report-priority-level-2)
   * [In Code Review By OTS](#in-code-review-by-ots)
      * [Hiding past data (Priority Level: 1)](#hiding-past-data-priority-level-1)
      * [Identify missing attendance in report (Priority Level: 1)](#identify-missing-attendance-in-report-priority-level-1)
      * [Fourth tier, Data entry point for survey responses (Priority Level: 1)](#fourth-tier-data-entry-point-for-survey-responses-priority-level-1)
      * [Sessions have their own Days of week and Daily Start and End hours (Priority Level: 1)](#sessions-have-their-own-days-of-week-and-daily-start-and-end-hours-priority-level-1)
      * [Fix Adding New Institutions (Priority Level: 1)](#fix-adding-new-institutions-priority-level-1)
   * [Finished](#finished)
   * [Removed from project list](#removed-from-project-list)
      * [Demographics information shown in profile pages (Priority Level: 2)](#demographics-information-shown-in-profile-pages-priority-level-2)
      * [Impact survey association (Priority Level: 1)](#impact-survey-association-priority-level-1)
      * [Fourth tier, temporary user accounts (Priority Level: 1)](#fourth-tier-temporary-user-accounts-priority-level-1)
      * [Age automatically calculated (Priority Level: 3)](#age-automatically-calculated-priority-level-3)
      * [Intake association (Priority Level: 1)](#intake-association-priority-level-1)
      * [Displaying the date a survey was entered into the system](#displaying-the-date-a-survey-was-entered-into-the-system)
      * [Adding a date last modified in the system (and displaying it)](#adding-a-date-last-modified-in-the-system-and-displaying-it)

# In Staging

********************************************************

## Dropped students and attendance (Priority Level: 2)

[Issue #237 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/237)

### Status: In Staging

********************************************************

## Assessment report dates

[Issue #202 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/202)

### Status: In Staging

********************************************************

## Sessions have their own activies

[Issue #238 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/238)

### Status: In Staging

********************************************************

## TTM read and process CSV files of attendance data (Priority Level: 1)

[Issue #239 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/239)

### Status: In Staging

********************************************************

## Change names of core words in UI (Priority Level: 2)

[Issue #252 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/252)

### Status: In Staging

********************************************************

## Remove Unused Demographics

[Issue #253 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/253)

### Status: In Staging

# Code Complete

********************************************************

## Move demographics to youth, out of intake survey

[Issue #232 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/232)

### Status: Code Complete

# In Progress

********************************************************

# On Hold Waiting For More Information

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

## Change the format of survey forms (Priority Level: 1)

[Issue #224 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/224)

### Status: Waiting for Enlace Response

Currently waiting for new PDFs of current questionaires

********************************************************

## Change the format of survey reports (Priority Level: 2)

### Status: Waiting for [Issue #224](https://github.com/OpenTechStrategies/lisc-ttm/issues/224) above

### Notes:
Survey reports should match the most up to date survey format
Technical Notes: There is a missing question in the survey assessment reports and new survey structure will be relected here (PDF copies will be provided)

********************************************************

# Not yet started

# Passed Enlace Review

This is for things that have finished review in staging, but have not yet been code reviewed by OTS.

*******************************************************

## Change program select in attendance report

[Issue #241 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/241)

### Status: Reviewed By Enlace

********************************************************

## Force survey administer date to be within a given time window of current date

[Issue #225 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/225)

### Status: Reviewed By Enlace

********************************************************

## Removing the ability to edit completed surveys, and adding new functionality to save surveys as draft

[Issue #226 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/226)

### Status: Reviewed By Enlace

********************************************************

## Locking down attendance for the previous month after the 15th of the month has passed

[Issue #227 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/227)

### Status: Reviewed By Enlace

## Giving admins the ability to override all the above

********************************************************

[Issue #228 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/228)

### Status: Reviewed By Enlace

********************************************************

## Remove survey duplication for new enrollees

[Issue #240 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/240)

### Status: Reviewed By Enlace

********************************************************

## Program profile page is slow when lots of sessions

[Issue #242 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/242)

### Status: Reviewed By Enlace

*******************************************************

## Exports should contain date administered and date logged (Priority Level: 2)

[Issue #235 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/235)

### Status: Reviewed By Enlace

********************************************************

## Intake and Impact exports with added session and program information  (Priority Level: 2)

[Issue #236 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/236)

### Status: Reviewed By Enlace

********************************************************

## Add new demographics to participants 

[Issue #245 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/245)

### Status: Reviewed By Enlace

********************************************************

## Change session name creation dialog (Priority Level: 2)

[Issue #231 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/231)

### Status: Reviewed By Enlace

********************************************************

## Demographics within the intake export (Priority Level: 2)

[Issue #233 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/233)

### Status: Reviewed By Enlace

********************************************************

## Require new session information

[Issue #244 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/244)

### Status: Reviewed By Enlace

********************************************************

## Clean up survey data

[Issue #243 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/243)

### Status: Reviewed By Enlace

********************************************************

## Number of surveys used for assessment report (Priority Level: 2)

[Issue #234 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/234)

### Status: Reviewed By Enlace

### Notes:

Because of how the queries are done, in that they re-query for the denominator each time a question is queried (to protect against the case where a full survey was not done, which is currently impossible in the totality of this system?), the easiest place to have this information is for each question. That makes the report somewhat repetitive, and upon client review, they may want another query at the beginning of the report rather than deeper in it.

********************************************************

# In Code Review By OTS

*******************************************************

## Hiding past data (Priority Level: 1)

[Issue #218 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/218)

[PR #246 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/pull/246)

### Status: In Code Review

*******************************************************

## Identify missing attendance in report (Priority Level: 1)

[Issue #220 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/220)

[PR #247 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/pull/247)

### Status: In Code Review

********************************************************

## Fourth tier, Data entry point for survey responses (Priority Level: 1)

[Issue #221 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/221)

[PR #248 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/pull/248)

### Status: In Code Review

********************************************************

## Sessions have their own Days of week and Daily Start and End hours (Priority Level: 1)

[Issue #222 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/222)

[PR #249 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/pull/249)

### Status: In Code Review

********************************************************

## Fix Adding New Institutions (Priority Level: 1)

[Issue #223 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/223)

[PR #250 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/pull/250)

### Status: In Code Review

********************************************************

# Finished

Empty for now

# Removed from project list

## Demographics information shown in profile pages (Priority Level: 2)

Obviated due to [Issue #232.](https://github.com/OpenTechStrategies/lisc-ttm/issues/232)

### Status: No longer needed

### Notes:
  
  Demographic information is currently stored in separate locations being youths' profile page or in the new survey export. This demographic information should be shown/stored in the youths' profile page
Technical Notes: New survey export (within database) contains demographic information. This same information should be displayed in a youth's profile page.

Developer Notes:
- Demographics are currently part of the intake surveys!  Not part of the youth profile!  Change?

********************************************************

## Impact survey association (Priority Level: 1)

### Status: No longer a project

### Notes:

In a similar fashion we should use the date of administration and start date of session when duplicating survey
Technical Notes: In order to be duplicated, the impact date should fall within 6 months of the session start date.

********************************************************

## Fourth tier, temporary user accounts (Priority Level: 1)

Obviated due to [Issue #221.](https://github.com/OpenTechStrategies/lisc-ttm/issues/221)

### Status: No longer needed

### Notes:
The TTM database should have temporary accounts that can only fill out surveys. Youth and partners will use these accounts to have youth fill out survey questions at a computer.

********************************************************

## Age automatically calculated (Priority Level: 3)

### Status: No longer a project

### Notes:

Using the youth's DOB and a date input we should be able to calculate/update the youths' age.
Technical Notes: Administrative account should have a button where a date (either input or the sites own date) could be used to update age of the youth within the database.

Developer Notes:
- May be easier to just override the age when dob is available?
  - Enlace will come back to this one

Technical Notes: Creating user accounts that are temporary with limited access to the database. These accounts could either be removed or have passwords changed

********************************************************

## Intake association (Priority Level: 1)

[Issue #219 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/219)

### Status: No longer needed in project

********************************************************
## Displaying the date a survey was entered into the system

[Issue #229 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/229)

### Status: No longer needed in project

********************************************************

## Adding a date last modified in the system (and displaying it)

[Issue #230 for tracking.](https://github.com/OpenTechStrategies/lisc-ttm/issues/230)

### Status: No longer needed in project

********************************************************