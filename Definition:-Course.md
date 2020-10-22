## Motivation

Several UH sources for "Download" data will provide information about courses.  Obviously, the Course Evaluation System will provide course information, but Banner and the Institutional Research Office will also provide information. In order to ensure that data about courses from different sources can be composed into Widget Data, we need a canonical representation for a Course. 

## Structure

| Field Name | Type | Example |
| ---------- | ---- | ------- |
| ID         | String | "ICS 211" |
| Number     | Integer | 211 |
| Name       | String | "Introduction to Programming II" |

Notes:
  * The ID field is a unique key for the course. Other Widget Data can use this ID string to indicate the course.
  * We can create "slugs" from IDs by replacing spaces by underscores: "ICS 211" becomes "ICS_211".
  * The Number is used to aggregate courses by level (100-level, 200-level, 300-level, etc).  





