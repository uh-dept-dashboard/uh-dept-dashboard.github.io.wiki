## Motivation

Each Graduate measurement provides data about a specific graduate from the department. This will not include any PII.

## Structure

| Field Name | Type | Example |
| ---------- | ---- | ------- |
| Degree    | String | "B.S.", "B.A.", "M.S.", "PH.D." |
| Semester   | Semester ID | "Fall 2017" |
| AY         | Integer | 2017 |
| Gender     | String | "Male", "Female", "N/A" |
| Ethnicity  | List[String] | ["Caucasian", "Native Hawaiian"] |
| FirstJobTitle   | String | "Software Engineer" |
| FirstJobLocation | String | "Hawaii", "California" |
| FirstJobSalaryRange | String | "<40", "40-60", "60-80", "80-100", "100-120" "120-140", "140+" |

## Notes
  
  * All but Degree, Semester, and AY could be missing.

## Example widgets

  * Snapshots of the demographic composition for a given semester or academic year.
  * Demographic trends over a period of academic years or semesters.
  * In combination with other measures of classroom enrollment, widgets for throughput and retention. 