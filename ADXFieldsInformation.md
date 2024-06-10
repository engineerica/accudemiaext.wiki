# Introduction #

Accudemia Data Exchange (ADX) uploads your CSV files into the Accudemia Amazon cloud servers internal SQL databases that use the following columns. This information should help most users build the import files needed as the fields lengths are provided, key fields are identified, and the field formats are shown.  If you are developing a plug-in for ADX it might also be extremely helpful:

| **Table** | | |
| ------------------ | ---------- | ------------------ |
| **Field** | **Imported?** | **Notes** |
| ____________________________________ | __________ | __________________ |
| **Terms** | | |
|Name - text (length: 50)|Required|Primary Key|
|Start Date - date (MM/DD/YYYY)|Required|  |
|End Date - date (MM/DD/YYYY)|Required|  |
| ____________________________________ | __________ | __________________ |
| **Center** | | |
|Name - text (length: 255)|Required|Primary Key|
| ____________________________________ | __________ | __________________ |
| **User Groups** |
|Name - text (length: 255)|Required|Primary Key|
| ____________________________________ | __________ | __________________ |
| **Classroom** | | |
|Name - text (length: 255)|Required|Primary Key|
| ____________________________________ | __________ | __________________ |
| **Student** | | |
|User ID - text (length: 30)|Required|Primary Key|
|First Name - text (length: 255)|Required|  |
|Middle Name - text (length: 255)|Optional|  |
|Last Name - text (length: 255)|Required|  |
|User Alternate ID - text (length: 30)|Optional|  |
|User Other ID 1 - text (length: 30)|Optional|  |
|User Other ID 2 - text (length: 30)|Optional|  |
|User Other ID 3 - text (length: 30)|Optional|  |
|User Other ID 4 - text (length: 30)|Optional|  |
|Password - text (length: 512)|Optional|  |
|Email - text (length: 255)|Optional|  |
|Phone Number - text (length: 255)|Optional|  |
|Address - text (length: 255)|Optional|  |
|City - text (length: 255)|Optional|  |
|State - text (length: 255)|Optional|  |
|Zip Code - text (length: 255)|Optional|  |
|Comments - text (length: unlimited)|Optional|  |
|Active - boolean (True/False)|Optional|  |
| ____________________________________ | __________ | __________________ |
| **Tutor** | | |
|User ID - text (length: 30)|Required|Primary Key|
|First Name - text (length: 255)|Required|  |
|Middle Name - text (length: 255)|Optional|  |
|Last Name - text (length: 255)|Required|  |
|User Alternate ID - text (length: 30)|Optional|  |
|User Other ID 1 - text (length: 30)|Optional|  |
|User Other ID 2 - text (length: 30)|Optional|  |
|User Other ID 3 - text (length: 30)|Optional|  |
|User Other ID 4 - text (length: 30)|Optional|  |
|Password - text (length: 512)|Optional|  |
|Email - text (length: 255)|Optional|  |
|Phone Number - text (length: 255)|Optional|  |
|Address - text (length: 255)|Optional|  |
|City - text (length: 255)|Optional|  |
|State - text (length: 255)|Optional|  |
|Zip Code - text (length: 255)|Optional|  |
|Comments - text (length: 255)|Optional|  |
|Active - boolean (True/False)|Optional|  |
| ____________________________________ | __________ | __________________ |
| **Instructor** | | |
|User ID - text (length: 30)|Required|Primary Key|
|First Name - text (length: 255)|Required|  |
|Middle Name - text (length: 255)|Optional|  |
|Last Name - text (length: 255)|Required|  |
|User Alternate ID - text (length: 30)|Optional|  |
|User Other ID 1 - text (length: 30)|Optional|  |
|User Other ID 2 - text (length: 30)|Optional|  |
|User Other ID 3 - text (length: 30)|Optional|  |
|User Other ID 4 - text (length: 30)|Optional|  |
|Password - text (length: 512)|Optional|  |
|Email - text (length: 255)|Optional|  |
|Phone Number - text (length: 255)|Optional|  |
|Address - text (length: 255)|Optional|  |
|City - text (length: 255)|Optional|  |
|State - text (length: 255)|Optional|  |
|Zip Code - text (length: 255)|Optional|  |
|Comments - text (length: 255)|Optional|  |
|Active - boolean (True/False)|Optional|  |
| ____________________________________ | __________ | __________________ |
| **Subject Areas / Courses** | | |
|Name - text (length: 255)|Required|Primary Key|
|Prefix - text (length: 15)|Required|Prefix+Code=Secondary Key|
|Code - text (length: 15)|Required|Prefix+Code=Secondary Key|
|Description - text (length: unlimited)|Optional|  |
| ____________________________________ | __________ | __________________ |
| **Class** | | |
|Registration Number - text (length: 30)|Required|Primary Key|
|Short Name - text (length: 100)|Required|Secondary Key|
|Postfix - text (length: 15)|Required|[Subject Area Prefix]+[Subject Area Code]+[ClassPostfix]=ClassID (Tertiary Key)|
|Class's Days of Week - (mon/tue/wed/thu/fri/sat/sun)|Optional|_Required for Classroom Attendance_|
|Class's Start Time - military time (HH:MM)|Optional|_Required for Classroom Attendance_|
|Class's End Time - military time (HH:MM)|Optional|_Required for Classroom Attendance_|
|Other - text (length: 20)|Optional|  |
|Comments - text (length: 200)|Optional|  |
|Cut-off - number|Optional|  |
|Tardy - number|Optional|  |
|Active - boolean (True/False)|Optional|  |

If you are using the CSV Data Source, boolean fields can be specified using any of the following value pairs:

```
1/0, Y/N, T/F, True/False, Yes/No (all case insensitive)
```


## How does the ADX engine works? ##

The ADX engine finds duplicates in only the key fields of each entity. That way if you have multiple users with the same name but with different IDs, multiple users are imported.

The key fields used for finding duplicates are the following:
***
Term:
  * Records with the same _Term Name_ are considered duplicates, and thus only one is kept.
***
Center:
  * Records with the same _Center Name_ are considered duplicates, and thus only one is kept.
***
Classroom:
  * Records with the same _Classroom Name_ are considered duplicates, and thus only one is kept.
***
Student:
  * Records with the same _Student User ID_ are considered duplicates, and thus only one is kept.
***
Tutor:
  * Records with the same _Tutor User ID_ are considered duplicates, and thus only one is kept.
***
Instructor:
  * Records with the same _Instructor User ID_ are considered duplicates, and thus only one is kept.
***
Subject Area / Courses:
  1. Records with the same _Subject Area Name_ are considered duplicates, and thus only one is kept.
  2. Records with the same _Prefix_ and _Code_ are considered duplicates, and thus only one is kept.
***
Class:
  1. Records with the same _Class Registration Number (CRN)_ are considered duplicates, and thus only one is kept.
  2. Records with the same _Class Short Name_ are considered duplicates, and thus only one is kept.
  3. Records with the same _Subject Area Name_, _Term Name_, and _Postfix_ are considered duplicates, and thus only one is kept.
***
Student Enrollment:
  * Records with the same _Student User ID_ and _Class Registration Number (CRN)_ or _Class Short Name_ are considered duplicates, and thus only one is kept.
***
Tutor Assignment:
  * Records with the same _Tutor User ID_, _Subject Area Name_, and _Term Name_ are considered duplicates, and thus only one is kept.
***
Instructor Assignment:
  * Records with the same _Instructor User ID_ and _Class Registration Number (CRN)_ or _Class Short Name_ are considered duplicates, and thus only one is kept.
***
User Group:
  * Records with the same _User Group Name_ are considered duplicates, and thus only one is kept.
***
User Group Members:
  * Records with the same _User Group Name_ and _Student User ID_ are considered duplicates, and thus only one is kept.
***
Center Assignment (Subject Areas assigned to Center)
  * Records with the same _Subject Area Name_ and _Center Name_ are considered duplicates, and thus only one is kept.
***
