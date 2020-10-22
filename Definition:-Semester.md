## Motivation

Several UH sources for "Download" data will provide information related to a specific semester. In order to ensure that data about semesters from different sources can be composed into Widget Data, we need a canonical representation for a Semester. 

## Structure

| Field Name | Type | Example |
| ---------- | ---- | ------- |
| ID         | String | "Spring 2018" |
| Term       | String | "Fall", "Spring", or "Summer" |
| Year       | Number | 2018 |
| AY         | Number | 2017 |

Notes:
  * The ID field is a unique key for a semester. Other Widget Data can use this ID string to indicate a semester.
  * We can create "slugs" from IDs by replacing spaces by underscores: "Spring 2018" becomes "spring_2018".
  * AY indicates Academic Year. An academic year starts in the Fall and is followed by Spring and Summer.  So, AY 2017 refers to Fall 2017, Spring 2018, and Summer 2018.





