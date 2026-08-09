Watchbill Generating app, intended for US Navy sailors.
1. Tabs

   1.A. Management:

      1.A.1. Under "Sailors", you can add and remove sailors, update their qualifications, and change their department assignments.

      1.A.2. Under "Watchstations", you can edit the start/end time of duty days, add or remove departments, add or remove watches, define departments that man those watches, edit the default lengths of those watches, and save up to eight layouts.

      1.A.3. Under "Duty Sections", you can assign sailors to a specified number of duty sections. However, this is only if you have specific personnel you want in specific duty sections. The monthly calendar can generate them on their own.

      1.A.4. Under "Qualified Standbys" allow for the creation of "Standby Watches". The purpose these serve is to ensure sailors with certain qualifications will be available, even if the watch isn't stood up that day. The example file uses sailors and watches that are required for Nuclear OP B.5 Requirements. You can add or remove these watches, and manage qualifications.

   1.B. Duty Calendar:

      1.B.1. Under "Calendar Editor", you can select the month and year of the calendar you'd like to create. Next, select the desired duty section rotation. Three and Four section rotations will populate duty day assignments to have a relatively similar amount of people each day, even if there's an excess of watchstanders. "Maximize Days Off" will populate the minimum amount of watchstanders for each day; it will try to create the largest amount of "off days" for watchstanders.

      1.B.2. Once you've selected your desired duty section rotation, click "set duty rotation" and you will see each day get assigned a duty section number. Manually selecting a duty section for the first or second day of the month will "offset" the duty section pattern. Example: If the 1st is Duty Section 1 and the 2nd is Duty Section 2, changing the 1st to Duty Section 2 will change the 2nd to Duty Section 3.

      1.B.3. "Generate Month" will assign sailors to each duty day, based on sections or requested manning. It will populate required sailors based on how long the default watches are set to. If there is a day missing qualified sailors or if it populates a sailor two duty days in a row, it will re-try different combinations in an attempt to solve. If that fails, it will give you an error and inform you of the issues. Clear month clears the current entries, duty sections and watchbills.

      1.B.4. Below the calendar is an "Off-Duty Entry". This allows you to select a sailor and dates they cannot be assigned duty; the algorithm will not assign duty to the sailor those days. "Holidays and Off Days" sets days outside of weekends to "Holiday Routine" days, and will change the start/stop times of those duty days to the holiday hours.

      1.B.5. Under "Calendar Printoff" displays a printoff for what the monthly duty calendar will look like. Includes entered leave days, blank signature blocks, and a timestamp for the last time it was updated.


   1.C. Daily Watchbills

      1.C.1. "Watchbill Editor" allows you to edit daily watchbills. You'll be able to see who you have available, what department they're from, and how many hours of watch they have assigned. You can clear the watchbill entirely and automatically populate it based on who's in the duty section for that day. You may also change the length of watches for just that day.

      1.C.2. With the exception of "all day" watches (SDO, DCPO, etc.), it will not allow a sailor to be assigned back-to-back watches, or more than 14 hours of watch in a single day.

      1.C.3. Standby watchstander assignments can be changed here as well.

      1.C.4. "Watchbill Printoff" provides a paper print-off copy of the watchbill, with blank signature approval blocks.

  
  1.D. Settings
  
       1.D.1. Can be reached by clicking the gear-shaped icon in the upper right.
    
       1.D.2. "App Settings" Allows to change the name of the command, the aesthetic theme of the app, add or remove signature blocks that will populate in printoffs, clear historical watchbills, enable or disable autosave, and import or export a .json document that will save the state of the app, and can be imported into the app on another browser or computer.
    
       1.D.3. "Audits" allows you to change retention periods, and contains the audit logs. The audit logs currently track every change to quals or leave entires. These can be exported as a CSV.
    
       1.D.4. Truthfully, these audits mostly exist to prevent those with less integrity from preventing their edition to the watchbill by removing their quals before populating a watchbill; or, by adding their own leave days, generating the watchbill, then deleting those leave days. This would prevent them from being assigned watch.
    
       1.D.5. These audits are not foolproof by any means, as they're stored locally on the user's computer. I am not expecting most sailors to be technically savvy enough to do hid or scrub them.
    
       1.D.6. "Help and Contacts" no explanation required.


2. Recommendations:

  
  2.A. Security: I would probably keep one "master" copy, with user permissions only for the watchbill coordinator, CPOs, etc. Need more use data to see how this would work in practice.
