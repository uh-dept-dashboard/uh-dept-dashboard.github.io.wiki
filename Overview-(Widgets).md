Widgets are UI components that provide a visualization of some aspect of research, teaching and service, either for individual faculty or for the department as a whole. 

When a page is retrieved in the dashboard, all of the widgets on that page read in their associated Widget Data files and use that data to display the visualization. 

The dashboard will have both "department" pages, which provide visualizations that aggregate data about research, teaching, and service across all faculty in the department, as well as "faculty" pages, which provide visualizations for a single faculty member's research, teaching, and service. Some visualizations make sense only at the department level (for example, throughput) while other visualizations make sense both for individual faculty as well as the entire department (i.e. research funding).  In general, when a visualization makes sense at both the individual and department levels, a single widget should be configurable for both contexts.

The Dashboard will also provide a way for a user to download Widget Data as one or more CSV files. That enables users to explore the data in different ways, perhaps using Excel or Tableau or Jupyter Notebooks.

## Widget Overview

### Department-level State

The following widgets provide a sense for the "state" of the Department that cannot be broken down to individual faculty member data. 

**Retention.**   In STEM disciplines, retention is a problem. Many students who start the degree program do not finish, and retention is a more significant issue for women and underrepresented groups. To help the department determine the extent to which retention is an issue, the Retention widget visualizes the number of unique students (not the number of seats) in the 100, 200, 300, and 400 level courses, plus the number of students who graduated. Ideally, after the 100 level, the number of students in the remaining levels will remain approximately constant, and all who make it to (say) the 300 level graduate.

The widget provides filtering to visualize retention for women and for underrepresented groups. 

Retention can be visualized as a snapshot for a single semester or AY, or as a trend over time. 

(Other ways to represent retention would be the percentage of students in the previous semester that are taking an ICS course this semester, or the percentage of students at a given level who eventually graduate.)

**Graduates.**  The Graduates widget visualizes the total number of graduates.

The widget provides filtering to break down graduates by degree (B.A., B.S., M.S., PH.D).

Graduates can be visualized as a snapshot for a single semester or AY, or as a trend over time. 

**Reputation.** (ranking)

**Time to Degree.**

**Graduate Student Support.**

Teaching

  * CourseEvalResponse (for each "common question" appearing on all course evals for the department's courses)

Research

  * Grants
  * Publications

Student Mentorship
  * Mentorship

Service

  * Service