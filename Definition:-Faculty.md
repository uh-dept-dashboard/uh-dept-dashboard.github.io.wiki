## Motivation

Several UH sources for "Download" data will provide information related to a specific faculty member. In order to ensure that data about faculty from different sources can be composed into Widget Data, we need a canonical representation for a Faculty member. 

## Structure

| Field Name | Type | Example |
| ---------- | ---- | ------- |
| ID         | String | "johnson" |
| LastName   | String | "Johnson" |
| FirstName  | String | "Philip" |
| FirstAY    | Number | 1990 |
| LastAY     | Number | 2020 |

## Notes
  
  * Faculty data will not be downloaded from a UH site, but rather maintained by the Department.
  * The LastAY needs to be updated once a year for all current faculty.
  * We may need to represent "active duty" more accurately. For example, do we need to take into account sabbatical semesters or years? 
  * The ID field is a unique key for a faculty member. It is their UH email account name. Other Widget Data can use this ID string to indicate a faculty member.


